# 26 - 编译原理与 AST 实战

> 词法分析、语法分析、AST 结构、Babel 插件开发、webpack Loader 开发、代码转换实战。

---

## 一、编译器基础概念

```
源代码（Source Code）
    ↓ 词法分析（Lexical Analysis / Tokenizer）
Token 流（Token Stream）
    ↓ 语法分析（Parsing）
抽象语法树（AST）
    ↓ 语义分析 / 转换（Transform）
新 AST
    ↓ 代码生成（Code Generation）
目标代码（Target Code）
```

### 手写迷你编译器

```typescript
// 编译 `add(2, subtract(4, 2))` → `(2 + (4 - 2))`

// ===== 第1步：词法分析（Tokenizer）=====
type Token =
  | { type: 'paren'; value: '(' | ')' }
  | { type: 'name'; value: string }
  | { type: 'number'; value: string };

function tokenize(input: string): Token[] {
  const tokens: Token[] = [];
  let i = 0;
  
  while (i < input.length) {
    let char = input[i];
    
    if (char === '(' || char === ')') {
      tokens.push({ type: 'paren', value: char as '(' | ')' });
      i++;
      continue;
    }
    
    if (/\s/.test(char)) { i++; continue; }
    
    if (/[0-9]/.test(char)) {
      let num = '';
      while (/[0-9]/.test(input[i])) num += input[i++];
      tokens.push({ type: 'number', value: num });
      continue;
    }
    
    if (/[a-z]/i.test(char)) {
      let name = '';
      while (/[a-z]/i.test(input[i])) name += input[i++];
      tokens.push({ type: 'name', value: name });
      continue;
    }
    
    throw new TypeError(`Unknown char: ${char}`);
  }
  
  return tokens;
}

// ===== 第2步：语法分析（Parser）→ AST =====
type ASTNode =
  | { type: 'Program'; body: ASTNode[] }
  | { type: 'CallExpression'; name: string; params: ASTNode[] }
  | { type: 'NumberLiteral'; value: string };

function parse(tokens: Token[]): ASTNode {
  let current = 0;
  
  function walk(): ASTNode {
    let token = tokens[current];
    
    if (token.type === 'number') {
      current++;
      return { type: 'NumberLiteral', value: token.value };
    }
    
    if (token.type === 'paren' && token.value === '(') {
      token = tokens[++current]; // 跳过 '('，读函数名
      const node: ASTNode = { type: 'CallExpression', name: (token as any).value, params: [] };
      token = tokens[++current]; // 跳过函数名
      
      while (!(token.type === 'paren' && token.value === ')')) {
        (node as any).params.push(walk());
        token = tokens[current];
      }
      current++; // 跳过 ')'
      return node;
    }
    
    throw new TypeError(`Unexpected token: ${token.type}`);
  }
  
  const ast: ASTNode = { type: 'Program', body: [] };
  while (current < tokens.length) ast.body.push(walk());
  return ast;
}

// ===== 第3步：代码生成（Code Generator）=====
function generate(node: ASTNode): string {
  switch (node.type) {
    case 'Program':
      return node.body.map(generate).join('\n');
    case 'NumberLiteral':
      return node.value;
    case 'CallExpression': {
      const opMap: Record<string, string> = { add: '+', subtract: '-', multiply: '*' };
      const op = opMap[node.name] ?? node.name;
      const params = node.params.map(generate);
      if (params.length === 2 && op in opMap) {
        return `(${params[0]} ${op} ${params[1]})`;
      }
      return `${node.name}(${params.join(', ')})`;
    }
    default:
      throw new TypeError(`Unknown node type: ${(node as any).type}`);
  }
}

// 测试
const input = 'add(2, subtract(4, 2))';
const tokens = tokenize(input);
const ast = parse(tokens);
const output = generate(ast); // → "(2 + (4 - 2))"
console.log(output);
```

---

## 二、Babel 插件开发

### AST Explorer 工具

> 在线查看任意代码的 AST：**astexplorer.net**（选 `@babel/parser`）

