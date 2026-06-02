# 24 - 前端系统设计

> 大厂 P6+ 必考：如何设计一个复杂前端系统。考察架构思维、技术选型能力、trade-off 意识。

---

## 一、答题框架（万能模板）

```
1. 需求澄清（2分钟）
   - 用户规模？（DAU 10万 vs 10亿，技术选型完全不同）
   - 核心功能 vs 扩展功能？
   - 性能要求？（实时 / 准实时 / 离线可用）
   - 平台？（PC / Mobile / 小程序）

2. 规模估算
   - 并发用户数
   - 消息/请求量级
   - 数据量（存储在前端的状态规模）

3. 整体架构
   - 渲染模式（CSR / SSR / SSG）
   - 状态管理方案
   - 通信协议（HTTP / WebSocket / SSE）

4. 核心模块逐一设计
   - 数据流图
   - 关键数据结构
   - 核心算法

5. 关键难点 & 优化
   - 性能瓶颈
   - 异常处理
   - 可扩展性

6. 总结 trade-off
```

---

## 二、设计：实时 IM 聊天系统

### 需求澄清

```
- 支持单聊 + 群聊（群最多 500 人）
- 消息类型：文字、图片、文件、语音
- 消息状态：已发送、已送达、已读
- 离线消息补偿（重新上线后收到离线期间的消息）
- DAU：100 万
```

### 整体架构

```
前端（React + TypeScript）
│
├─ WebSocket 层（长连接，实时消息）
│   ├─ 消息发送 / 接收
│   ├─ 心跳保活（30s ping/pong）
│   └─ 断线自动重连（指数退避）
│
├─ HTTP API 层（历史消息、用户信息等）
│
└─ 本地存储层（IndexedDB）
    ├─ 消息缓存（离线可读历史）
    └─ 会话列表缓存
```

### 核心数据结构

```typescript
// 消息数据结构（设计要点：状态机管理）
interface Message {
  id: string;           // 客户端生成的临时 ID
  serverId?: string;    // 服务端确认后的 ID
  conversationId: string;
  senderId: string;
  type: 'text' | 'image' | 'file' | 'voice';
  content: string;
  // 关键：消息状态机
  status: 'sending' | 'sent' | 'delivered' | 'read' | 'failed';
  createdAt: number;    // 客户端时间戳（用于乐观更新排序）
  serverAt?: number;    // 服务端时间戳（权威排序）
}

// 会话数据结构
interface Conversation {
  id: string;
  type: 'single' | 'group';
  participants: string[];
  lastMessage?: Message;
  unreadCount: number;
  // 分页游标（消息历史分页加载）
  oldestLoadedMsgId?: string;
  hasMore: boolean;
}
```

### WebSocket 管理层

