# 19 - 跨端与跨平台技术

> 覆盖 Electron 桌面应用、微信小程序、React Native / Flutter 基础知识及面试要点。

---

## 一、Electron（桌面应用）

### 架构概览

```
Electron
├─ Main Process（主进程）：Node.js 环境
│   ├─ 管理应用生命周期（app 模块）
│   ├─ 创建和管理 BrowserWindow（浏览器窗口）
│   ├─ 调用原生 API（文件系统、系统托盘、菜单等）
│   └─ 与 Renderer 通过 IPC 通信
│
└─ Renderer Process（渲染进程）：Chromium + Node.js
    ├─ 运行前端代码（React/Vue 等）
    ├─ 不可直接访问 Node.js API（contextIsolation: true）
    └─ 通过 contextBridge 暴露受控 API
```

### 核心实现

```typescript
// main.ts（主进程）
import { app, BrowserWindow, ipcMain, shell } from 'electron';
import path from 'path';

let mainWindow: BrowserWindow | null = null;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,   // ✅ 必须开启（安全隔离）
      nodeIntegration: false,   // ✅ 必须关闭（防 RCE 攻击）
      sandbox: true,            // ✅ 沙箱模式（Electron 20+ 默认开启）
    },
  });

  // 开发：加载 Vite dev server；生产：加载 build 产物
  if (process.env.NODE_ENV === 'development') {
    mainWindow.loadURL('http://localhost:5173');
    mainWindow.webContents.openDevTools();
  } else {
    mainWindow.loadFile(path.join(__dirname, '../dist/index.html'));
  }
}

// IPC 处理（主进程处理渲染进程的请求）
ipcMain.handle('fs:readFile', async (_, filePath: string) => {
  const { readFile } = await import('fs/promises');
  return readFile(filePath, 'utf-8');
});

ipcMain.handle('shell:openExternal', (_, url: string) => {
  // 安全校验：只允许 https 链接
  if (url.startsWith('https://')) shell.openExternal(url);
});

app.whenReady().then(createWindow);
app.on('window-all-closed', () => process.platform !== 'darwin' && app.quit());
```

```typescript
// preload.ts（预加载脚本：连接主/渲染进程的桥梁）
import { contextBridge, ipcRenderer } from 'electron';

// 只暴露明确需要的 API（最小权限原则）
contextBridge.exposeInMainWorld('electronAPI', {
  readFile: (path: string) => ipcRenderer.invoke('fs:readFile', path),
  openExternal: (url: string) => ipcRenderer.invoke('shell:openExternal', url),
  onMenuAction: (callback: (action: string) => void) => {
    ipcRenderer.on('menu:action', (_, action) => callback(action));
    return () => ipcRenderer.removeAllListeners('menu:action'); // 返回清理函数
  },
});
```

```typescript
// renderer/App.tsx（渲染进程，TypeScript 类型声明）
declare global {
  interface Window {
    electronAPI: {
      readFile: (path: string) => Promise<string>;
      openExternal: (url: string) => Promise<void>;
      onMenuAction: (cb: (action: string) => void) => () => void;
    };
  }
}

function App() {
  const handleOpenFile = async () => {
    const content = await window.electronAPI.readFile('/etc/hosts');
    console.log(content);
  };
  return <button onClick={handleOpenFile}>读取文件</button>;
}
```

### 打包与自动更新

```javascript
// electron-builder.config.js
module.exports = {
  appId: 'com.company.myapp',
  productName: 'MyApp',
  directories: { output: 'release' },
  mac: { category: 'public.app-category.productivity', target: 'dmg' },
  win: { target: ['nsis', 'portable'] },
  linux: { target: 'AppImage' },
  publish: {
    provider: 'github',
    owner: 'my-org',
    repo: 'my-app',
  },
};

// 自动更新（electron-updater）
import { autoUpdater } from 'electron-updater';
autoUpdater.checkForUpdatesAndNotify();
autoUpdater.on('update-downloaded', () => {
  dialog.showMessageBox({ message: '发现新版本，重启后生效' })
    .then(() => autoUpdater.quitAndInstall());
});
```

---

## 二、微信小程序

### 核心概念

