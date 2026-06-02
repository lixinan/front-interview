# 34 - AI 辅助开发

> GitHub Copilot 使用技巧、提示词工程、AI 代码审查、AI 辅助重构、研发提效实践。

---

## 一、GitHub Copilot 高效使用

### 让 Copilot 生成更精准的代码

```typescript
// ❌ 坏的注释（太模糊）
// 处理用户数据
function process(data: any) { ... }

// ✅ 好的注释（具体描述输入/输出/约束）
/**
 * 将后端返回的扁平用户列表转为树形结构
 * @param users 包含 id 和 parentId 的扁平数组，根节点 parentId 为 null
 * @returns 树形结构数组（每个节点包含 children 字段）
 * @example
 * buildTree([
 *   { id: 1, name: 'A', parentId: null },
 *   { id: 2, name: 'B', parentId: 1 },
 * ]) → [{ id: 1, name: 'A', children: [{ id: 2, ... }] }]
 */
function buildTree(users: User[]): TreeNode[] { ... }
// Copilot 看到这种注释，生成的代码准确率显著提高
```

### 有效的 Copilot 触发技巧

```typescript
// 技巧1：用函数签名 + JSDoc 驱动实现
/**
 * 防抖函数
 * @param fn 需要防抖的函数
 * @param delay 延迟毫秒数
 * @param options.leading 是否在前沿触发（默认 false）
 */
function debounce<T extends (...args: unknown[]) => unknown>(
  fn: T,
  delay: number,
  options?: { leading?: boolean }
): (...args: Parameters<T>) => void {
  // 光标放在这里，按 Tab 接受 Copilot 的实现建议
}

// 技巧2：写出测试用例，让 Copilot 写实现
test('should debounce function calls', () => {
  const fn = jest.fn();
  const debounced = debounce(fn, 100);
  debounced(); debounced(); debounced();
  jest.advanceTimersByTime(100);
  expect(fn).toHaveBeenCalledTimes(1);
});
// 写完测试后，在实现文件里 Copilot 会根据测试生成符合预期的代码

// 技巧3：用 "// Step 1:", "// Step 2:" 引导分步实现
async function syncUserData(userId: string) {
  // Step 1: 从缓存读取用户数据
  
  // Step 2: 如果缓存未命中，从 API 获取
  
  // Step 3: 更新缓存，TTL 5 分钟
  
  // Step 4: 返回用户数据
}

// 技巧4：在文件头加上上下文注释
// Context: React 18, TypeScript 5, Tailwind CSS v3, Zustand v4
// This is a dashboard page for an e-commerce admin panel
```

---

## 二、提示词工程（代码相关）

### 常用提示词模板

```markdown
# 代码生成
帮我用 TypeScript 实现一个 [功能描述]。
要求：
- 使用 [技术/库]
- 处理 [边界情况]
- 添加 [错误处理]
- 输出格式：[接口/函数/类]

---

# 代码审查
请审查以下代码，从这几个角度给出反馈：
1. 潜在的 bug 或边界情况
2. 性能问题
3. 安全漏洞（XSS/CSRF/注入等）
4. 可读性和可维护性
5. 是否符合 [React/TypeScript/...] 最佳实践

[粘贴代码]

---

# 代码重构
请重构以下代码，目标：
- 消除重复逻辑
- 提高可读性
- 保持功能不变
- 保留原有的 TypeScript 类型

[粘贴代码]

---

# 解释代码
请解释以下代码的作用，特别说明：
- 核心逻辑
- 为什么这样写（设计意图）
- 可能的潜在问题

[粘贴代码]

---

# 写测试
为以下函数/组件编写单元测试，使用 Vitest + Testing Library：
- 覆盖主流程
- 覆盖边界情况：[列举]
- mock 以下依赖：[列举]

[粘贴被测代码]
```

### 进阶提示词技巧

```markdown
# 角色设定（提升输出质量）
你是一个有 10 年经验的 React 高级工程师，专注性能优化。
请从性能角度审查这个组件，指出所有可能导致不必要重渲染的问题。

# 思维链（Chain of Thought）
请一步一步思考如何实现一个 [功能]：
1. 先分析需求
2. 列出可能的方案
3. 比较各方案的优缺点
4. 给出最终推荐和实现代码

# 限制条件
实现以下功能，但有约束：
- 不能使用第三方库（只用原生 API）
- 需要兼容 IE11
- 代码行数不超过 50 行

# 输出格式控制
请以 JSON 格式返回技术选型分析结果：
{
  "options": [{ "name": "", "pros": [], "cons": [], "score": 0 }],
  "recommendation": ""
}
```

---

## 三、AI 辅助日常研发工作流

### 需求分析 → 技术方案

```markdown
以下是产品需求文档（PRD），请帮我：
1. 识别前端需要实现的核心功能点
2. 指出技术难点和风险
3. 估算工作量（以天为单位）
4. 给出技术实现思路

[粘贴 PRD]
```

### 代码 Review 辅助

