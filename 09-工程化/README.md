# 前端工程化知识体系与面试题

## 一、Webpack 核心

### 核心概念
```javascript
// webpack.config.js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  // 入口
  entry: {
    main: './src/index.js',
    vendor: ['react', 'react-dom'] // 手动分包
  },
  
  // 输出
  output: {
    filename: '[name].[contenthash:8].js', // contenthash：内容不变则 hash 不变
    path: path.resolve(__dirname, 'dist'),
    clean: true, // 每次构建清理 dist
  },
  
  // 模式：development / production / none
  mode: 'production',
  
  // Loader：转换文件（从右到左，从下到上执行）
  module: {
    rules: [
      {
        test: /\.(js|jsx|ts|tsx)$/,
        exclude: /node_modules/,
        use: ['babel-loader']
      },
      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader, // 提取 CSS 到文件（生产用）
          // 'style-loader', // 注入 <style>（开发用）
          'css-loader',
          'postcss-loader' // autoprefixer 等
        ]
      },
      {
        test: /\.(png|jpg|gif|svg)$/,
        type: 'asset', // webpack5 内置，替代 url-loader/file-loader
        parser: { dataUrlCondition: { maxSize: 8 * 1024 } } // 8KB 以下转 base64
      }
    ]
  },
  
  // Plugin：扩展 webpack 功能（操作整个构建流程）
  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].[contenthash:8].css' }),
  ],
  
  // 代码分割
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        }
      }
    },
    runtimeChunk: 'single', // 提取运行时代码
  },
  
  // 别名
  resolve: {
    alias: { '@': path.resolve(__dirname, 'src') },
    extensions: ['.ts', '.tsx', '.js', '.jsx']
  },
  
  // Source Map
  devtool: 'source-map', // 生产：source-map；开发：eval-cheap-module-source-map
};
```

### Loader vs Plugin
```
Loader：
  - 在模块加载时转换文件内容（.ts → .js, .scss → .css）
  - 是一个函数：(content, map, meta) => newContent
  - 执行顺序：从右到左（rules 数组从下到上）

Plugin：
  - 通过 webpack 的钩子（Tapable）扩展构建流程
  - 可以做 Loader 做不到的事：生成文件、优化、分析等
  - 例：HtmlWebpackPlugin, DefinePlugin, BundleAnalyzerPlugin
```

### Webpack 构建流程
```
初始化参数 → 创建 Compiler → 加载 Plugin（注册钩子）
→ 确定 Entry → 编译模块（Loader 处理）
→ 分析依赖（AST）→ 递归处理所有模块
→ 生成 Chunk → 生成 Bundle（assets）→ 输出文件
```

---

## 二、Vite

```javascript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  
  resolve: {
    alias: { '@': path.resolve(__dirname, 'src') }
  },
  
  server: {
    port: 3000,
    proxy: {
      '/api': { target: 'http://localhost:8080', changeOrigin: true }
    }
  },
  
  build: {
    outDir: 'dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        // 手动分包
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
          'ui-vendor': ['antd'],
        }
      }
    }
  },
  
  // CSS
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`
      }
    }
  }
});
```

**Vite 为什么快**：
```
开发模式：
  - 利用浏览器原生 ESM（ES Modules），无需打包
  - 按需编译：只编译当前访问到的文件
  - esbuild 预构建依赖（Go 语言，比 JS 快 10-100x）
  - HMR 精确热更新（只更新变化的模块）

生产构建：
  - 使用 Rollup（生态成熟，Tree Shaking 更优）
  - 不用 esbuild 构建（Rollup 插件生态更好）
```

**Vite vs Webpack**：

| | Vite | Webpack |
|--|--|--|
| 开发启动 | 快（毫秒级） | 慢（需先打包）|
| HMR | 快（模块粒度）| 相对慢 |
| 生产构建 | Rollup | 自身 |
| 生态 | 较新 | 成熟丰富 |
| 配置 | 简单 | 复杂但灵活 |
| 旧浏览器支持 | 需 @vitejs/plugin-legacy | 更好 |

---

## 三、Babel

```javascript
// babel.config.js
module.exports = {
  presets: [
    ['@babel/preset-env', {
      targets: '> 0.25%, not dead',
      useBuiltIns: 'usage', // 按需注入 polyfill
      corejs: 3,
    }],
    ['@babel/preset-react', { runtime: 'automatic' }], // React 17+ 无需 import React
    '@babel/preset-typescript',
  ],
  plugins: [
    '@babel/plugin-proposal-decorators', // 装饰器
    ['@babel/plugin-transform-runtime', { corejs: 3 }], // 复用 helpers，减少体积
  ]
};

// AST 转换流程
// 源码 → Parse（词法/语法分析）→ AST
// → Transform（Plugin 遍历/修改 AST）
// → Generate（AST → 目标代码 + Source Map）
```

---

## 四、包管理器

```bash
# npm workspace
# package.json
{
  "workspaces": ["packages/*", "apps/*"]
}

# pnpm workspace（推荐 Monorepo）
# pnpm-workspace.yaml
packages:
  - 'packages/*'
  - 'apps/*'

# pnpm 的优势：
# 1. 硬链接：相同版本的包只存一份（节省磁盘）
# 2. 软链接：node_modules 结构与依赖树一致（避免幽灵依赖）
# 3. 安装速度比 npm/yarn 快

