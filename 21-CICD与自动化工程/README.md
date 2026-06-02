# 21 - CI/CD 与自动化工程实践

> 自动化测试体系、代码规范工具链、CI/CD 流水线、前端监控告警全覆盖。

---

## 一、自动化测试体系

### 测试分层（测试金字塔）

```
          ╱ E2E ╲           少量（慢、成本高）
         ╱ 集成测试 ╲        中量
        ╱ 单元测试    ╲      大量（快、成本低）
```

| 类型 | 工具 | 测试目标 | 比例建议 |
|------|------|---------|---------|
| 单元测试 | Vitest / Jest | 纯函数、Hook、工具函数 | 70% |
| 集成测试 | React Testing Library | 组件交互、多组件协作 | 20% |
| E2E 测试 | Playwright / Cypress | 用户完整流程 | 10% |

### 单元测试（Vitest）

```typescript
// utils/format.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { formatPrice, formatDate, debounce } from './format';

describe('formatPrice', () => {
  it('格式化正数金额', () => {
    expect(formatPrice(1234.5)).toBe('¥1,234.50');
  });
  it('处理 0', () => {
    expect(formatPrice(0)).toBe('¥0.00');
  });
  it('处理负数', () => {
    expect(formatPrice(-100)).toBe('-¥100.00');
  });
});

describe('debounce', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());
  
  it('延迟执行', () => {
    const fn = vi.fn();
    const debounced = debounce(fn, 300);
    
    debounced('a'); debounced('b'); debounced('c');
    expect(fn).not.toHaveBeenCalled(); // 还没到 300ms
    
    vi.advanceTimersByTime(300);
    expect(fn).toHaveBeenCalledTimes(1);
    expect(fn).toHaveBeenCalledWith('c'); // 只执行最后一次
  });
});
```

### 组件测试（React Testing Library）

```typescript
// components/UserCard.test.tsx
import { render, screen, userEvent, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { vi } from 'vitest';
import UserCard from './UserCard';
import * as api from '../api/user';

// RTL 哲学：测试用户行为，而非实现细节
describe('UserCard', () => {
  const setup = (props = {}) => {
    const queryClient = new QueryClient({
      defaultOptions: { queries: { retry: false } },
    });
    return render(
      <QueryClientProvider client={queryClient}>
        <UserCard userId={1} {...props} />
      </QueryClientProvider>
    );
  };

  it('加载中显示骨架屏', () => {
    vi.spyOn(api, 'fetchUser').mockReturnValue(new Promise(() => {})); // 永不 resolve
    setup();
    expect(screen.getByTestId('skeleton')).toBeInTheDocument();
  });

  it('加载成功后渲染用户名', async () => {
    vi.spyOn(api, 'fetchUser').mockResolvedValue({ id: 1, name: 'Alice', email: 'a@b.com' });
    setup();
    await waitFor(() => expect(screen.getByText('Alice')).toBeInTheDocument());
  });

  it('点击编辑按钮触发回调', async () => {
    const onEdit = vi.fn();
    vi.spyOn(api, 'fetchUser').mockResolvedValue({ id: 1, name: 'Alice', email: 'a@b.com' });
    setup({ onEdit });
    
    await waitFor(() => screen.getByText('Alice'));
    await userEvent.click(screen.getByRole('button', { name: '编辑' }));
    expect(onEdit).toHaveBeenCalledWith(1);
  });
});
```

### E2E 测试（Playwright）

```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('登录流程', () => {
  test('正常登录跳转到首页', async ({ page }) => {
    await page.goto('/login');
    
    await page.getByLabel('邮箱').fill('admin@example.com');
    await page.getByLabel('密码').fill('password123');
    await page.getByRole('button', { name: '登录' }).click();
    
    // 等待跳转完成
    await page.waitForURL('/dashboard');
    await expect(page.getByText('欢迎回来')).toBeVisible();
  });
  
  test('密码错误显示提示', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('邮箱').fill('admin@example.com');
    await page.getByLabel('密码').fill('wrong-password');
    await page.getByRole('button', { name: '登录' }).click();
    
    await expect(page.getByRole('alert')).toContainText('用户名或密码错误');
    await expect(page).toHaveURL('/login'); // 没有跳转
  });
  
  test('视觉快照（防止 UI 回归）', async ({ page }) => {
    await page.goto('/login');
    await expect(page).toHaveScreenshot('login-page.png', { threshold: 0.1 });
  });
});

// playwright.config.ts
export default {
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry', // 失败时记录操作轨迹
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'Mobile Safari', use: { ...devices['iPhone 13'] } },
  ],
};
```