```
小程序运行环境
├─ 逻辑层（JS/TS）：运行在独立 JS 引擎（不是浏览器，无 DOM/BOM）
└─ 渲染层（WXML + WXSS）：类 WebView，但使用小程序专有标签

通信：两层通过 JSBridge 异步通信，这是性能瓶颈所在。
```

```typescript
// pages/home/home.ts（页面逻辑）
Page({
  data: {
    list: [] as Array<{ id: number; title: string }>,
    loading: false,
  },
  
  onLoad(options) {
    this.fetchList();
  },
  
  async fetchList() {
    this.setData({ loading: true });
    const res = await wx.request<{ list: any[] }>({
      url: 'https://api.example.com/list',
      method: 'GET',
    });
    // setData 是异步的，频繁调用会影响渲染性能
    // 批量 setData，而不是多次小 setData
    this.setData({ list: res.data.list, loading: false });
  },
  
  // 防止 setData 数据过大（只传 diff）
  updateItem(index: number, newTitle: string) {
    this.setData({ [`list[${index}].title`]: newTitle }); // ✅ 精确路径
  },
});
```

```xml
<!-- pages/home/home.wxml -->
<view class="container">
  <block wx:if="{{loading}}">
    <view class="skeleton" />
  </block>
  <block wx:else>
    <!-- key 必须是字符串 -->
    <view wx:for="{{list}}" wx:key="id" wx:for-item="item">
      <text>{{item.title}}</text>
    </view>
  </block>
</view>
```

### 性能优化要点

```typescript
// 1. 避免频繁 setData（合并批量更新）
// ❌ 多次 setData
this.setData({ 'a': 1 });
this.setData({ 'b': 2 });
// ✅ 一次 setData
this.setData({ a: 1, b: 2 });

// 2. 图片懒加载（小程序原生支持）
// <image lazy-load src="..." />

// 3. 分包加载（减少主包大小，主包上限 2MB）
// app.json
{
  "subPackages": [
    { "root": "packageA", "pages": ["pages/detail/detail"] },
    { "root": "packageB", "pages": ["pages/settings/settings"] }
  ],
  "preloadRule": {
    "pages/index/index": { "network": "wifi", "packages": ["packageA"] }
  }
}

// 4. 自定义组件（复用 + 局部更新）
// 使用 Component 构造器代替 Page，粒度更细，setData 只更新组件内部

// 5. 长列表：使用官方 recycle-view 组件（虚拟列表）
```

### Taro / uni-app 跨端框架

```typescript
// Taro 3.x：React 语法开发，编译到多端
import { View, Text, Button } from '@tarojs/components';
import Taro from '@tarojs/taro';
import { useState } from 'react';

export default function Home() {
  const [count, setCount] = useState(0);
  
  const handleTap = () => {
    // Taro API 自动适配各端
    Taro.showToast({ title: `Count: ${count + 1}` });
    setCount(c => c + 1);
  };
  
  return (
    <View className="home">
      <Text>{count}</Text>
      <Button onClick={handleTap}>点击</Button>
    </View>
  );
}
```

---

## 三、React Native 基础

### 架构（Old vs New）

```
Old Architecture（JSBridge）：
JS Thread ──(JSON序列化)──► Bridge ──(异步)──► Native Thread

New Architecture（JSI，React Native 0.71+）：
JS Engine (Hermes) ──(直接调用 C++ 函数)──► Native Modules
                                          ──► Fabric (新渲染器)
优势：同步调用、无序列化开销、内存共享
```

### 核心组件与样式