```typescript
class IMWebSocket {
  private ws: WebSocket | null = null;
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;
  private heartbeatTimer: ReturnType<typeof setInterval> | null = null;
  private reconnectAttempts = 0;
  private messageQueue: any[] = []; // 断线期间的待发消息
  private readonly MAX_RECONNECT = 10;

  connect(token: string) {
    this.ws = new WebSocket(`wss://im.example.com/ws?token=${token}`);
    
    this.ws.onopen = () => {
      this.reconnectAttempts = 0;
      this.startHeartbeat();
      this.flushQueue(); // 发送断线期间积压的消息
      eventBus.emit('im:connected', undefined);
    };
    
    this.ws.onmessage = ({ data }) => {
      const packet = JSON.parse(data);
      this.handlePacket(packet);
    };
    
    this.ws.onclose = (e) => {
      this.stopHeartbeat();
      if (!e.wasClean) this.scheduleReconnect(); // 非主动关闭才重连
    };
  }
  
  private handlePacket(packet: WSPacket) {
    switch (packet.type) {
      case 'message':         // 新消息
        messageStore.receive(packet.data);
        this.sendAck(packet.data.id); // 回复已送达 ACK
        break;
      case 'ack':             // 消息送达确认
        messageStore.updateStatus(packet.msgId, 'delivered');
        break;
      case 'read_receipt':    // 对方已读
        messageStore.updateStatus(packet.msgId, 'read');
        break;
      case 'pong':
        break;                // 心跳回复
    }
  }
  
  send(data: any): boolean {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(data));
      return true;
    }
    this.messageQueue.push(data); // 离线时入队
    return false;
  }
  
  private startHeartbeat() {
    this.heartbeatTimer = setInterval(() => {
      this.send({ type: 'ping', ts: Date.now() });
    }, 30_000);
  }
  
  private scheduleReconnect() {
    if (this.reconnectAttempts >= this.MAX_RECONNECT) return;
    // 指数退避：1s, 2s, 4s, 8s... 最大 30s
    const delay = Math.min(1000 * 2 ** this.reconnectAttempts, 30_000);
    this.reconnectTimer = setTimeout(() => {
      this.reconnectAttempts++;
      this.connect(getToken());
    }, delay);
  }
  
  private flushQueue() {
    while (this.messageQueue.length) {
      this.send(this.messageQueue.shift());
    }
  }
}
```

### 消息发送（乐观更新）

```typescript
async function sendMessage(conversationId: string, content: string) {
  const tempId = `temp_${Date.now()}_${Math.random()}`;
  
  // 1. 乐观更新：立即显示"发送中"
  const optimisticMsg: Message = {
    id: tempId,
    conversationId,
    senderId: currentUser.id,
    type: 'text',
    content,
    status: 'sending',
    createdAt: Date.now(),
  };
  messageStore.add(optimisticMsg);
  
  // 2. 通过 WebSocket 发送
  const sent = imWS.send({
    type: 'message',
    tempId,
    conversationId,
    content,
    msgType: 'text',
  });
  
  if (!sent) {
    // 离线时标记失败（已入队，重连后补发）
    messageStore.updateStatus(tempId, 'failed');
    return;
  }
  
  // 3. 等待服务端 ACK（超时处理）
  try {
    const { serverId } = await waitForAck(tempId, 5000); // 5s 超时
    messageStore.confirmSent(tempId, serverId); // 替换临时 ID，更新状态
  } catch {
    messageStore.updateStatus(tempId, 'failed');
  }
}
```

### 消息列表渲染（虚拟滚动 + 分页加载）

```typescript
function MessageList({ conversationId }) {
  const messages = useMessages(conversationId);
  const { loadMore, hasMore, loading } = useMessageHistory(conversationId);
  const bottomRef = useRef<HTMLDivElement>(null);
  
  // 新消息自动滚动到底部
  useEffect(() => {
    const lastMsg = messages[messages.length - 1];
    if (lastMsg?.senderId === currentUser.id || isNearBottom()) {
      bottomRef.current?.scrollIntoView({ behavior: 'smooth' });
    }
  }, [messages.length]);
  
  // 滚动到顶部时加载更多历史消息
  const handleScroll = useThrottledCallback(async (e: React.UIEvent) => {
    if (e.currentTarget.scrollTop < 50 && hasMore && !loading) {
      const prevHeight = e.currentTarget.scrollHeight;
      await loadMore();
      // 保持滚动位置（加载历史后不跳动）
      e.currentTarget.scrollTop = e.currentTarget.scrollHeight - prevHeight;
    }
  }, 200);
  
  return (
    <div className="msg-list" onScroll={handleScroll}>
      {loading && <div className="loading-more">加载历史消息...</div>}
      {messages.map(msg => <MessageItem key={msg.id} message={msg} />)}
      <div ref={bottomRef} />
    </div>
  );
}
```

---

## 三、设计：电商抢购秒杀系统（前端侧）

### 核心挑战

```
1. 高并发瞬时流量（10万人同时点击"购买"）
2. 库存展示准确性（防止超卖体验）
3. 防刷/防机器人
4. 等待态 UI 体验
```

### 前端设计

```typescript
// 1. 请求节流 + 重复提交防御
function useSeckill(activityId: string) {
  const [state, setState] = useState<'idle' | 'pending' | 'success' | 'fail'>('idle');
  const submittingRef = useRef(false); // 防重复提交（不用 state，避免 stale closure）
  
  const submit = useCallback(async () => {
    if (submittingRef.current || state !== 'idle') return;
    submittingRef.current = true;
    setState('pending');
    
    try {
      const result = await seckillAPI(activityId);
      setState(result.success ? 'success' : 'fail');
    } catch {
      setState('fail');
    } finally {
      submittingRef.current = false;
    }
  }, [activityId, state]);
  
  return { state, submit };
}

// 2. 倒计时精确控制（防止 setInterval 漂移）
function useCountdown(endTime: number) {
  const [remaining, setRemaining] = useState(endTime - Date.now());
  
  useEffect(() => {
    if (remaining <= 0) return;
    
    const tick = () => {
      const now = Date.now();
      const left = endTime - now;
      setRemaining(Math.max(0, left));
      if (left > 0) {
        // 动态调整 delay 补偿漂移
        const drift = now % 1000;
        timer = setTimeout(tick, 1000 - drift);
      }
    };
    let timer = setTimeout(tick, 1000 - (Date.now() % 1000));
    return () => clearTimeout(timer);
  }, [endTime]);
  
  return {
    hours: Math.floor(remaining / 3_600_000),
    minutes: Math.floor((remaining % 3_600_000) / 60_000),
    seconds: Math.floor((remaining % 60_000) / 1000),
    isOver: remaining <= 0,
  };
}

