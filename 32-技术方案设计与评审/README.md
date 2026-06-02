# 32 - 技术方案设计与评审

> 技术选型决策框架、方案文档模板、常见设计题答题套路、评审 Checklist。

---

## 一、技术方案文档模板

```markdown
# 技术方案：[功能名称]

## 1. 背景与目标
- 业务背景：解决什么问题，为什么现在做
- 预期目标：可量化的成功指标（性能数字、开发效率、错误率）
- 非目标：明确不在本次范围内的事项（防止 scope creep）

## 2. 现状分析
- 现有方案的问题（数据支撑）
- 用户/开发者痛点

## 3. 方案设计

### 方案 A（推荐）
- 核心思路
- 技术架构图
- 关键接口/数据结构设计
- 优点 / 缺点

### 方案 B（备选）
- 差异说明
- 为什么不选

### 选型理由
- 为什么选 A（决策矩阵）

## 4. 详细设计
- 接口定义（TypeScript 类型）
- 状态机 / 流程图
- 关键算法伪代码

## 5. 风险评估
| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| XX   | 中   | 高   | ...     |

## 6. 迁移/灰度方案
- 如何从旧方案切到新方案
- 回滚策略

## 7. 测试方案
- 单元测试覆盖点
- E2E 场景
- 性能测试指标

## 8. 排期与人力
- 里程碑
- 依赖事项

## 9. 附录
- 参考文档、竞品分析
```

---

## 二、技术选型决策矩阵

```typescript
// 决策矩阵示例：状态管理库选型

interface SelectionCriteria {
  name: string;
  weight: number; // 权重 0-1，总和为 1
}

interface Option {
  name: string;
  scores: number[]; // 1-5 分，对应 criteria 顺序
}

function decisionMatrix(criteria: SelectionCriteria[], options: Option[]) {
  return options
    .map(opt => ({
      name: opt.name,
      weighted: opt.scores.reduce((sum, score, i) => sum + score * criteria[i].weight, 0),
    }))
    .sort((a, b) => b.weighted - a.weighted);
}

// 示例：状态管理选型
const criteria = [
  { name: '学习成本（低=好）', weight: 0.25 },
  { name: 'Boilerplate 少', weight: 0.20 },
  { name: '性能（精细更新）', weight: 0.20 },
  { name: 'DevTools 支持', weight: 0.15 },
  { name: '社区/生态', weight: 0.20 },
];

const options = [
  { name: 'Redux Toolkit', scores: [2, 3, 4, 5, 5] },
  { name: 'Zustand',       scores: [5, 5, 4, 4, 4] },
  { name: 'Jotai',         scores: [4, 5, 5, 3, 3] },
  { name: 'Recoil',        scores: [3, 4, 5, 3, 3] },
];

// 结果：Zustand(4.2) > Redux(3.85) > Jotai(3.85) > Recoil(3.6)
console.table(decisionMatrix(criteria, options));
```

---

## 三、常见设计题答题框架（6步法）

```
1. 澄清需求（2分钟）
   - 规模：DAU、QPS、数据量
   - 功能边界：哪些在范围内，哪些不需要
   - 非功能：性能指标、可用性要求

2. 估算（1分钟）
   - QPS / 峰值 QPS（通常 3-5 倍）
   - 存储量
   - 带宽

3. 高层设计
   - 画出主要组件和数据流
   - 前端：组件树、状态分层、API 设计

4. 深入关键模块（面试官引导）
   - 状态管理、缓存策略、实时性、性能

5. 识别瓶颈，提出优化
   - 当前方案的限制在哪里

6. 总结权衡
   - 你做了哪些 trade-off，为什么
```

---

## 四、实战：前端如何设计一个消息通知系统

**需求澄清：**
- 支持全局通知（系统公告）+ 个人通知（@我、评论回复）
- DAU 100万，单用户每天约 10 条通知
- 需要未读数角标、已读/未读状态

**方案设计：**

```typescript
// ===== 数据结构设计 =====
interface Notification {
  id: string;
  type: 'system' | 'mention' | 'reply' | 'like';
  title: string;
  body: string;
  link?: string;           // 点击跳转地址
  isRead: boolean;
  createdAt: string;
  extra?: Record<string, unknown>;
}

// ===== 前端架构设计 =====

// 1. 实时层（WebSocket 推送）
class NotificationSocket {
  private ws: WebSocket | null = null;
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;

  connect(userId: string) {
    this.ws = new WebSocket(`wss://notify.example.com?userId=${userId}`);
    
    this.ws.onmessage = (e) => {
      const notification = JSON.parse(e.data) as Notification;
      notificationStore.getState().addNotification(notification);
      // 显示 Toast 提醒
      showToast(notification);
    };

    this.ws.onclose = () => {
      // 指数退避重连
      this.reconnectTimer = setTimeout(() => this.connect(userId), 3000);
    };
  }
}

