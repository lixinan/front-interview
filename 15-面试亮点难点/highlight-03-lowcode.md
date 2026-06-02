# 亮点3：可视化低代码搭建平台

## 一句话描述
> 主导设计并实现了一套面向营销团队的低代码页面搭建平台，支持拖拽布局、属性配置、实时预览、代码导出，将活动页开发周期从 3 天缩短到 30 分钟。

---

## 背景

市场营销团队需要频繁（每周 5-10 次）上线活动页，每次都需要前端介入：
- 前端开发重复度极高（Banner + 倒计时 + 商品列表 + 报名按钮的排列组合）
- 营销同学有修改需求（改文案、换图片）也要开发上线，响应慢
- 旺季时需求堆积，前端成为瓶颈

技术决策：自研（而不是买第三方）的理由：
1. 公司设计有统一 Design Token，第三方平台无法适配
2. 生成的页面需要接入公司登录、埋点、接口权限体系
3. 数据不能出公司内网

---

## 核心架构

```
低代码平台 = 三层
├─ 编辑器（Editor）：React 实现的可视化编辑界面
│   ├─ 左侧：组件面板（拖拽源）
│   ├─ 中间：画布（拖拽目标 + 选中/高亮）
│   └─ 右侧：属性面板（JSON Schema 驱动的表单）
│
├─ Schema（数据层）：页面结构的 JSON 描述
│   └─ 操作通过不可变更新 + 历史栈（undo/redo）
│
└─ 渲染器（Renderer）：根据 Schema 动态渲染组件
    ├─ 编辑器内实时预览
    └─ 独立 H5 渲染页（生产环境）
```

### Schema 数据结构

```typescript
interface PageSchema {
  version: string;
  meta: {
    title: string;
    backgroundColor: string;
  };
  components: ComponentNode[];
}

interface ComponentNode {
  id: string;            // 唯一 ID，用于 undo/redo 定位
  type: string;          // 'Banner' | 'Countdown' | 'ProductList' | ...
  props: Record<string, any>;  // 属性配置（由各组件定义 JSON Schema）
  children?: ComponentNode[];  // 容器型组件支持嵌套
  style?: CSSProperties;       // 位置/尺寸（绝对定位模式下）
}

// 示例：一个 Banner 组件
const bannerNode: ComponentNode = {
  id: 'banner_1',
  type: 'Banner',
  props: {
    imageUrl: 'https://cdn.xxx.com/banner.jpg',
    link: '/activity/123',
    height: 200,
  },
  style: { width: '100%' },
};
```

### 属性面板（JSON Schema 驱动）

```typescript
// 每个组件定义自己的属性描述，编辑器自动渲染表单
// 不需要为每个组件手写属性面板代码

// Banner 组件定义
export const BannerMeta = {
  type: 'Banner',
  label: 'Banner 图',
  icon: '🖼',
  schema: {
    type: 'object',
    properties: {
      imageUrl: {
        type: 'string',
        title: '图片地址',
        format: 'image-upload',  // 自定义 widget：图片上传
      },
      link: {
        type: 'string',
        title: '跳转链接',
      },
      height: {
        type: 'number',
        title: '图片高度(px)',
        default: 200,
        minimum: 50,
        maximum: 600,
      },
    },
    required: ['imageUrl'],
  },
};

// SchemaForm 组件：遍历 schema.properties 渲染对应控件
function SchemaForm({ schema, value, onChange }) {
  return (
    <div>
      {Object.entries(schema.properties).map(([key, fieldSchema]) => (
        <FormField
          key={key}
          label={fieldSchema.title}
          value={value[key]}
          onChange={v => onChange({ ...value, [key]: v })}
          fieldSchema={fieldSchema}
        />
      ))}
    </div>
  );
}

function FormField({ label, value, onChange, fieldSchema }) {
  const widget = WIDGET_MAP[fieldSchema.format ?? fieldSchema.type];
  const Widget = widget ?? TextInput;
  return (
    <label>
      {label}
      <Widget value={value} onChange={onChange} schema={fieldSchema} />
    </label>
  );
}
```

### 拖拽实现（dnd-kit）

