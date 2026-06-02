# 前端工程师知识体系整理

> 面向 8 年+ 前端工程师，系统梳理必备知识模块、知识点与面试题答案话术。

## 目录结构

| 模块 | 说明 |
|------|------|
| [01-HTML-CSS](./01-HTML-CSS/README.md) | 盒模型、布局、BFC、CSS3、动画、响应式 |
| [02-JavaScript核心](./02-JavaScript核心/README.md) | 原型链、作用域、闭包、异步、事件循环 |
| [03-ES6+新特性](./03-ES6+新特性/README.md) | 解构、Promise、async/await、Proxy、模块化 |
| [04-TypeScript](./04-TypeScript/README.md) | 类型系统、泛型、工具类型、装饰器 |
| [05-浏览器原理与性能优化](./05-浏览器原理与性能优化/README.md) | 渲染流程、重排重绘、缓存、性能指标、优化手段 |
| [06-网络协议HTTP](./06-网络协议HTTP/README.md) | HTTP1/2/3、HTTPS、TCP、跨域、缓存策略 |
| [07-React](./07-React/README.md) | Hooks、Fiber、Diff算法、状态管理、服务端渲染 |
| [08-Vue](./08-Vue/README.md) | 响应式原理、虚拟DOM、组合式API、Pinia |
| [09-工程化](./09-工程化/README.md) | Webpack、Vite、Babel、CI/CD、Monorepo |
| [10-Node.js](./10-Node.js/README.md) | 事件循环、Stream、Buffer、Express/Koa、BFF |
| [11-数据结构与算法](./11-数据结构与算法/README.md) | 常用数据结构、排序、查找、动态规划、高频LeetCode |
| [12-设计模式](./12-设计模式/README.md) | 23种设计模式在前端中的应用 |
| [13-前端安全](./13-前端安全/README.md) | XSS、CSRF、CSP、HTTPS、权限设计 |
| [14-微前端](./14-微前端/README.md) | qiankun、Module Federation、沙箱隔离 |
| [15-面试亮点难点](./15-面试亮点难点/README.md) | 6个完整项目亮点：虚拟滚动、性能优化、低代码、监控SDK、微前端落地、请求调度 |
| [16-简历与自我介绍](./16-简历与自我介绍/resume-guide.md) | 简历写作指南、完整Demo、自我介绍话术 |
| [17-性能优化专项](./17-性能优化专项/README.md) | 渲染性能、加载性能、运行时优化、内存泄漏排查、Web Vitals监控 |
| [18-TypeScript高级类型](./18-TypeScript高级类型/README.md) | infer、条件类型、类型体操、工具类型手写、tsconfig最佳实践 |
| [19-跨端跨平台](./19-跨端跨平台/README.md) | Electron（IPC/安全）、微信小程序、React Native、Flutter基础 |
| [20-前端架构设计模式](./20-前端架构设计模式/README.md) | 状态管理选型、React Query、Zustand、微前端决策、发布订阅/策略/职责链/代理模式 |
| [21-CICD与自动化工程](./21-CICD与自动化工程/README.md) | 测试金字塔（Vitest/RTL/Playwright）、ESLint/husky规范、GitHub Actions流水线 |
| [22-Web前沿技术](./22-Web前沿技术/README.md) | WebAssembly（Rust→Wasm）、Web Components（Shadow DOM/Lit）、PWA（Service Worker缓存策略）|
| [23-SSR服务端渲染](./23-SSR服务端渲染/README.md) | CSR/SSR/SSG/ISR/PPR对比、Hydration原理、Next.js App Router、Nuxt 3、SEO优化 |
| [24-前端系统设计](./24-前端系统设计/README.md) | 答题框架、IM聊天系统、秒杀抢购、权限RBAC、Feed流无限滚动 |
| [25-Canvas与数据可视化](./25-Canvas与数据可视化/README.md) | Canvas 2D渲染、WebGL基础、Three.js、ECharts大数据优化 |
| [26-编译原理与AST](./26-编译原理与AST/README.md) | 词法/语法分析、手写迷你编译器、Babel插件开发、webpack Loader开发 |
| [27-GraphQL](./27-GraphQL/README.md) | Schema设计、Apollo Client缓存、DataLoader（N+1）、Subscription、BFF架构 |
| [28-前端监控体系](./28-前端监控体系/README.md) | JS/Promise/资源错误捕获、白屏检测、性能采集、用户行为埋点、SDK设计、Sentry接入 |
| [29-行为面试与软技能](./29-行为面试与软技能/README.md) | STAR法则、6大场景完整话术（冲突/带人/技术决策/事故处理）、反问问题、自我介绍 |
| [30-Serverless与Edge](./30-Serverless与Edge/README.md) | Next.js API Routes、Edge Runtime限制、Cloudflare Workers + Durable Objects、冷启动优化 |
| [31-WebRTC实时通信](./31-WebRTC实时通信/README.md) | 信令服务器、ICE/STUN/TURN、SDP交换、1对1视频通话完整Demo、DataChannel文件传输 |
| [32-技术方案设计与评审](./32-技术方案设计与评审/README.md) | 方案文档模板、决策矩阵、6步答题框架、通知系统设计实战、评审Checklist |
| [33-国际化i18n](./33-国际化i18n/README.md) | react-i18next配置、ICU消息格式、Intl日期/数字/货币、RTL布局、语言包按需加载 |
| [34-AI辅助开发](./34-AI辅助开发/README.md) | Copilot使用技巧、提示词工程模板、AI代码审查、研发工作流提效、人机协作边界 |

## 使用建议

1. 每个模块均包含 `README.md`（知识梳理）和 `interview-qa.md`（面试题）
2. 代码示例均可直接运行
3. 建议从薄弱模块开始，结合项目经验复习
4. 面试话术可直接背诵，但需结合自身项目案例加工