```javascript
// 输入代码：const x = 1 + 2;
// AST 结构（简化）：
{
  type: "VariableDeclaration",
  kind: "const",
  declarations: [{
    type: "VariableDeclarator",
    id: { type: "Identifier", name: "x" },
    init: {
      type: "BinaryExpression",
      operator: "+",
      left: { type: "NumericLiteral", value: 1 },
      right: { type: "NumericLiteral", value: 2 }
    }
  }]
}
```

### 插件1：自动移除 console.log

```javascript
// babel-plugin-remove-console.js
module.exports = function removeConsolePlugin({ types: t }) {
  return {
    name: 'remove-console',
    visitor: {
      // 遍历所有 CallExpression（函数调用）
      CallExpression(path) {
        const { callee } = path.node;
        
        // 匹配 console.xxx()
        if (
          t.isMemberExpression(callee) &&
          t.isIdentifier(callee.object, { name: 'console' })
        ) {
          // 生产环境才移除（通过 babel state 传参）
          const envs = path.state?.opts?.environments ?? ['production'];
          if (envs.includes(process.env.NODE_ENV)) {
            path.remove(); // 从 AST 中删除该节点
          }
        }
      },
    },
  };
};

// babel.config.js
module.exports = {
  plugins: [
    ['./babel-plugin-remove-console', { environments: ['production'] }],
  ],
};
```

### 插件2：自动添加函数错误捕获（AOP）

```javascript
// babel-plugin-auto-try-catch.js
// 将 async function 自动包一层 try/catch

module.exports = function({ types: t }) {
  return {
    visitor: {
      // 匹配带有 @auto-catch 注释的 async 函数
      FunctionDeclaration(path) {
        if (!path.node.async) return;
        const leadingComments = path.node.leadingComments ?? [];
        if (!leadingComments.some(c => c.value.includes('@auto-catch'))) return;
        
        const originalBody = path.node.body;
        
        // 包装成 try { ...original } catch(e) { console.error(e); }
        const tryCatch = t.tryStatement(
          originalBody,
          t.catchClause(
            t.identifier('__err__'),
            t.blockStatement([
              t.expressionStatement(
                t.callExpression(
                  t.memberExpression(t.identifier('console'), t.identifier('error')),
                  [t.identifier('__err__')]
                )
              ),
            ])
          )
        );
        
        path.node.body = t.blockStatement([tryCatch]);
      },
    },
  };
};

// 使用效果：
// Before:
// /** @auto-catch */
// async function fetchData() { ... }
// After 编译：
// async function fetchData() { try { ... } catch(__err__) { console.error(__err__) } }
```

### 插件3：import 路径别名替换

```javascript
// babel-plugin-alias.js
// 将 import xx from '@/components/Foo' → import xx from '../../components/Foo'

const path = require('path');

module.exports = function({ types: t }) {
  return {
    visitor: {
      ImportDeclaration(nodePath, state) {
        const source = nodePath.node.source.value;
        const aliases = state.opts.alias ?? {};
        
        for (const [alias, target] of Object.entries(aliases)) {
          if (source.startsWith(alias)) {
            const absoluteTarget = path.resolve(target, source.slice(alias.length));
            const filePath = state.file.opts.filename ?? '';
            const relative = path.relative(path.dirname(filePath), absoluteTarget);
            const newSource = relative.startsWith('.') ? relative : `./${relative}`;
            
            nodePath.node.source = t.stringLiteral(newSource);
            break;
          }
        }
      },
    },
  };
};
```

---

## 三、webpack Loader 开发