```typescript
// 在 CI 中集成 AI Code Review（GitHub Actions）

// .github/workflows/ai-review.yml
// name: AI Code Review
// on: [pull_request]
// jobs:
//   review:
//     runs-on: ubuntu-latest
//     steps:
//       - uses: actions/checkout@v4
//       - name: AI Review
//         uses: coderabbitai/ai-pr-reviewer@latest   # 或 sourcery-ai/action

// 使用 AI 生成 PR 描述
// Git commit 后，让 AI 根据 diff 生成 PR description：
// "请根据以下 git diff，生成一份 Pull Request 描述，包括：变更内容、测试方法、注意事项"
```

### AI 驱动的调试

```markdown
# 调试提示词模板
我遇到了一个 bug，以下是相关信息：

## 错误信息
[粘贴错误堆栈]

## 复现步骤
1. ...

## 相关代码
[粘贴代码片段]

## 我已尝试过
- [已尝试的方法]

请分析可能的原因并给出解决方案。
```

---

## 四、AI 辅助代码示例

### 让 AI 生成 Zustand Store 的完整流程

```typescript
// 输入给 AI 的提示：
// "帮我用 Zustand + immer 实现一个购物车 store，需要：
//  - 添加/删除/修改数量
//  - 自动计算总价
//  - 持久化到 localStorage
//  - TypeScript 严格类型"

// AI 生成的代码：
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';
import { persist } from 'zustand/middleware';

interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  totalPrice: number;
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clear: () => void;
}

const useCartStore = create<CartStore>()(
  persist(
    immer((set, get) => ({
      items: [],
      totalPrice: 0,

      addItem(item) {
        set(state => {
          const existing = state.items.find(i => i.id === item.id);
          if (existing) {
            existing.quantity++;
          } else {
            state.items.push({ ...item, quantity: 1 });
          }
          state.totalPrice = calcTotal(state.items);
        });
      },

      removeItem(id) {
        set(state => {
          state.items = state.items.filter(i => i.id !== id);
          state.totalPrice = calcTotal(state.items);
        });
      },

      updateQuantity(id, quantity) {
        set(state => {
          const item = state.items.find(i => i.id === id);
          if (item) {
            item.quantity = Math.max(0, quantity);
            if (item.quantity === 0) {
              state.items = state.items.filter(i => i.id !== id);
            }
            state.totalPrice = calcTotal(state.items);
          }
        });
      },

      clear() {
        set(state => { state.items = []; state.totalPrice = 0; });
      },
    })),
    { name: 'cart-storage' }
  )
);

const calcTotal = (items: CartItem[]) =>
  items.reduce((sum, item) => sum + item.price * item.quantity, 0);
```

---

## 五、AI 工具选型

| 工具 | 适合场景 | 特点 |
|------|---------|------|
| GitHub Copilot | 日常编码补全 | IDE 集成最佳，上下文感知强 |
| Cursor | 大规模代码修改/重构 | 理解整个代码库，支持 Composer 批量修改 |
| Claude | 复杂逻辑分析、文档撰写 | 长上下文，解释能力强 |
| ChatGPT | 技术咨询、代码审查 | 通用，GPT-4o 代码能力强 |
| Codeium | 免费 Copilot 替代 | 个人免费使用 |
| v0.dev | UI 组件快速原型 | 基于 shadcn/ui，前端专用 |

---

## 六、AI 辅助开发的边界

```markdown
## 适合让 AI 做的
✅ 写样板代码（CRUD、表单验证）
✅ 生成单元测试
✅ 代码格式化和重构建议
✅ 解释复杂代码
✅ 翻译/注释
✅ 正则表达式
✅ SQL 查询优化
✅ 文档和注释

## 不适合完全交给 AI 的
❌ 核心业务逻辑（需要深入理解业务）
❌ 安全敏感代码（可能引入漏洞，必须人工审查）
❌ 系统架构设计（AI 给的是通用方案，不了解你的约束）
❌ 性能优化最终决策（需要真实数据 profile）

## 人机协作最佳实践
- AI 生成 → 人工审查 → 再调整（不要无脑 Ctrl+V）
- 用 AI 加速你理解的部分，不要用 AI 绕过你不理解的部分
- 生成的代码要跑测试，不要假设 AI 的代码是正确的
- 告诉 AI 你的技术栈版本（GPT 训练数据有截止日期）
```

---

## 七、面试高频题

**Q：你在实际工作中是怎么用 AI 辅助开发的？**
> 主要三个场景：① **样板代码生成**——写 Zustand store、React Hook、接口类型定义这类有模式的代码，AI 很准确，节省 70%；② **代码解释和重构建议**——接手遗留代码时先让 AI 解释，再讨论优化方向；③ **写测试**——描述要测的行为，AI 生成测试骨架，人工补充边界情况。关键原则是"AI 加速，人工验证"，生成的代码必须经过代码审查和测试，不会无脑使用。

**Q：AI 辅助开发会不会导致工程师能力退化？**
> 有这个风险，但可以管理。我的做法是：复杂问题先自己想方案，再看 AI 的建议，对比学习；对 AI 生成的代码要能解释清楚每一行，不能解释就重写；把 AI 当结对编程的初级同事——它可以打草稿，但你要负责最终质量。AI 最大的价值是解放我处理重复性工作，让我有更多时间关注系统设计和业务理解，这两块 AI 目前还不能替代。
