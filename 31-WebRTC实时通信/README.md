# 31 - WebRTC 实时通信

> 信令服务器、ICE/STUN/TURN、SDP 交换、1对1 视频通话完整 Demo、DataChannel。

---

## 一、架构概览

```
                  信令服务器（WebSocket/HTTP）
                 /          \
         用户 A              用户 B
           │                  │
           └──── P2P 媒体流 ───┘
               （音视频/DataChannel）

WebRTC 三层协议：
1. 信令（Signaling）：交换 SDP 和 ICE 候选，服务器中转，WebRTC 不规定协议
2. ICE：找到 A 和 B 之间的最佳网络路径（直连 / NAT穿透 / TURN中转）
3. 媒体传输：SRTP 加密的实时音视频流
```

---

## 二、核心概念

```
SDP（Session Description Protocol）
  ↳ 描述"我能发什么、怎么编码"：编解码器、分辨率、带宽、IP:端口
  ↳ Offer（呼叫方创建）→ Answer（被呼叫方创建）

ICE（Interactive Connectivity Establishment）
  ↳ 候选地址收集优先级：
    1. Host candidate：本机局域网 IP（最优）
    2. Server reflexive（srflx）：通过 STUN 获得的公网 IP
    3. Relay（relay）：通过 TURN 服务器中转（最差，但最可靠）

STUN：告诉你"你的公网 IP 是什么"（免费，轻量）
TURN：在 P2P 无法建立时做流量中转（有成本，最后手段）
```

---

## 三、完整 1对1 视频通话 Demo

### 3.1 信令服务器（Node.js + WebSocket）

```typescript
// server/signaling.ts
import { WebSocketServer, WebSocket } from 'ws';

const wss = new WebSocketServer({ port: 8080 });
const rooms = new Map<string, Set<WebSocket>>();

wss.on('connection', (ws) => {
  let currentRoom: string | null = null;

  ws.on('message', (raw) => {
    const msg = JSON.parse(raw.toString());

    switch (msg.type) {
      case 'join': {
        currentRoom = msg.room;
        if (!rooms.has(msg.room)) rooms.set(msg.room, new Set());
        const room = rooms.get(msg.room)!;
        room.add(ws);
        
        // 告知其他人有新用户加入
        broadcast(room, ws, { type: 'user-joined' });
        
        // 告知自己当前房间人数
        ws.send(JSON.stringify({ type: 'room-info', count: room.size }));
        break;
      }
      
      // 中转 SDP 和 ICE（信令服务器不解析内容，只转发）
      case 'offer':
      case 'answer':
      case 'ice-candidate': {
        if (currentRoom) {
          broadcast(rooms.get(currentRoom)!, ws, msg);
        }
        break;
      }
    }
  });

  ws.on('close', () => {
    if (currentRoom) {
      rooms.get(currentRoom)?.delete(ws);
      broadcast(rooms.get(currentRoom)!, ws, { type: 'user-left' });
    }
  });
});

function broadcast(room: Set<WebSocket>, sender: WebSocket, msg: object) {
  const payload = JSON.stringify(msg);
  room.forEach((ws) => {
    if (ws !== sender && ws.readyState === WebSocket.OPEN) {
      ws.send(payload);
    }
  });
}
```

### 3.2 客户端（TypeScript）

