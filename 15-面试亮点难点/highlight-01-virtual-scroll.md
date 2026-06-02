# 亮点1：超大列表虚拟滚动

## 一句话描述
> 独立设计并实现了一套支持动态行高、分组、懒加载的虚拟滚动组件，将 10 万条数据的列表渲染从卡顿（50ms+ 每帧）优化到流畅（<16ms），内存占用降低 90%。

---

## 背景（为什么做）

公司运营后台有一个「用户行为日志」页面，需要展示最近 30 天的操作记录，单次查询返回 **5~10 万条记录**。

之前的做法是分页（每页 50 条），但运营同学反馈：

> "我要找某一条记录，翻页太慢，能不能直接滚动找？"

产品决定改为虚拟滚动的无限列表。直接渲染所有 DOM 的结果是：
- 页面初始渲染耗时 **12 秒**
- 滚动时帧率降到 **3-5 FPS**，完全无法使用
- 内存峰值 **1.2GB**，部分低配机直接崩溃

---

## 方案设计

### 核心原理
```
容器（固定高度，overflow: scroll）
  └─ 撑高容器（height = 总行数 × 估算行高，撑出滚动条）
  └─ 可见区域（absolute 定位，transform: translateY 随滚动偏移）
       └─ 只渲染可见窗口 + 上下缓冲区的 DOM 节点（通常 20-30 条）
```

### 关键难点

**难点1：动态行高**

日志内容长短不一，行高从 40px 到 200px 不等，无法预先知道每行的偏移量。

解决方案：「预估 + 渲染后修正」
```javascript
class VirtualScroller {
  constructor({ estimatedRowHeight = 60 }) {
    this.estimatedRowHeight = estimatedRowHeight;
    // 存储已渲染行的真实高度
    this.measuredHeights = new Map(); // index → actualHeight
    this.positions = []; // index → { top, bottom } 缓存
  }
  
  // 计算第 index 行的真实 top 偏移
  getItemOffset(index) {
    if (index === 0) return 0;
    let offset = 0;
    for (let i = 0; i < index; i++) {
      offset += this.measuredHeights.get(i) ?? this.estimatedRowHeight;
    }
    return offset;
  }
  
  // 行渲染后，用 ResizeObserver 测量真实高度
  measureRow(index, element) {
    const ro = new ResizeObserver(([entry]) => {
      const newHeight = entry.contentRect.height;
      const oldHeight = this.measuredHeights.get(index) ?? this.estimatedRowHeight;
      if (newHeight !== oldHeight) {
        this.measuredHeights.set(index, newHeight);
        // 更新后续所有行的 offset 缓存
        this.invalidateFrom(index + 1);
        this.forceUpdate();
      }
    });
    ro.observe(element);
    return () => ro.disconnect();
  }
}
```

**难点2：快速滚动时的白屏**

快速拖动滚动条时，JS 来不及计算新位置，会出现白屏闪烁。

解决方案：
1. 上下各加 3 屏的缓冲区（overscan）
2. 使用 `requestAnimationFrame` 批量更新，不在 scroll 事件里直接操作 DOM
3. 骨架屏 placeholder：缓冲区外的位置渲染一个固定高度的灰块

```javascript
// scroll 事件处理（节流到 rAF）
let ticking = false;
container.addEventListener('scroll', () => {
  if (!ticking) {
    requestAnimationFrame(() => {
      this.updateVisibleRange();
      ticking = false;
    });
    ticking = true;
  }
}, { passive: true }); // passive 避免阻塞滚动
```

**难点3：滚动到指定行（scrollToIndex）**

由于是动态行高，`scrollToIndex(5000)` 时并不知道第 5000 行的确切偏移量（前面的行不一定都渲染过）。

解决方案：二分查找 + 预估值快速定位，渲染完成后用真实高度修正
```javascript
scrollToIndex(index, align = 'start') {
  // 用预估高度快速计算近似位置
  const estimatedOffset = index * this.estimatedRowHeight;
  this.container.scrollTop = estimatedOffset;
  
  // 下一帧测量真实高度后修正
  requestAnimationFrame(() => {
    const actualOffset = this.getItemOffset(index);
    const diff = Math.abs(actualOffset - estimatedOffset);
    if (diff > 2) {
      this.container.scrollTop = actualOffset;
    }
  });
}
```

---

## 完整核心实现（React 版）