```typescript
import React, { useState } from 'react';
import {
  View, Text, TextInput, FlatList, TouchableOpacity,
  StyleSheet, Platform, Dimensions,
} from 'react-native';

const { width: SCREEN_WIDTH } = Dimensions.get('window');

// RN 没有 CSS，使用 JS 对象定义样式（类似 CSS 的子集）
const styles = StyleSheet.create({
  container: {
    flex: 1,                        // Flexbox（默认 column 方向）
    backgroundColor: '#fff',
    paddingTop: Platform.OS === 'ios' ? 44 : 0, // 平台差异处理
  },
  item: {
    width: SCREEN_WIDTH - 32,
    padding: 16,
    marginHorizontal: 16,
    borderRadius: 8,
    // RN 无 box-shadow，用 shadow 属性（iOS）或 elevation（Android）
    ...Platform.select({
      ios: { shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.1 },
      android: { elevation: 3 },
    }),
  },
});

// FlatList：RN 的虚拟列表（必须用，普通 ScrollView 不做虚拟化）
function ItemList({ data }) {
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => String(item.id)}
      renderItem={({ item }) => (
        <TouchableOpacity style={styles.item} onPress={() => console.log(item)}>
          <Text>{item.title}</Text>
        </TouchableOpacity>
      )}
      initialNumToRender={10}       // 首屏渲染条数
      maxToRenderPerBatch={10}      // 每批次渲染条数
      windowSize={5}                // 保留可视区 5 倍高度的条目
      getItemLayout={(_, index) => ({ length: 80, offset: 80 * index, index })} // 固定高度时加速
    />
  );
}
```

### 导航（React Navigation）

```typescript
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

type RootParamList = {
  Home: undefined;
  Detail: { id: number; title: string };
};

const Stack = createNativeStackNavigator<RootParamList>();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Detail" component={DetailScreen} options={{ title: '详情' }} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

// 页面跳转
function HomeScreen({ navigation }: NativeStackScreenProps<RootParamList, 'Home'>) {
  return (
    <TouchableOpacity onPress={() => navigation.navigate('Detail', { id: 1, title: 'Item' })}>
      <Text>Go to Detail</Text>
    </TouchableOpacity>
  );
}
```

---

## 四、Flutter 基础（Dart）

### 与 RN 的核心区别

| 维度 | React Native | Flutter |
|------|-------------|---------|
| 渲染方式 | 调用原生组件 | Skia/Impeller 自绘（像素级一致）|
| 语言 | JavaScript/TypeScript | Dart |
| 性能 | 良好（JSI 后更好） | 优秀（无 JS 桥接） |
| UI 一致性 | 各端略有差异 | 完全一致 |
| 生态 | React/npm 生态 | pub.dev |
| 学习曲线 | 对前端友好 | 需学 Dart |

```dart
// Flutter Widget 示例（类似 React 函数组件）
import 'package:flutter/material.dart';

class HomePage extends StatefulWidget {
  const HomePage({super.key});
  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Flutter Demo')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: $_count', style: const TextStyle(fontSize: 24)),
            ElevatedButton(
              onPressed: () => setState(() => _count++), // 类似 React setState
              child: const Text('Increment'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## 五、面试高频题

**Q：Electron 的安全注意事项有哪些？**
> 1. `contextIsolation: true`（必须）：隔离预加载脚本和网页上下文
> 2. `nodeIntegration: false`（必须）：防止渲染进程直接使用 Node.js
> 3. 通过 `contextBridge` 暴露最小权限 API
> 4. 加载 URL 前校验（只信任自己的 origin）
> 5. CSP 防 XSS（结合 Electron 应用时尤其重要，XSS + nodeIntegration 可导致 RCE）

**Q：小程序为什么要分层？分层架构有什么缺点？**
> 出于安全考虑（限制 JS 能力）和稳定性（防止 JS 崩溃影响渲染），将逻辑层和渲染层分离。
> 缺点：两层通过 JSBridge 异步通信，频繁的 setData 会有明显性能开销；用户操作响应必须走一次通信，无法完全同步。

**Q：React Native 和 Flutter 如何选型？**
> 若团队 React 背景强、需要快速迭代、已有 RN 生态依赖 → RN；
> 若对 UI 一致性要求极高（各端像素级一致）、性能敏感、新项目 → Flutter；
> 大厂目前两者都有大规模使用，各有生产验证。

**Q：小程序的 setData 为什么不能频繁调用？**
> setData 的数据需要从 JS 逻辑层序列化后通过 JSBridge 传到渲染层，触发 VDOM diff 和重渲染。频繁调用会：1) 序列化开销大；2) 占用 JSBridge 通信队列；3) 重复触发渲染。解决：合并 setData、只传 diff 数据、避免传递大数据。