### 测试覆盖率配置

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'], // lcov 供 CI 上传到 Codecov
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 70,
        statements: 80,
      },
      exclude: ['**/*.stories.*', '**/index.ts', 'src/test/**'],
    },
  },
});
```

---

## 二、代码规范工具链

### ESLint + Prettier 配置

```javascript
// eslint.config.mjs（ESLint 9 flat config）
import js from '@eslint/js';
import ts from 'typescript-eslint';
import react from 'eslint-plugin-react';
import reactHooks from 'eslint-plugin-react-hooks';
import importPlugin from 'eslint-plugin-import';

export default ts.config(
  js.configs.recommended,
  ...ts.configs.recommendedTypeChecked,
  {
    plugins: { react, 'react-hooks': reactHooks, import: importPlugin },
    languageOptions: {
      parserOptions: { project: './tsconfig.json' },
    },
    rules: {
      'react-hooks/rules-of-hooks': 'error',
      'react-hooks/exhaustive-deps': 'warn',
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/no-floating-promises': 'error', // 必须处理 Promise
      'import/order': ['error', {
        groups: ['builtin', 'external', 'internal', 'parent', 'sibling'],
        'newlines-between': 'always',
        alphabetize: { order: 'asc' },
      }],
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },
  { ignores: ['dist/', 'coverage/', '*.config.*'] }
);
```

### Git Hooks（husky + lint-staged + commitlint）

```bash
# 安装
pnpm add -D husky lint-staged @commitlint/cli @commitlint/config-conventional
npx husky init
```

```bash
# .husky/pre-commit
npx lint-staged
```

```bash
# .husky/commit-msg
npx --no -- commitlint --edit $1
```

```javascript
// lint-staged.config.mjs
export default {
  '*.{ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{js,mjs,cjs}': ['prettier --write'],
  '*.{css,scss,less}': ['prettier --write'],
  '*.{json,md,yml,yaml}': ['prettier --write'],
};

// commitlint.config.cjs
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'feat',    // 新功能
      'fix',     // bug 修复
      'perf',    // 性能优化
      'refactor',// 重构
      'docs',    // 文档
      'test',    // 测试
      'ci',      // CI 配置
      'chore',   // 其他维护
      'revert',  // 回滚
    ]],
    'subject-max-length': [2, 'always', 100],
  },
};
```

---

## 三、CI/CD 流水线（GitHub Actions）

### 完整 PR 检查流水线

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  # ===== 代码质量检查 =====
  lint:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm tsc --noEmit

  # ===== 单元测试 + 覆盖率 =====
  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test:coverage
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with: { files: ./coverage/lcov.info }

  # ===== E2E 测试 =====
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: npx playwright install --with-deps chromium
      - run: pnpm build && pnpm e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7

  # ===== 构建产物 =====
  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [lint, test] # lint 和 test 通过后才构建
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
          retention-days: 1
```

### 生产部署流水线

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    environment: production # 需要手动审批（GitHub Environment 保护规则）
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          VITE_API_URL: ${{ secrets.PROD_API_URL }}
      
      # 上传到 OSS / S3
      - name: Upload to OSS
        uses: yizhoumo/setup-ossutil@v2
        with:
          endpoint: ${{ secrets.OSS_ENDPOINT }}
          access-key-id: ${{ secrets.OSS_ACCESS_KEY }}
          access-key-secret: ${{ secrets.OSS_SECRET_KEY }}
      - run: |
          # JS/CSS 先上传（长缓存）
          ossutil cp -r dist/ oss://my-bucket/ --include "*.js" --include "*.css" \
            --meta "Cache-Control:public,max-age=31536000,immutable"
          # HTML 最后上传（不缓存）
          ossutil cp dist/index.html oss://my-bucket/ \
            --meta "Cache-Control:no-cache"
      
      # 刷新 CDN 缓存（仅 HTML）
      - name: Purge CDN
        run: curl -X POST "${{ secrets.CDN_PURGE_URL }}" -d '{"urls":["https://cdn.example.com/"]}'
      
      # 部署成功通知
      - name: Notify
        if: success()
        uses: slackapi/slack-github-action@v1
        with:
          payload: '{"text":"✅ 生产部署成功：${{ github.sha }}"}'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## 四、前端监控告警