```typescript
// client/webrtc.ts

class VideoCallClient {
  private pc: RTCPeerConnection | null = null;
  private ws: WebSocket;
  private localStream: MediaStream | null = null;

  constructor(
    private signalingUrl: string,
    private onRemoteStream: (stream: MediaStream) => void,
  ) {
    this.ws = new WebSocket(signalingUrl);
    this.ws.onmessage = this.handleSignaling.bind(this);
  }

  // ===== 加入房间 =====
  async joinRoom(roomId: string) {
    // 1. 获取本地媒体
    this.localStream = await navigator.mediaDevices.getUserMedia({
      video: { width: 1280, height: 720, frameRate: 30 },
      audio: { echoCancellation: true, noiseSuppression: true },
    });

    // 2. 发送 join 信令
    this.send({ type: 'join', room: roomId });
    return this.localStream;
  }

  // ===== 创建 PeerConnection =====
  private createPC(): RTCPeerConnection {
    const pc = new RTCPeerConnection({
      iceServers: [
        { urls: 'stun:stun.l.google.com:19302' },              // STUN（免费）
        { urls: 'turn:turn.example.com', username: 'user', credential: 'pass' }, // TURN
      ],
    });

    // 将本地流的每个轨道添加到 PC
    this.localStream?.getTracks().forEach(track => {
      pc.addTrack(track, this.localStream!);
    });

    // 收到远端流
    pc.ontrack = (event) => {
      const [remoteStream] = event.streams;
      this.onRemoteStream(remoteStream);
    };

    // ICE 候选收集完毕后发送（Trickle ICE）
    pc.onicecandidate = (event) => {
      if (event.candidate) {
        this.send({ type: 'ice-candidate', candidate: event.candidate });
      }
    };

    pc.onconnectionstatechange = () => {
      console.log('Connection state:', pc.connectionState);
    };

    return pc;
  }

  // ===== 呼叫（Offer 方）=====
  async call() {
    this.pc = this.createPC();

    // 创建 Offer（包含本地 SDP）
    const offer = await this.pc.createOffer({
      offerToReceiveAudio: true,
      offerToReceiveVideo: true,
    });
    await this.pc.setLocalDescription(offer);

    // 发送 Offer 到信令服务器
    this.send({ type: 'offer', sdp: offer });
  }

  // ===== 处理信令消息 =====
  private async handleSignaling(event: MessageEvent) {
    const msg = JSON.parse(event.data);

    switch (msg.type) {
      case 'user-joined': {
        // 有人加入房间，主动发起呼叫
        await this.call();
        break;
      }

      case 'offer': {
        // 收到 Offer，创建 PC 并回复 Answer
        this.pc = this.createPC();
        await this.pc.setRemoteDescription(new RTCSessionDescription(msg.sdp));
        const answer = await this.pc.createAnswer();
        await this.pc.setLocalDescription(answer);
        this.send({ type: 'answer', sdp: answer });
        break;
      }

      case 'answer': {
        // 收到 Answer，设置远端描述
        await this.pc!.setRemoteDescription(new RTCSessionDescription(msg.sdp));
        break;
      }

      case 'ice-candidate': {
        // 添加远端 ICE 候选
        await this.pc!.addIceCandidate(new RTCIceCandidate(msg.candidate));
        break;
      }

      case 'user-left': {
        this.hangup();
        break;
      }
    }
  }

  // ===== 挂断 =====
  hangup() {
    this.pc?.close();
    this.pc = null;
    this.localStream?.getTracks().forEach(t => t.stop());
  }

  private send(msg: object) {
    this.ws.send(JSON.stringify(msg));
  }
}
```

### 3.3 React 组件集成

```tsx
// components/VideoCall.tsx
import { useEffect, useRef, useState } from 'react';

export function VideoCall({ roomId }: { roomId: string }) {
  const localVideoRef = useRef<HTMLVideoElement>(null);
  const remoteVideoRef = useRef<HTMLVideoElement>(null);
  const clientRef = useRef<VideoCallClient | null>(null);
  const [status, setStatus] = useState<'idle' | 'connecting' | 'connected'>('idle');

  useEffect(() => {
    const client = new VideoCallClient(
      'ws://localhost:8080',
      (remoteStream) => {
        if (remoteVideoRef.current) {
          remoteVideoRef.current.srcObject = remoteStream;
          setStatus('connected');
        }
      }
    );
    clientRef.current = client;

    client.joinRoom(roomId).then((localStream) => {
      if (localVideoRef.current) {
        localVideoRef.current.srcObject = localStream;
        setStatus('connecting');
      }
    });

    return () => client.hangup();
  }, [roomId]);

  return (
    <div className="video-call">
      <video ref={remoteVideoRef} autoPlay playsInline className="remote" />
      <video ref={localVideoRef} autoPlay playsInline muted className="local" />
      <div className="status">{status}</div>
      <button onClick={() => clientRef.current?.hangup()}>挂断</button>
    </div>
  );
}
```