// 2. 状态管理（Zustand）
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface NotificationStore {
  items: Notification[];
  unreadCount: number;
  hasMore: boolean;
  cursor: string | null;
  addNotification: (n: Notification) => void;
  markRead: (id: string) => void;
  markAllRead: () => void;
  loadMore: () => Promise<void>;
}

const notificationStore = create<NotificationStore>()(
  immer((set, get) => ({
    items: [],
    unreadCount: 0,
    hasMore: true,
    cursor: null,

    addNotification(n) {
      set(state => {
        state.items.unshift(n);
        if (!n.isRead) state.unreadCount++;
      });
    },

    markRead(id) {
      set(state => {
        const item = state.items.find(i => i.id === id);
        if (item && !item.isRead) {
          item.isRead = true;
          state.unreadCount = Math.max(0, state.unreadCount - 1);
        }
      });
      // 异步同步到服务器（乐观更新）
      api.patch(`/notifications/${id}`, { isRead: true }).catch(() => {
        // 失败回滚
        set(state => {
          const item = state.items.find(i => i.id === id);
          if (item) { item.isRead = false; state.unreadCount++; }
        });
      });
    },

    markAllRead() {
      set(state => {
        state.items.forEach(i => { i.isRead = true; });
        state.unreadCount = 0;
      });
      api.post('/notifications/read-all').catch(() => {
        // 失败时刷新列表
        get().loadMore();
      });
    },

    async loadMore() {
      const { cursor, items } = get();
      const resp = await api.get('/notifications', { params: { cursor, limit: 20 } });
      set(state => {
        state.items = cursor ? [...items, ...resp.items] : resp.items;
        state.cursor = resp.nextCursor;
        state.hasMore = !!resp.nextCursor;
        state.unreadCount = resp.unreadCount;
      });
    },
  }))
);

// 3. 角标组件（选项卡标题更新）
function useFaviconBadge(count: number) {
  useEffect(() => {
    // 更新网页标题角标
    document.title = count > 0 ? `(${count > 99 ? '99+' : count}) 通知` : '应用名称';
  }, [count]);
}

// 4. 通知权限 + 系统通知
async function requestNotificationPermission() {
  if (!('Notification' in window)) return;
  
  const permission = await Notification.requestPermission();
  if (permission === 'granted') {
    return (title: string, body: string) => {
      const n = new Notification(title, { body, icon: '/logo.png' });
      n.onclick = () => { window.focus(); n.close(); };
    };
  }
}
```

---

## 五、技术评审 Checklist

```markdown
## 功能正确性
- [ ] 核心业务逻辑是否覆盖所有分支（包括边界/异常）
- [ ] 接口契约是否明确（类型定义、错误码规范）

## 性能
- [ ] 是否有 N+1 请求（列表页批量 vs 单条循环请求）
- [ ] 大列表是否做了虚拟化/分页
- [ ] 是否有不必要的全量重渲染

## 安全
- [ ] 用户输入是否做了 XSS 转义
- [ ] API 是否做了权限校验（前端判断只是 UX，后端必须校验）
- [ ] 敏感数据是否避免存在 localStorage

## 可维护性
- [ ] 职责是否清晰（组件/Hook 是否过大）
- [ ] 是否有魔法数字，需要提取为常量
- [ ] 是否有适当的错误边界和 Loading 状态

## 可测试性
- [ ] 核心逻辑是否可以单元测试（与 UI 解耦）
- [ ] 是否 mock 了外部依赖

## 监控
- [ ] 关键操作是否有日志/埋点
- [ ] 错误是否上报到监控系统

## 迁移/灰度
- [ ] 是否有回滚方案
- [ ] 新旧版本是否兼容（特别是数据结构变更）
```

---

## 六、面试高频题

**Q：你是如何推动一个技术重构的？如何说服团队和领导？**
> 关键在于用数据说话：先量化现有问题的成本（每月因此 Bug 多少小时、新人上手多少天），再量化重构收益（预期节省多少），最后分析风险和缓解措施。重构方案要配"绞死人的战略"——不是大爆炸式重写，而是逐模块替换，每步可验证、可回滚，业务功能不中断。在 PPT 里准备好备选方案，让领导有选择感。

**Q：如何评估一个技术方案的好坏？**
> 从五个维度：① **正确性**——能不能准确解决问题；② **性能**——在预期规模下是否满足 SLA；③ **可维护性**——6 个月后另一个人能否看懂和修改；④ **可扩展性**——需求变化时修改成本有多大；⑤ **实施风险**——团队技术能力匹配吗、时间线合理吗。好的方案不是技术上最先进的，而是在当前约束下最合适的。