```tsx
import React, { useRef, useState, useEffect, useCallback, useMemo } from 'react';

interface VirtualListProps<T> {
  items: T[];
  estimatedItemHeight?: number;
  overscan?: number;
  renderItem: (item: T, index: number) => React.ReactNode;
  onLoadMore?: () => void;
  hasMore?: boolean;
}

function VirtualList<T>({
  items,
  estimatedItemHeight = 60,
  overscan = 5,
  renderItem,
  onLoadMore,
  hasMore = false,
}: VirtualListProps<T>) {
  const containerRef = useRef<HTMLDivElement>(null);
  const [scrollTop, setScrollTop] = useState(0);
  const [containerHeight, setContainerHeight] = useState(600);
  const measuredHeights = useRef<Map<number, number>>(new Map());
  
  // 获取第 index 项的顶部偏移
  const getItemOffset = useCallback((index: number): number => {
    let offset = 0;
    for (let i = 0; i < index; i++) {
      offset += measuredHeights.current.get(i) ?? estimatedItemHeight;
    }
    return offset;
  }, [estimatedItemHeight]);
  
  // 总高度
  const totalHeight = useMemo(() => {
    return items.reduce((sum, _, i) => {
      return sum + (measuredHeights.current.get(i) ?? estimatedItemHeight);
    }, 0);
  }, [items, estimatedItemHeight]);
  
  // 计算可见范围
  const visibleRange = useMemo(() => {
    let startIndex = 0;
    let accumulated = 0;
    
    // 找到第一个可见项
    for (let i = 0; i < items.length; i++) {
      const h = measuredHeights.current.get(i) ?? estimatedItemHeight;
      if (accumulated + h > scrollTop) { startIndex = i; break; }
      accumulated += h;
    }
    
    // 找到最后一个可见项
    let endIndex = startIndex;
    let visible = accumulated;
    while (endIndex < items.length && visible < scrollTop + containerHeight) {
      visible += measuredHeights.current.get(endIndex) ?? estimatedItemHeight;
      endIndex++;
    }
    
    return {
      start: Math.max(0, startIndex - overscan),
      end: Math.min(items.length - 1, endIndex + overscan),
    };
  }, [scrollTop, containerHeight, items.length, estimatedItemHeight, overscan]);
  
  // 触底加载更多
  useEffect(() => {
    if (!hasMore || !onLoadMore) return;
    const threshold = totalHeight - containerHeight - 200;
    if (scrollTop >= threshold) onLoadMore();
  }, [scrollTop, totalHeight, containerHeight, hasMore, onLoadMore]);
  
  // 监听容器高度变化
  useEffect(() => {
    if (!containerRef.current) return;
    const ro = new ResizeObserver(([entry]) => {
      setContainerHeight(entry.contentRect.height);
    });
    ro.observe(containerRef.current);
    return () => ro.disconnect();
  }, []);
  
  const handleScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    setScrollTop(e.currentTarget.scrollTop);
  }, []);
  
  // 渲染可见项
  const visibleItems = [];
  for (let i = visibleRange.start; i <= visibleRange.end; i++) {
    const offset = getItemOffset(i);
    visibleItems.push(
      <MeasuredItem
        key={i}
        index={i}
        offset={offset}
        measuredHeights={measuredHeights}
        onHeightChange={() => setScrollTop(s => s)} // 触发重新计算
      >
        {renderItem(items[i], i)}
      </MeasuredItem>
    );
  }
  
  return (
    <div
      ref={containerRef}
      onScroll={handleScroll}
      style={{ height: '100%', overflow: 'auto', position: 'relative' }}
    >
      {/* 撑开滚动高度 */}
      <div style={{ height: totalHeight, position: 'relative' }}>
        {visibleItems}
      </div>
    </div>
  );
}

// 测量子项真实高度
function MeasuredItem({ index, offset, measuredHeights, onHeightChange, children }) {
  const ref = useRef<HTMLDivElement>(null);
  
  useEffect(() => {
    if (!ref.current) return;
    const ro = new ResizeObserver(([entry]) => {
      const height = entry.borderBoxSize[0]?.blockSize ?? entry.contentRect.height;
      if (measuredHeights.current.get(index) !== height) {
        measuredHeights.current.set(index, height);
        onHeightChange(index, height);
      }
    });
    ro.observe(ref.current);
    return () => ro.disconnect();
  }, [index]);
  
  return (
    <div
      ref={ref}
      style={{ position: 'absolute', top: offset, left: 0, right: 0 }}
    >
      {children}
    </div>
  );
}
```

---

## 结果（数据）

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 初始渲染时间 | 12,000ms | 180ms | **98.5%↓** |
| 滚动帧率 | 3-5 FPS | 58-60 FPS | **12倍↑** |
| 内存峰值 | 1,200MB | 45MB | **96%↓** |
| DOM 节点数 | ~100,000 | ~30 | **99.97%↓** |

---

## 面试追问准备

**Q：为什么不用开源库（react-window/tanstack-virtual）？**
> 我们确实评估过 react-window 和 @tanstack/virtual，react-window 不支持动态高度（需要固定行高），tanstack-virtual 虽然支持但当时版本不稳定。后来 tanstack-virtual v3 已经很成熟，如果是新项目我会优先用它，自研只是当时的历史背景。

**Q：动态高度的预估算法能更精确吗？**
> 可以用历史渲染数据做统计，取 P75 作为初始估算值，会比固定值更准确，减少修正次数。

**Q：和原生 Intersection Observer 方案比有什么区别？**
> IntersectionObserver 方案基于「可见才渲染」，适合懒加载图片，但不适合做滚动列表，因为它不能精确控制滚动位置和缓冲区大小。
