# 33 - 国际化（i18n）

> react-i18next、vue-i18n、ICU 消息格式、日期/数字本地化、RTL、按需加载语言包。

---

## 一、核心概念

```
i18n（Internationalization）：让应用支持多语言/地区
l10n（Localization）：将应用适配到特定语言/地区（翻译 + 格式化）

关键挑战：
1. 文本翻译（简单）
2. 复数/性别变化（每种语言规则不同）
3. 日期/时间/数字格式（地区相关）
4. RTL 布局（阿拉伯语、希伯来语）
5. 语言包大小（避免全量加载）
6. 动态插值（"共 {n} 条结果"）
```

---

## 二、React + react-i18next

### 配置

```typescript
// i18n/config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';
import HttpApi from 'i18next-http-backend'; // 按需加载

i18n
  .use(HttpApi)           // 从服务器/CDN 加载语言包
  .use(LanguageDetector)  // 自动检测浏览器语言
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',    // 找不到翻译时回退
    defaultNS: 'common',  // 默认命名空间（按功能模块拆分）
    ns: ['common', 'dashboard', 'settings'],
    
    backend: {
      loadPath: '/locales/{{lng}}/{{ns}}.json',  // 语言包路径
    },
    
    detection: {
      order: ['querystring', 'cookie', 'localStorage', 'navigator'],
      caches: ['localStorage', 'cookie'],
    },
    
    interpolation: {
      escapeValue: false, // React 已经转义，不需要 i18next 再转
    },
  });

export default i18n;
```

### 语言包文件

```json
// public/locales/zh-CN/common.json
{
  "greeting": "你好，{{name}}！",
  "itemCount": "共 {{count}} 件商品",
  "itemCount_one": "共 1 件商品",
  "itemCount_other": "共 {{count}} 件商品",
  "date": {
    "today": "今天",
    "yesterday": "昨天",
    "daysAgo": "{{count}} 天前"
  },
  "nav": {
    "home": "首页",
    "dashboard": "控制台",
    "settings": "设置"
  }
}

// public/locales/en/common.json
{
  "greeting": "Hello, {{name}}!",
  "itemCount_one": "{{count}} item",
  "itemCount_other": "{{count}} items",
  "date": {
    "today": "Today",
    "yesterday": "Yesterday",
    "daysAgo": "{{count}} days ago"
  }
}
```

### 使用

```tsx
// components/ProductList.tsx
import { useTranslation } from 'react-i18next';

function ProductList({ products }: { products: Product[] }) {
  const { t, i18n } = useTranslation('common');

  return (
    <div>
      {/* 基本翻译 */}
      <h1>{t('nav.dashboard')}</h1>

      {/* 插值 */}
      <p>{t('greeting', { name: '张三' })}</p>

      {/* 复数（自动根据 count 选择 _one/_other） */}
      <p>{t('itemCount', { count: products.length })}</p>

      {/* Trans 组件（翻译中含 JSX） */}
      <Trans
        i18nKey="welcomeMessage"
        components={{ bold: <strong />, link: <a href="/help" /> }}
      />
      {/* 对应 JSON: "welcomeMessage": "欢迎！查看 <link>帮助文档</link>" */}

      {/* 切换语言 */}
      <select onChange={(e) => i18n.changeLanguage(e.target.value)} value={i18n.language}>
        <option value="zh-CN">中文</option>
        <option value="en">English</option>
        <option value="ar">العربية</option>
      </select>
    </div>
  );
}

// 高阶组件/Suspense（等待语言包加载）
function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <ProductList products={[]} />
    </Suspense>
  );
}
```

---

## 三、ICU 消息格式（i18next-icu 插件）

```typescript
// ICU 格式处理复杂的复数、性别、选择
import ICU from 'i18next-icu';
i18n.use(ICU);

// 语言包（JSON）
{
  // 复数（英语的 one/other）
  "unreadMessages": "{count, plural, =0 {没有未读消息} one {# 条未读消息} other {# 条未读消息}}",

  // 性别（法语有阴/阳性）
  "invited": "{gender, select, male {他被邀请了} female {她被邀请了} other {ta 被邀请了}}",

  // 嵌套（复数 + 插值）
  "cartSummary": "您的购物车有 {itemCount, plural, one {# 件商品} other {# 件商品}}，总计 {total, number, ::currency/CNY}"
}

// 使用
t('unreadMessages', { count: 5 })      // → "5 条未读消息"
t('invited', { gender: 'female' })     // → "她被邀请了"
t('cartSummary', { itemCount: 3, total: 299 }) // → "...3 件商品，总计 ¥299"
```

---

## 四、日期 / 数字本地化