```javascript
// loader 是一个函数：接收源码 → 返回转换后的代码

// 示例1：markdown-loader（将 .md 转为 React 组件）
const { marked } = require('marked');

module.exports = function markdownLoader(source) {
  // this.cacheable() 启用缓存
  this.cacheable && this.cacheable();
  
  const html = marked(source);
  // 返回合法的 JS 模块
  return `
    import React from 'react';
    export default function MarkdownDoc() {
      return React.createElement('div', {
        dangerouslySetInnerHTML: { __html: ${JSON.stringify(html)} }
      });
    }
  `;
};

// 示例2：自动添加 CSS Scoped 前缀
module.exports = function scopedCSSLoader(source) {
  const id = this.resourcePath.replace(/[^\w]/g, '_');
  // 给每个选择器加前缀 [data-v-xxx]
  return source.replace(/([.#\w][^{,]+)\s*\{/g, `[data-v-${id}] $1 {`);
};

// 异步 loader（需要异步操作时）
module.exports = function asyncLoader(source) {
  const callback = this.async(); // 获取异步回调
  
  someAsyncOperation(source)
    .then(result => callback(null, result))    // null 表示无错误
    .catch(err => callback(err));
};

// webpack.config.js 中使用自定义 loader
module.exports = {
  module: {
    rules: [
      {
        test: /\.md$/,
        use: [
          { loader: 'babel-loader' },
          { loader: path.resolve('./loaders/markdown-loader') },
        ],
      },
    ],
  },
  resolveLoader: {
    modules: ['node_modules', path.resolve('./loaders')], // 自定义 loader 目录
  },
};
```

---

## 四、代码转换实战（@babel/core 编程式使用）

```typescript
import { transform } from '@babel/core';
import { parse } from '@babel/parser';
import traverse from '@babel/traverse';
import generate from '@babel/generator';
import * as t from '@babel/types';

// 实战：自动给所有函数调用添加埋点
function addTracking(code: string): string {
  const ast = parse(code, {
    sourceType: 'module',
    plugins: ['typescript', 'jsx'],
  });
  
  traverse(ast, {
    // 进入函数时（enter）
    FunctionDeclaration: {
      enter(path) {
        const funcName = path.node.id?.name ?? 'anonymous';
        
        // 在函数体第一行插入：__track__('funcName');
        const trackCall = t.expressionStatement(
          t.callExpression(t.identifier('__track__'), [t.stringLiteral(funcName)])
        );
        path.node.body.body.unshift(trackCall);
      },
    },
  });
  
  const { code: output } = generate(ast, { retainLines: true });
  return output;
}

// 实战：提取所有 i18n 字符串
function extractI18nKeys(code: string): string[] {
  const ast = parse(code, { sourceType: 'module', plugins: ['typescript', 'jsx'] });
  const keys: string[] = [];
  
  traverse(ast, {
    CallExpression(path) {
      // 匹配 t('key') 或 i18n.t('key')
      const callee = path.node.callee;
      const isI18nCall =
        (t.isIdentifier(callee) && callee.name === 't') ||
        (t.isMemberExpression(callee) && t.isIdentifier(callee.property, { name: 't' }));
      
      if (isI18nCall) {
        const firstArg = path.node.arguments[0];
        if (t.isStringLiteral(firstArg)) {
          keys.push(firstArg.value);
        }
      }
    },
  });
  
  return [...new Set(keys)]; // 去重
}
```

---

## 五、面试高频题

**Q：Babel 的工作原理是什么？**
> 三个阶段：1) **Parse**：@babel/parser 将源码解析为 AST（支持 JSX/TypeScript/装饰器等）；2) **Transform**：Plugins 遍历 AST，按照 visitor 模式修改节点（增/删/改）；3) **Generate**：@babel/generator 将修改后的 AST 生成目标代码 + source map。Preset 是 plugin 的集合（如 preset-env 包含几十个 plugin）。

**Q：webpack Loader 和 Plugin 的区别？**
> Loader：文件转换器，在模块加载时转换文件内容（从右到左链式执行），本质是一个函数。Plugin：扩展 webpack 构建流程，通过钩子（tapable）在特定时机执行逻辑（如压缩、注入环境变量、生成 HTML），本质是一个有 `apply` 方法的类。

**Q：手写一个简单的 AST 遍历器？**
```javascript
function traverse(node, visitor) {
  const method = visitor[node.type];
  if (method) method(node);
  
  Object.values(node).forEach(child => {
    if (Array.isArray(child)) {
      child.forEach(c => c?.type && traverse(c, visitor));
    } else if (child?.type) {
      traverse(child, visitor);
    }
  });
}
```

**Q：如何用 Babel 插件实现按需引入（类似 babel-plugin-import）？**
> 拦截 `ImportDeclaration`，将 `import { Button, Input } from 'antd'` 转换为：
> `import Button from 'antd/es/button'`
> `import Input from 'antd/es/input'`
> 核心是读取 named imports，按照组件名生成对应的深路径 import，同时可以自动引入对应 CSS 文件。