// 3. 库存轮询（活动开始后实时更新，结束后停止）
function useInventory(activityId: string, active: boolean) {
  const [inventory, setInventory] = useState<number | null>(null);
  
  useEffect(() => {
    if (!active) return;
    let running = true;
    
    const poll = async () => {
      while (running) {
        const { count } = await fetchInventory(activityId);
        setInventory(count);
        if (count <= 0) break; // 售罄停止轮询
        await sleep(2000); // 每 2s 查一次
      }
    };
    
    poll();
    return () => { running = false; };
  }, [activityId, active]);
  
  return inventory;
}
```

---

## 四、设计：前端权限系统

```typescript
// 权限模型：RBAC（基于角色的权限控制）
interface Permission {
  resource: string;   // 'user' | 'order' | 'report'
  action: string;     // 'read' | 'write' | 'delete'
}

interface Role {
  id: string;
  permissions: Permission[];
}

// 权限 Hook
function usePermission() {
  const user = useAppStore(s => s.user);
  
  const can = useCallback((resource: string, action: string): boolean => {
    if (!user) return false;
    // 超级管理员直通
    if (user.roles.includes('super_admin')) return true;
    // 检查角色权限
    return user.permissions.some(p => p.resource === resource && p.action === action);
  }, [user]);
  
  return { can };
}

// 权限组件（声明式权限控制）
function Guard({ resource, action, children, fallback = null }: {
  resource: string;
  action: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const { can } = usePermission();
  return can(resource, action) ? <>{children}</> : <>{fallback}</>;
}

// 路由级权限（React Router）
function ProtectedRoute({ resource, action, ...props }) {
  const { can } = usePermission();
  if (!can(resource, action)) return <Navigate to="/403" replace />;
  return <Route {...props} />;
}

// 使用
<Guard resource="user" action="delete">
  <DeleteButton /> {/* 无权限时什么都不显示 */}
</Guard>

<Guard resource="report" action="write" fallback={<ViewOnlyBadge />}>
  <EditButton />
</Guard>
```

---

## 五、设计：Feed 流（无限滚动）

```typescript
// 核心设计：游标分页 + 虚拟滚动 + 预取
interface FeedState {
  items: FeedItem[];
  cursor: string | null;  // 游标分页（比 offset 更稳定）
  hasMore: boolean;
  loading: boolean;
  loadingMore: boolean;
}

function useFeed() {
  const [state, dispatch] = useReducer(feedReducer, initialState);
  
  // 初始加载
  useEffect(() => {
    dispatch({ type: 'FETCH_START' });
    fetchFeed({ cursor: null, limit: 20 }).then(({ items, nextCursor }) => {
      dispatch({ type: 'FETCH_SUCCESS', items, cursor: nextCursor });
    });
  }, []);
  
  // 加载更多（IntersectionObserver 触发）
  const loadMore = useCallback(async () => {
    if (!state.hasMore || state.loadingMore) return;
    dispatch({ type: 'LOAD_MORE_START' });
    const { items, nextCursor } = await fetchFeed({ cursor: state.cursor, limit: 20 });
    dispatch({ type: 'LOAD_MORE_SUCCESS', items, cursor: nextCursor });
  }, [state.hasMore, state.loadingMore, state.cursor]);
  
  return { ...state, loadMore };
}

// 底部哨兵：触发加载更多
function FeedSentinel({ onVisible }: { onVisible: () => void }) {
  const ref = useRef<HTMLDivElement>(null);
  
  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { if (entry.isIntersecting) onVisible(); },
      { rootMargin: '200px' } // 提前 200px 触发（预加载）
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, [onVisible]);
  
  return <div ref={ref} />;
}
```

---

## 六、面试高频题

**Q：设计 IM 系统时，为什么用 WebSocket 而不是轮询？**
> 轮询每次建立 HTTP 连接，有大量无效请求（多数情况下没有新消息），服务端压力大，延迟高（最差等一个轮询周期）。WebSocket 建立一次连接后双向实时通信，消息延迟可达 < 100ms，且只在有消息时才传输数据，服务端连接数可用 epoll 高效管理。

**Q：消息顺序如何保证？**
> 客户端用客户端时间戳乐观排序，服务端确认后用服务端时间戳修正。对于群消息，服务端用递增序列号（sequence number）保证全序；客户端收到消息时比较 seqId，如果发现跳号（如收到 101 但没有 100），主动拉取缺失消息（Gap Detection）。

**Q：如何设计一个可扩展的权限系统？**
> 核心是 RBAC（用户-角色-权限三层）。前端不做权限判断（只做 UI 隐藏），真正的权限校验在后端。前端的权限 UI 是用户体验问题，不是安全问题。权限数据在登录时随 token 一起下发，存在内存中（不用 localStorage，防 XSS 读取）。