---

## 四、DataChannel（P2P 数据传输）

```typescript
// 适用于：文件传输、实时游戏、协同编辑（绕过服务器，零延迟）

// 发送方
const dataChannel = pc.createDataChannel('file-transfer', {
  ordered: true,          // 保序（类似 TCP）
  // maxRetransmits: 0,   // 或设置不重传（类似 UDP，适合游戏）
});

dataChannel.onopen = () => {
  // 分片发送大文件
  const CHUNK_SIZE = 16384; // 16KB 分片
  
  async function sendFile(file: File) {
    const buffer = await file.arrayBuffer();
    
    // 先发文件元数据
    dataChannel.send(JSON.stringify({ type: 'file-meta', name: file.name, size: file.size }));
    
    // 分片发送
    for (let offset = 0; offset < buffer.byteLength; offset += CHUNK_SIZE) {
      const chunk = buffer.slice(offset, offset + CHUNK_SIZE);
      
      // 流控：缓冲区满时等待
      while (dataChannel.bufferedAmount > dataChannel.bufferedAmountLowThreshold) {
        await new Promise(resolve => { dataChannel.onbufferedamountlow = resolve; });
      }
      
      dataChannel.send(chunk);
    }
    
    dataChannel.send(JSON.stringify({ type: 'file-end' }));
  }
};

// 接收方
pc.ondatachannel = (event) => {
  const channel = event.channel;
  const chunks: ArrayBuffer[] = [];
  let fileMeta: { name: string; size: number } | null = null;
  
  channel.onmessage = (e) => {
    if (typeof e.data === 'string') {
      const msg = JSON.parse(e.data);
      if (msg.type === 'file-meta') fileMeta = msg;
      if (msg.type === 'file-end' && fileMeta) {
        const blob = new Blob(chunks);
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = fileMeta.name;
        a.click();
      }
    } else {
      chunks.push(e.data);
    }
  };
};
```

---

## 五、屏幕共享

```typescript
// 屏幕共享（替换视频轨道）
async function startScreenShare(pc: RTCPeerConnection, localStream: MediaStream) {
  const screenStream = await navigator.mediaDevices.getDisplayMedia({
    video: { frameRate: 15, width: 1920, height: 1080 },
    audio: true, // 系统音频（macOS 需要插件）
  });
  
  const screenTrack = screenStream.getVideoTracks()[0];
  
  // 找到现有的视频 sender，替换轨道（无需重新协商）
  const sender = pc.getSenders().find(s => s.track?.kind === 'video');
  await sender?.replaceTrack(screenTrack);
  
  // 共享结束时自动恢复摄像头
  screenTrack.onended = async () => {
    const cameraTrack = localStream.getVideoTracks()[0];
    await sender?.replaceTrack(cameraTrack);
  };
  
  return screenStream;
}
```

---

## 六、面试高频题

**Q：WebRTC 的连接建立流程？**
> 1. A 调用 `createOffer()` 生成 SDP Offer，`setLocalDescription(offer)` 后通过信令服务器发给 B；2. B 收到后 `setRemoteDescription(offer)`，创建 `createAnswer()`，`setLocalDescription(answer)` 后发回 A；3. 双方同时进行 ICE 候选收集（本地IP → STUN公网IP → TURN中转），通过信令服务器互换；4. 双方用 ICE 候选尝试连接，找到最优路径后建立 P2P 通道。

**Q：STUN 和 TURN 的区别？**
> STUN：帮助客户端发现自己的公网 IP 和端口（NAT 穿透），流量直接 P2P，服务器几乎无负载。TURN：当 P2P 连接无法建立时（对称型 NAT），所有媒体流通过 TURN 服务器中转，有带宽成本。实际中约 80% 连接可以用 STUN（或直连）完成，20% 需要 TURN 兜底。