```typescript
// 编辑器画布（放置区）
function Canvas({ schema, onSchemaChange }) {
  const { setNodeRef } = useDroppable({ id: 'canvas' });
  
  return (
    <DndContext onDragEnd={handleDragEnd}>
      <div ref={setNodeRef} className="canvas">
        {schema.components.map(node => (
          <DraggableNode
            key={node.id}
            node={node}
            onSelect={setSelectedId}
            isSelected={selectedId === node.id}
          />
        ))}
      </div>
    </DndContext>
  );
  
  function handleDragEnd(event) {
    const { active, over } = event;
    if (!over) return;
    
    // 从组件面板拖入：新增节点
    if (active.data.current?.source === 'panel') {
      const newNode = createNode(active.data.current.type);
      onSchemaChange(addComponent(schema, newNode));
      return;
    }
    
    // 画布内排序：调整顺序
    if (active.id !== over.id) {
      onSchemaChange(reorderComponents(schema, active.id, over.id));
    }
  }
}
```

### Undo/Redo（历史记录）

```typescript
// 用不可变数据 + 历史栈实现
function useSchemaHistory(initialSchema: PageSchema) {
  const [past, setPast] = useState<PageSchema[]>([]);
  const [present, setPresent] = useState(initialSchema);
  const [future, setFuture] = useState<PageSchema[]>([]);
  
  const update = useCallback((newSchema: PageSchema) => {
    setPast(p => [...p.slice(-50), present]); // 最多保存 50 步
    setPresent(newSchema);
    setFuture([]); // 新操作清除 future
  }, [present]);
  
  const undo = useCallback(() => {
    if (!past.length) return;
    setFuture(f => [present, ...f]);
    setPresent(past[past.length - 1]);
    setPast(p => p.slice(0, -1));
  }, [past, present]);
  
  const redo = useCallback(() => {
    if (!future.length) return;
    setPast(p => [...p, present]);
    setPresent(future[0]);
    setFuture(f => f.slice(1));
  }, [future, present]);
  
  // 键盘快捷键
  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      if (e.metaKey && e.key === 'z') { e.shiftKey ? redo() : undo(); }
    };
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [undo, redo]);
  
  return { schema: present, update, undo, redo, canUndo: past.length > 0, canRedo: future.length > 0 };
}
```

### 渲染器（Schema → React）

```typescript
// 核心：根据 type 动态渲染组件，编辑器和生产环境共用
const COMPONENT_MAP: Record<string, React.ComponentType<any>> = {
  Banner: BannerComponent,
  Countdown: CountdownComponent,
  ProductList: ProductListComponent,
  Button: ButtonComponent,
  Text: TextComponent,
};

function SchemaRenderer({ schema, mode = 'preview' }: {
  schema: PageSchema;
  mode: 'edit' | 'preview';
}) {
  return (
    <div style={{ backgroundColor: schema.meta.backgroundColor }}>
      {schema.components.map(node => (
        <NodeRenderer key={node.id} node={node} mode={mode} />
      ))}
    </div>
  );
}

function NodeRenderer({ node, mode }) {
  const Component = COMPONENT_MAP[node.type];
  if (!Component) {
    console.warn(`Unknown component type: ${node.type}`);
    return null;
  }
  return (
    <div style={node.style} data-node-id={mode === 'edit' ? node.id : undefined}>
      <Component {...node.props} />
      {node.children?.map(child => <NodeRenderer key={child.id} node={child} mode={mode} />)}
    </div>
  );
}
```

---

## 难点与解法

| 难点 | 解法 |
|------|------|
| 嵌套组件的 undo/redo（深度修改定位）| 用 immer + 路径定位（`components[0].children[1].props`），保持不可变 |
| 跨 iframe 通信（编辑器 ↔ 预览帧）| postMessage + MessageChannel，Schema 变化实时推送给 iframe |
| 组件注册与扩展（不改平台代码加新组件）| 插件化：组件包含 meta/schema/component 三元组，动态注册 |
| 拖拽排序与嵌套容器兼容 | dnd-kit 的 SortableContext + DroppableContainer 嵌套方案 |

---

## 结果

- 活动页上线周期：**3天 → 30分钟**（营销同学自助完成）
- 前端处理营销需求的工时：**每周 20+ 小时 → 2 小时**（只需组件维护）
- 接入组件数量：22 个基础组件 + 8 个业务组件
- 累计搭建页面 **300+** 个，线上稳定运行，零重大事故