### Sentry 集成

```typescript
// main.tsx
import * as Sentry from '@sentry/react';
import { BrowserTracing } from '@sentry/tracing';

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  environment: import.meta.env.MODE,
  release: import.meta.env.VITE_APP_VERSION, // 对应 source map
  integrations: [
    new BrowserTracing({
      routingInstrumentation: Sentry.reactRouterV6Instrumentation(
        React.useEffect, useLocation, useNavigationType, createRoutesFromChildren, matchRoutes
      ),
    }),
    new Sentry.Replay({ maskAllText: true, blockAllMedia: false }), // 会话回放
  ],
  tracesSampleRate: 0.1,  // 10% 性能追踪
  replaysOnErrorSampleRate: 1.0, // 出错时 100% 会话回放
  
  beforeSend(event) {
    // 过滤无用错误
    if (event.exception?.values?.[0]?.type === 'ChunkLoadError') return null;
    return event;
  },
});

// Source Map 上传（构建时）
// vite.config.ts
import { sentryVitePlugin } from '@sentry/vite-plugin';
export default defineConfig({
  plugins: [
    sentryVitePlugin({
      org: 'my-org',
      project: 'frontend',
      authToken: process.env.SENTRY_AUTH_TOKEN,
    }),
  ],
  build: { sourcemap: true }, // 生成 source map（只上传到 Sentry，不部署到 CDN）
});
```

### 告警规则设计

```typescript
// 自研监控告警规则（发送到 DingTalk / 企业微信）
interface AlertRule {
  name: string;
  condition: (metrics: Metrics) => boolean;
  message: (metrics: Metrics) => string;
  cooldown: number; // 告警间隔（ms），防止轰炸
}

const alertRules: AlertRule[] = [
  {
    name: 'JS错误率飙升',
    condition: ({ errorRate }) => errorRate > 0.05, // 错误率 > 5%
    message: ({ errorRate }) => `⚠️ JS 错误率 ${(errorRate * 100).toFixed(1)}%，超过阈值 5%`,
    cooldown: 5 * 60 * 1000, // 5 分钟内不重复告警
  },
  {
    name: '接口超时率',
    condition: ({ apiTimeoutRate }) => apiTimeoutRate > 0.1,
    message: ({ apiTimeoutRate }) => `⚠️ 接口超时率 ${(apiTimeoutRate * 100).toFixed(1)}%`,
    cooldown: 10 * 60 * 1000,
  },
  {
    name: 'LCP 恶化',
    condition: ({ p75Lcp }) => p75Lcp > 4000,
    message: ({ p75Lcp }) => `⚠️ P75 LCP ${p75Lcp}ms，超过 4s 阈值`,
    cooldown: 30 * 60 * 1000,
  },
];
```

---

## 五、面试高频题

**Q：单元测试和集成测试的边界是什么？**
> 单元测试：测试一个函数/hook/组件在**完全隔离**（mock 所有外部依赖）情况下的行为。集成测试：测试**多个单元协作**的结果，通常 mock 网络请求但不 mock 子组件。E2E：完全真实的浏览器环境，不 mock 任何东西。黄金原则：测试的是行为（用户看到什么），而不是实现（代码怎么写的）。

**Q：如何测试一个自定义 Hook？**
```typescript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

it('increment 增加计数', () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => { result.current.increment(); });
  expect(result.current.count).toBe(1);
});
```

**Q：CI 流水线的最佳实践？**
> 1. 快速反馈：lint 和 type check 放最前面（最快，1-2 分钟就能知道）
> 2. 并行执行：lint/test/build 尽量并行
> 3. 缓存依赖：`actions/cache` 缓存 node_modules（从 5min 降到 1min）
> 4. 保护主分支：main 分支必须通过所有检查才能合并
> 5. 分环境部署：develop → 测试环境（自动），main → 生产（需审批）

**Q：前端监控的 source map 如何安全使用？**
> source map 包含源码，不能部署到 CDN。正确做法：构建时生成 source map，通过 CI 上传到 Sentry（或内网服务器），同时从 dist 中**删除** .map 文件再部署。Sentry 在后端用 source map 解析堆栈，展示给开发者，用户无法访问源码。