```typescript
// 使用原生 Intl API（零依赖）

// 日期格式化
const dateFormatter = (locale: string) => new Intl.DateTimeFormat(locale, {
  year: 'numeric', month: 'long', day: 'numeric',
});
dateFormatter('zh-CN').format(new Date()); // → "2026年5月31日"
dateFormatter('en-US').format(new Date()); // → "May 31, 2026"
dateFormatter('ar-SA').format(new Date()); // → "٣١ مايو ٢٠٢٦"

// 相对时间（"3 天前"）
const rtf = new Intl.RelativeTimeFormat('zh-CN', { numeric: 'auto' });
rtf.format(-3, 'day');   // → "3 天前"
rtf.format(1, 'day');    // → "明天"
rtf.format(-1, 'hour');  // → "1 小时前"

// 数字格式化
new Intl.NumberFormat('zh-CN', { style: 'currency', currency: 'CNY' }).format(1234.56);
// → "¥1,234.56"
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(1234.56);
// → "$1,234.56"
new Intl.NumberFormat('de-DE', { style: 'decimal' }).format(1234567.89);
// → "1.234.567,89"（德语用点分千位，逗号分小数）

// 封装成 Hook
function useIntl() {
  const { i18n } = useTranslation();
  const locale = i18n.language;
  
  return {
    formatDate: (date: Date, options?: Intl.DateTimeFormatOptions) =>
      new Intl.DateTimeFormat(locale, options).format(date),
    formatNumber: (num: number, options?: Intl.NumberFormatOptions) =>
      new Intl.NumberFormat(locale, options).format(num),
    formatRelative: (value: number, unit: Intl.RelativeTimeFormatUnit) =>
      new Intl.RelativeTimeFormat(locale, { numeric: 'auto' }).format(value, unit),
  };
}
```

---

## 五、RTL（从右到左布局）

```typescript
// 检测当前语言是否 RTL
const RTL_LANGS = ['ar', 'he', 'fa', 'ur'];
const isRTL = (lang: string) => RTL_LANGS.some(l => lang.startsWith(l));

// 动态设置 HTML dir 属性
function App() {
  const { i18n } = useTranslation();
  
  useEffect(() => {
    const dir = isRTL(i18n.language) ? 'rtl' : 'ltr';
    document.documentElement.dir = dir;
    document.documentElement.lang = i18n.language;
  }, [i18n.language]);
  
  return <Router />;
}
```

```css
/* CSS 逻辑属性（自动适配 LTR/RTL，无需媒体查询）*/

/* 替代 margin-left → margin-inline-start（LTR=左，RTL=右）*/
.nav-item {
  margin-inline-start: 16px;  /* 替代 margin-left */
  padding-inline: 12px 20px;  /* 替代 padding-left/right */
  border-inline-start: 2px solid blue; /* 替代 border-left */
  inset-inline-start: 0;      /* 替代 left: 0 */
}

/* 图标翻转（如箭头在 RTL 下需要水平翻转）*/
[dir="rtl"] .arrow-icon {
  transform: scaleX(-1);
}

/* Tailwind CSS RTL 支持（tailwind-rtl 插件或 rtl: 变体）*/
/* <div className="ml-4 rtl:mr-4 rtl:ml-0"> */
```

---

## 六、按需加载语言包（性能优化）

```typescript
// 方案1：i18next-http-backend（运行时懒加载）
// 已在上方 config.ts 中配置

// 方案2：Vite 动态 import（打包时分割，请求时加载）
const loadMessages = async (locale: string) => {
  const messages = await import(`./locales/${locale}.json`);
  return messages.default;
};

// 方案3：按模块命名空间懒加载
function useLazyNamespace(ns: string) {
  const { i18n } = useTranslation();
  
  useEffect(() => {
    if (!i18n.hasResourceBundle(i18n.language, ns)) {
      i18n.loadNamespaces(ns); // 按需加载
    }
  }, [i18n, ns]);
}

// 在组件中使用
function DashboardPage() {
  useLazyNamespace('dashboard'); // 进入页面时才加载 dashboard 翻译
  const { t } = useTranslation('dashboard');
  return <div>{t('title')}</div>;
}
```

---

## 七、Vue 3 + vue-i18n

```typescript
// i18n/index.ts
import { createI18n } from 'vue-i18n';

const i18n = createI18n({
  legacy: false,      // 使用 Composition API 模式
  locale: 'zh-CN',
  fallbackLocale: 'en',
  messages: {
    'zh-CN': { greeting: '你好，{name}！' },
    en: { greeting: 'Hello, {name}!' },
  },
});

// 在组件中
import { useI18n } from 'vue-i18n';
const { t, locale } = useI18n();
t('greeting', { name: '李四' }); // → "你好，李四！"
locale.value = 'en'; // 切换语言
```

---

## 八、面试高频题

**Q：前端国际化有哪些需要注意的点？**
> 除了基本的文本替换，还需注意：① 复数规则（英语 one/other，波兰语有 4 种，建议用 ICU 格式）；② 日期/数字/货币格式（用 Intl API，不要硬编码格式）；③ RTL 布局（用 CSS 逻辑属性代替 left/right，HTML 设置 `dir` 属性）；④ 语言包按需加载（避免一次性加载所有语言 100KB+）；⑤ 翻译 key 的命名规范（避免过于 UI 具体，如 key="点击这里" 不如 key="login.submit"）。

**Q：RTL 布局怎么做？**
> 优先使用 CSS 逻辑属性（`margin-inline-start`、`padding-inline`、`inset-inline-start`）代替物理属性（`margin-left`、`left`），这样会自动跟随 `dir` 属性翻转。在 `<html dir="rtl">` 下浏览器自动处理大多数布局。需要特殊处理的是图标方向（用 `transform: scaleX(-1)` 翻转）和 Flex/Grid 顺序（通常不需要改动，方向自动跟随）。