# 常用命令
pnpm install                          # 安装所有依赖
pnpm add lodash                       # 添加依赖
pnpm add -D typescript                # 添加开发依赖
pnpm --filter @myapp/utils add axios  # 给特定包添加依赖
pnpm -r run build                     # 在所有包中运行 build
```

---

## 五、Monorepo

```
常用方案：
  - pnpm workspace + Turborepo（推荐）
  - Nx
  - Lerna（较老）

Turborepo 特性：
  - 任务并行执行
  - 智能缓存（本地缓存/远程缓存）
  - 增量构建（只构建变化的包）
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"], // 依赖的包先构建
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": []
    },
    "lint": {
      "outputs": []
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

---

## 六、代码质量工具

```javascript
// ESLint 配置（eslint.config.js，Flat Config）
import js from '@eslint/js';
import tsPlugin from '@typescript-eslint/eslint-plugin';
import tsParser from '@typescript-eslint/parser';

export default [
  js.configs.recommended,
  {
    files: ['**/*.{ts,tsx}'],
    languageOptions: { parser: tsParser },
    plugins: { '@typescript-eslint': tsPlugin },
    rules: {
      'no-console': 'warn',
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    }
  }
];

// Prettier 配置
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}

// husky + lint-staged（提交前检查）
// .husky/pre-commit
npx lint-staged

// .lintstagedrc.json
{
  "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
  "*.{css,scss,json,md}": ["prettier --write"]
}

// commitlint（规范提交信息）
// commitlint.config.js
module.exports = { extends: ['@commitlint/config-conventional'] };
// feat/fix/docs/style/refactor/test/chore
```

---

## 七、CI/CD 与自动化

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm run lint
      - run: pnpm run type-check
      - run: pnpm run test --coverage
      - run: pnpm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to production
        run: |
          # 部署脚本
```

---

## 面试题

### Q1：Webpack 中 Loader 和 Plugin 的区别？

**答：**

> **Loader**：文件转换器。当 webpack 遇到不认识的文件类型（非 JS），用 Loader 将其转换为 webpack 能处理的模块。本质是一个函数，接受源文件内容，返回转换后内容。执行顺序从右到左（链式）。

> **Plugin**：功能扩展。通过 webpack 的 Tapable 钩子系统，在构建的各个阶段执行自定义逻辑。能做 Loader 做不到的事：生成 HTML 文件、提取 CSS、压缩 bundle、分析包体积等。

**记忆技巧**：Loader 是文件翻译官，Plugin 是流程中的定制插件。

---

### Q2：Webpack 如何做性能优化？

**答（分构建速度和产物体积两个维度）**：

**构建速度**：
```javascript
// 1. 缩小 Loader 作用范围
{ test: /\.js$/, exclude: /node_modules/, use: 'babel-loader' }

// 2. cache（持久化缓存，webpack5 内置）
{ cache: { type: 'filesystem' } }

// 3. thread-loader（多进程，大项目用）
{ use: ['thread-loader', 'babel-loader'] }

// 4. esbuild-loader 替代 babel-loader（更快）
{ test: /\.tsx?$/, use: 'esbuild-loader', options: { loader: 'tsx' } }
```

**产物体积**：
```javascript
// 1. Tree Shaking（自动，mode=production + ESM）
// 2. SplitChunks 代码分割
// 3. 按需引入（antd/lodash-es）
// 4. 压缩（TerserPlugin + CssMinimizerPlugin）
// 5. 图片压缩（image-webpack-loader）
// 6. externals 外链 CDN（不打进 bundle）
externals: { react: 'React', 'react-dom': 'ReactDOM' }
```

---

### Q3：什么是 Tree Shaking，如何让代码支持 Tree Shaking？

**答：**

> Tree Shaking 是在打包时移除未使用代码（Dead Code Elimination）的优化手段。利用 ES Module 的**静态分析**特性（import/export 是编译时确定的），找出未使用的导出并删除。

**让代码支持 Tree Shaking 的条件**：
1. 使用 ES Module（不用 CommonJS `require`）
2. `package.json` 中设置 `"sideEffects": false`，或列出有副作用的文件
3. `mode: 'production'`（会自动启用 TerserPlugin 删除无用代码）
4. 按需导入（避免 `import _ from 'lodash'`，用 `import { debounce } from 'lodash-es'`）

```javascript
// 不好：整个 lodash 都被打入 bundle
import _ from 'lodash';
_.debounce(fn, 300);

// 好：只引入需要的函数
import { debounce } from 'lodash-es';
debounce(fn, 300);

// package.json 标记副作用
{
  "sideEffects": ["*.css", "*.scss", "./src/polyfills.js"]
  // 或 "sideEffects": false（没有任何副作用）
}
```

---

### Q4：说说你们项目的构建和部署流程？

**答（参考话术）**：

> 我们项目采用 Git Flow + CI/CD 的方式：

1. **代码提交**：pre-commit 钩子执行 lint-staged（ESLint + Prettier），commit-msg 用 commitlint 校验格式
2. **PR 阶段**：GitHub Actions 自动触发 CI，运行单元测试、类型检查、构建验证
3. **合并到 develop**：自动部署到测试环境（Docker 镜像构建 → 推送到镜像仓库 → 触发 K8s 滚动更新）
4. **合并到 main**：同上，部署到生产环境（需要手动审批）
5. **构建优化**：
   - 基于 pnpm cache + Turborepo 增量构建，未变化的包不重新构建
   - 静态资源上传 CDN，HTML 文件部署到 Nginx
   - 配置 CSP Header、HSTS 等安全 Header
