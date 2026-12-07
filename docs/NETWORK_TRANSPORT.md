# AC-leran 网络传输层

> **代码快照**：`master` @ `13f0d8ee`  
> **整理日期**：2026-12-06  
> **覆盖范围**：UDP/ENet 传输、AC 三通道会话层、世界态聚合、应用层编码、连接/稳态/断线时序、调试手段、已知限制  
> **阅读约定**：`source/src/server.cpp:4528` 表示「文件:行号」，均对应当前提交的真实代码，可直接跳转核对；标注「精简」的代码片段省略了与本主题无关的分支。

---

## 目录

- [0. 摘要](#0-摘要)
- [1. 分层架构](#1-分层架构)
- [2. ENet 底座：可靠 UDP](#2-enet-底座可靠-udp)
  - [2.1 对象模型](#21-对象模型)
  - [2.2 连接建立](#22-连接建立)
  - [2.3 数据报格式](#23-数据报格式)
  - [2.4 三种投递语义](#24-三种投递语义)
  - [2.5 可靠性：序号 / 窗口 / ACK / RTO](#25-可靠性序号--窗口--ack--rto)
  - [2.6 流控与拥塞控制](#26-流控与拥塞控制)
  - [2.7 分片](#27-分片)
  - [2.8 超时与断线](#28-超时与断线)
  - [2.9 事件循环顺序](#29-事件循环顺序)
- [3. AC 会话层：三通道 + 40ms 世界态](#3-ac-会话层三通道--40ms-世界态)
  - [3.1 通道划分](#31-通道划分)
  - [3.2 服务端收包：只入队，不转发](#32-服务端收包只入队不转发)
  - [3.3 世界态聚合：零拷贝 + 引用计数 + 环形轮转](#33-世界态聚合零拷贝--引用计数--环形轮转)
  - [3.4 节拍器](#34-节拍器)
  - [3.5 客户端发送](#35-客户端发送)
  - [3.6 客户端接收与分发](#36-客户端接收与分发)
  - [3.7 应用层 PING/PONG](#37-应用层-pingpong)
  - [3.8 单机与联机共用一套协议](#38-单机与联机共用一套协议)
  - [3.9 demo：把“广播包序列”存下来再放一遍](#39-demo把广播包序列存下来再放一遍)
  - [3.10 带外通道：服务器查询与 master](#310-带外通道服务器查询与-master)
- [4. 应用层编码](#4-应用层编码)
  - [4.1 变长整数](#41-变长整数)
  - [4.2 字符串 / 浮点 / IP](#42-字符串--浮点--ip)
  - [4.3 位置与角度量化](#43-位置与角度量化)
  - [4.4 位打包](#44-位打包)
  - [4.5 消息长度表](#45-消息长度表)
  - [4.6 为什么不用 struct memcpy](#46-为什么不用-struct-memcpy)
- [5. 时序链条](#5-时序链条)
  - [5.1 启动](#51-启动)
  - [5.2 连接握手](#52-连接握手)
  - [5.3 稳态：25 Hz 世界态 + 250 ms PING](#53-稳态25-hz-世界态--250-ms-ping)
  - [5.4 一个位置包的生命周期](#54-一个位置包的生命周期)
  - [5.5 可靠消息：ACK 与重传](#55-可靠消息ack-与重传)
  - [5.6 地图传输](#56-地图传输)
  - [5.7 demo 下载](#57-demo-下载)
  - [5.8 断线](#58-断线)
- [6. 调试与观测](#6-调试与观测)
- [7. 已知限制与风险](#7-已知限制与风险)
- [8. 扩展指南](#8-扩展指南)
- [附录 A：常量表](#附录-a常量表)
- [附录 B：通道路由表](#附录-b通道路由表)
- [附录 C：术语表](#附录-c术语表)
- [附录 D：核对命令](#附录-d核对命令)

---

## 0. 摘要

一句话：**AC 用 ENet 做“可靠 UDP”的底座，再在其上自建三通道会话层——位置流走不可靠、控制流按消息粒度选可靠、文件流走可靠大包；服务器不模拟移动，只做校验与中继，并把所有客户端的位置聚合成一个共享 buffer 零拷贝分发给每个人。**

- 传输层是**内嵌的 ENet 1.3.6**（`source/enet`），协议版本 `PROTOCOL_VERSION 1300`（`source/src/protocol.h:10`）。
- **游戏主通道只有一个 UDP socket、单线程轮询**：客户端在主循环里 `gets2c()`/`c2sinfo()`，专用服务器在 `serverslice()` 里收包（`source/src/server.cpp:4528`）；服务器查询与 master 通信另用独立 socket（见 §3.10）。
- **三个 ENet 通道**绑定三种 QoS：ch0 位置（不可靠）、ch1 消息（包级可靠/不可靠混合）、ch2 文件（可靠）。
- **服务器不跑移动物理**：`process()` 只做身份/地图/生命序号/长度校验，把原始位置字节攒进 `client::position`，40 ms 后统一聚合广播（`source/src/server.cpp:3133-3135` 注释直言“could be extended to move more gameplay to server (at expense of lag)”）。
- 带宽靠**量化 + 位打包 + 变长整数**压到极致：一个紧凑位置包约 9–11 字节（含消息号），设计目标能在 56 Kbps 下玩（`README.md`）。

| 项 | 值 |
| --- | --- |
| 传输库 | ENet 1.3.6（`source/enet/configure.ac:1`），静态链接 |
| 默认游戏端口 | UDP 28763（`protocol.h:5`） |
| 服务器查询端口 | UDP 28764（游戏端口 +1）/ LAN 28762（`protocol.h:6-8`） |
| 通道数 | 3（client/server 两侧一致：`client.cpp:90`、`server.cpp:4932`） |
| MTU | 1400（`enet.h:205`） |
| 世界态 tick | 40 ms（25 Hz，`server.cpp:4401`） |
| 客户端位置发送上限 | 25 Hz（`client.cpp:392`） |
| 应用层 ping | 250 ms（`client.cpp:482`） |
| 远端插值窗口 | 75 ms（`clientgame.cpp:536`） |
| 单包上限 | `MAXTRANS 5000`（`protocol.h:4`）；地图 64 KB、demo ~10 MB |
| 权威模型 | 客户端权威移动 + 服务器校验/中继；命中结算另见 `server.cpp` |

---

## 1. 分层架构

```
┌──────────────────────────────────────────────────────────────┐
│ 应用层   SV_* 消息 (protocol.h:27-55)                         │
│          putint/putuint/sendstring/bitbuf 位压缩 (protocol.cpp)│
├──────────────────────────────────────────────────────────────┤
│ 会话层   AC 三通道 + 40ms 世界态聚合 + 应用级 PING/PONG        │
│          (client.cpp, server.cpp, clients2c.cpp)              │
├──────────────────────────────────────────────────────────────┤
│ 传输层   ENet：peer 状态机 / 序列号 / ACK / RTO / 窗口 /       │
│          分片 / packetThrottle (source/enet/protocol.c 等)    │
├──────────────────────────────────────────────────────────────┤
│ 网络层   UDP socket（非阻塞；Win32 用 select）                 │
└──────────────────────────────────────────────────────────────┘
```

| 层 | 职责 | 主要文件 | 是否可替换 |
| --- | --- | --- | --- |
| 网络层 | 非阻塞 UDP、broadcast、收发缓冲 | `source/enet/win32.c`、`unix.c` | ENet 自带，也可换 epoll/IOCP |
| 传输层 | 连接状态机、可靠/不可靠、重传、流控、分片 | `source/enet/protocol.c`、`peer.c`、`host.c`、`packet.c` | 可整体换成 QUIC/KCP，但 `ENetPacket` 语义要适配 |
| 会话层 | 通道 QoS 划分、40 ms 聚合、连接认证、ping | `source/src/client.cpp`、`server.cpp`、`clients2c.cpp` | **不建议替换**，游戏逻辑与它耦合 |
| 应用层 | `SV_*` 语义、压缩编码、消息长度校验 | `source/src/protocol.h`、`protocol.cpp` | 协议版本号变更时同步升级 |

依赖方向严格向下：应用层不碰 socket，会话层不碰 UDP，只有 ENet 内部调 `enet_socket_*`。

---

## 2. ENet 底座：可靠 UDP

### 2.1 对象模型

- **host**：一个 UDP socket + 一组 peer + 共享的收发缓冲（`host->packetData[2]`、`commands[]`、`buffers[]`）。
- **peer**：一条连接。状态机为 `DISCONNECTED → CONNECTING → ACKNOWLEDGING_CONNECT → CONNECTED → DISCONNECTING → DISCONNECTED`（另有 `ZOMBIE`、`DISCONNECT_LATER`），每条 peer 维护 RTT/RTTVAR、`packetThrottle`、可靠/不可靠发送队列、`sentReliableCommands`。
- **channel**：peer 下的 N 个独立序号空间，避免“一条流的重传阻塞另一条流”。

客户端创建（不 bind，2 个 peer 槽位，3 通道，带宽不限）：

```cpp
// source/src/client.cpp:89-99
if(!clienthost)
    clienthost = enet_host_create(NULL, 2, 3, 0, 0);

if(clienthost)
{
    connpeer = enet_host_connect(clienthost, &address, 3, 0);
    enet_host_flush(clienthost);
    connmillis = totalmillis;
    connattempts = 0;
    if(!m_mp(gamemode)) gamemode = GMODE_TEAMDEATHMATCH;
}
```

服务端创建（绑定端口，peer 数 = `maxclients+1`，第 5 个参数是上行带宽 `-u`，默认 0 = 不限）：

```cpp
// source/src/server.cpp:4930-4934
ENetAddress address = { ENET_HOST_ANY, (enet_uint16)scl.serverport };
if(scl.ip[0] && enet_address_set_host(&address, scl.ip)<0) mlog(ACLOG_WARNING, "server ip not resolved!");
serverhost = enet_host_create(&address, scl.maxclients+1, 3, 0, scl.uprate);
if(!serverhost) fatal("could not create server host");
loopi(scl.maxclients) serverhost->peers[i].data = (void *)-1;
```

`peer->data` 被 AC 用作 **clientnum 反查表**（`server.cpp:4658-4659`），收包时 O(1) 定位客户端：

```cpp
// source/src/server.cpp:4679-4680
int cn = (int)(size_t)event.peer->data;
if(valid_client(cn)) process(event.packet, cn, event.channelID);
```

socket 选项（非阻塞、broadcast、256 KB 接收缓冲）：

```c
// source/enet/host.c:52-67
host->socket = enet_socket_create(ENET_SOCKET_TYPE_DATAGRAM);
...
enet_socket_set_option(host->socket, ENET_SOCKOPT_NONBLOCK, 1);
enet_socket_set_option(host->socket, ENET_SOCKOPT_BROADCAST, 1);
enet_socket_set_option(host->socket, ENET_SOCKOPT_RCVBUF, ENET_HOST_RECEIVE_BUFFER_SIZE);
enet_socket_set_option(host->socket, ENET_SOCKOPT_SNDBUF, ENET_HOST_SEND_BUFFER_SIZE);
```

### 2.2 连接建立

`enet_host_connect` 分配 peer、初始化 3 个 channel 的序号、把 `CONNECT|ACK` 命令塞进发送队列，然后靠正常 flush 发出：

```c
// source/enet/host.c:196-249（精简）
currentPeer->channels = enet_malloc(channelCount * sizeof(ENetChannel));
currentPeer->state = ENET_PEER_STATE_CONNECTING;
currentPeer->address = *address;
currentPeer->connectID = ++host->randomSeed;

for (channel = currentPeer->channels; channel < &currentPeer->channels[channelCount]; ++channel)
{
    channel->outgoingReliableSequenceNumber = 0;
    channel->outgoingUnreliableSequenceNumber = 0;
    channel->incomingReliableSequenceNumber = 0;
    channel->incomingUnreliableSequenceNumber = 0;
    ...
}

command.header.command = ENET_PROTOCOL_COMMAND_CONNECT | ENET_PROTOCOL_COMMAND_FLAG_ACKNOWLEDGE;
command.header.channelID = 0xFF;                       // 控制命令走 0xFF 通道
command.connect.mtu = ENET_HOST_TO_NET_32(currentPeer->mtu);
command.connect.windowSize = ENET_HOST_TO_NET_32(currentPeer->windowSize);
command.connect.channelCount = ENET_HOST_TO_NET_32(channelCount);
...
enet_peer_queue_outgoing_command(currentPeer, &command, NULL, 0, 0);
```

服务端在 `enet_protocol_handle_connect`（`protocol.c:256`）里校验 `connectID`/channel 数、分配 peer、协商 `mtu` 与 `windowSize`，回 `VERIFY_CONNECT`；客户端收到并 ACK 后，两端各产生一次 `ENET_EVENT_TYPE_CONNECT`。

AC 层还有自己的**重试与放弃**：每 3 秒打一行日志、最多 4 次尝试后放弃（注意真正的重传是 ENet 做的，这里只是用户可见的进度提示）：

```cpp
// source/src/client.cpp:538-548
if(connpeer && totalmillis/3000 > connmillis/3000)
{
    conoutf("attempting to connect...");
    connmillis = totalmillis;
    ++connattempts;
    if(connattempts > 3)
    {
        conoutf("\f3could not connect to server");
        abortconnect();
        return;
    }
}
```

### 2.3 数据报格式

一个 UDP 数据报 = 1 个 `ENetProtocolHeader` + 最多 `ENET_PROTOCOL_MAXIMUM_PACKET_COMMANDS (32)` 条 command + 各自的 payload。头部只有 4 字节（`sentTime` 可选，压缩/校验和可选）：

```
 0                   1                   2                   3
+-------------------+-------------------+---------------------------+
| peerID (16bit)    | sentTime (可选)   | flags: COMPRESSED/SENT_TIME|
+-------------------+-------------------+---------------------------+
peerID 低 12 位 = peer 索引，bit 12-13 = session，bit 14-15 = flags
```

关键点：**session ID** 防止“同一 5 元组上的旧连接迟到包”污染新连接（`protocol.c:990-997` 会校验 `sessionID != peer->incomingSessionID` 直接丢包）。

### 2.4 三种投递语义

`enet_peer_send` 依据 packet flag 选择 command 类型：

```c
// source/enet/peer.c:191-208
command.header.channelID = channelID;

if ((packet->flags & (ENET_PACKET_FLAG_RELIABLE | ENET_PACKET_FLAG_UNSEQUENCED)) == ENET_PACKET_FLAG_UNSEQUENCED)
{
   command.header.command = ENET_PROTOCOL_COMMAND_SEND_UNSEQUENCED | ENET_PROTOCOL_COMMAND_FLAG_UNSEQUENCED;
}
else
if (packet->flags & ENET_PACKET_FLAG_RELIABLE || channel->outgoingUnreliableSequenceNumber >= 0xFFFF)
{
   command.header.command = ENET_PROTOCOL_COMMAND_SEND_RELIABLE | ENET_PROTOCOL_COMMAND_FLAG_ACKNOWLEDGE;
}
else
{
   command.header.command = ENET_PROTOCOL_COMMAND_SEND_UNRELIABLE;
}
```

| 语义 | 命令 | 有序 | 重传 | AC 用途 |
| --- | --- | --- | --- | --- |
| 可靠 | `SEND_RELIABLE` / `SEND_FRAGMENT` | 是（通道内 seq） | 是 | ch1 的聊天/连接/计分、ch2 地图 |
| 不可靠有序 | `SEND_UNRELIABLE` | 是（旧序号丢弃） | 否 | ch0 位置（`server.cpp:510`、`client.cpp:456`） |
| 无序 | `SEND_UNSEQUENCED` | 否 | 否 | AC 未使用 |

“不可靠有序”的丢弃逻辑在 `enet_peer_queue_incoming_command`：只有 `reliableSequenceNumber == 当前 && unreliableSequenceNumber > 已收` 才收（`peer.c:853-854`），否则丢——正好是位置流想要的“旧的别再来”。

### 2.5 可靠性：序号 / 窗口 / ACK / RTO

**窗口**：每个通道 16 个可靠窗口 × 4096 个序号，最多 8 个窗口未确认（`enet.h:224-226`）。发送时窗口已满就跳过该命令（顺序发送其他通道），避免死等：

```c
// source/enet/protocol.c:1457-1469（精简）
if (!windowWrap &&
    outgoingCommand->sendAttempts < 1 &&
    !(outgoingCommand->reliableSequenceNumber % ENET_PEER_RELIABLE_WINDOW_SIZE) &&
    (channel->reliableWindows[(reliableWindow + ENET_PEER_RELIABLE_WINDOWS - 1) % ENET_PEER_RELIABLE_WINDOWS] >= ENET_PEER_RELIABLE_WINDOW_SIZE ||
      channel->usedReliableWindows & (...)))
  windowWrap = 1;
if (windowWrap) { currentCommand = enet_list_next(currentCommand); continue; }
```

**字节级流控**：还没 ACK 的字节数不能超过 `packetThrottle * windowSize / 32`（默认 `windowSize` 32768）：

```c
// source/enet/protocol.c:1474-1487
if (!windowExceeded)
{
   enet_uint32 windowSize = (peer->packetThrottle * peer->windowSize) / ENET_PEER_PACKET_THROTTLE_SCALE;
   if (peer->reliableDataInTransit + outgoingCommand->fragmentLength > ENET_MAX(windowSize, peer->mtu))
     windowExceeded = 1;
}
if (windowExceeded) { currentCommand = enet_list_next(currentCommand); continue; }
```

**RTO**：首次发送用 `RTT + 4·RTTVAR`，并记下上限；之后每次重传翻倍：

```c
// source/enet/protocol.c:1513-1520
if (outgoingCommand->roundTripTimeout == 0)
{
   outgoingCommand->roundTripTimeout = peer->roundTripTime + 4 * peer->roundTripTimeVariance;
   outgoingCommand->roundTripTimeoutLimit = peer->timeoutLimit * outgoingCommand->roundTripTimeout;
}
if (enet_list_empty(&peer->sentReliableCommands))
  peer->nextTimeout = host->serviceTime + outgoingCommand->roundTripTimeout;
```

```c
// source/enet/protocol.c:1397-1421（精简）
if (ENET_TIME_DIFFERENCE(host->serviceTime, outgoingCommand->sentTime) < outgoingCommand->roundTripTimeout)
  continue;
...
++peer->packetsLost;
outgoingCommand->roundTripTimeout *= 2;
enet_list_insert(insertPosition, enet_list_remove(&outgoingCommand->outgoingCommandList));
```

**ACK 与 RTT 估计**：回包携带 `receivedSentTime`（16 位，配合高位重建），收到后唤醒超时、更新 RTT（1/8 EWMA）、驱动拥塞控制、并从 `sentReliableCommands` 移除对应命令：

```c
// source/enet/protocol.c:816-842（精简）
receivedSentTime = ENET_NET_TO_HOST_16(command->acknowledge.receivedSentTime);
receivedSentTime |= host->serviceTime & 0xFFFF0000;
...
roundTripTime = ENET_TIME_DIFFERENCE(host->serviceTime, receivedSentTime);
enet_peer_throttle(peer, roundTripTime);

peer->roundTripTimeVariance -= peer->roundTripTimeVariance / 4;
if (roundTripTime >= peer->roundTripTime)
{
   peer->roundTripTime += (roundTripTime - peer->roundTripTime) / 8;
   peer->roundTripTimeVariance += (roundTripTime - peer->roundTripTime) / 4;
}
else
{
   peer->roundTripTime -= (peer->roundTripTime - roundTripTime) / 8;
   peer->roundTripTimeVariance += (peer->roundTripTime - roundTripTime) / 4;
}
```

### 2.6 流控与拥塞控制

`packetThrottle`（0–32，默认 32）本质是一个“允许在途窗口比例”，按 RTT 相对基线的变化加减：

```c
// source/enet/peer.c:61-90（精简）
if (peer->lastRoundTripTime <= peer->lastRoundTripTimeVariance)
  peer->packetThrottle = peer->packetThrottleLimit;
else if (rtt < peer->lastRoundTripTime)
{
   peer->packetThrottle += peer->packetThrottleAcceleration;
   if (peer->packetThrottle > peer->packetThrottleLimit) peer->packetThrottle = peer->packetThrottleLimit;
}
else if (rtt > peer->lastRoundTripTime + 2 * peer->lastRoundTripTimeVariance)
{
   if (peer->packetThrottle > peer->packetThrottleDeceleration) peer->packetThrottle -= peer->packetThrottleDeceleration;
   else peer->packetThrottle = 0;
}
```

此外还有主机级带宽节流（`enet_host_bandwidth_throttle`，每 1 s 重算一次），在 `serverhost` 配了 `-u` 上行带宽时生效。

AC 客户端把参数改成更灵敏的 5 ms / 2 / 2（发送一条 `THROTTLE_CONFIGURE` 让服务器按同样参数对待这条 peer）：

```cpp
// source/src/client.cpp:32-41
VARF(throttle_interval, 0, 5, 30, throttle());
VARF(throttle_accel,    0, 2, 32, throttle());
VARF(throttle_decel,    0, 2, 32, throttle());

void throttle()
{
    if(!curpeer) return;
    ASSERT(ENET_PEER_PACKET_THROTTLE_SCALE==32);
    enet_peer_throttle_configure(curpeer, throttle_interval*1000, throttle_accel, throttle_decel);
}
```

### 2.7 分片

超过 `mtu - header` 的包自动分片，每片带 `startSequenceNumber / fragmentCount / fragmentNumber / fragmentOffset / totalLength`：

```c
// source/enet/peer.c:111-138
fragmentLength = peer->mtu - sizeof(ENetProtocolHeader) - sizeof(ENetProtocolSendFragment);
if (peer->host->checksum != NULL)
  fragmentLength -= sizeof(enet_uint32);

if (packet->dataLength > fragmentLength)
{
   enet_uint32 fragmentCount = (packet->dataLength + fragmentLength - 1) / fragmentLength, ...
   if ((packet->flags & (ENET_PACKET_FLAG_RELIABLE | ENET_PACKET_FLAG_UNRELIABLE_FRAGMENT)) == ENET_PACKET_FLAG_UNRELIABLE_FRAGMENT && ...)
     commandNumber = ENET_PROTOCOL_COMMAND_SEND_UNRELIABLE_FRAGMENT;
   else
     commandNumber = ENET_PROTOCOL_COMMAND_SEND_FRAGMENT | ENET_PROTOCOL_COMMAND_FLAG_ACKNOWLEDGE;
```

接收端在 `enet_peer_queue_incoming_command` 里按 `fragmentNumber` 缓存、集齐后重组；**任何一个分片长期不来，整包在超时后丢弃（可靠包则触发重传）**。

### 2.8 超时与断线

```c
// source/enet/protocol.c:1404-1411
if (peer->earliestTimeout != 0 &&
     (ENET_TIME_DIFFERENCE(host->serviceTime, peer->earliestTimeout) >= peer->timeoutMaximum ||
       (outgoingCommand->roundTripTimeout >= outgoingCommand->roundTripTimeoutLimit &&
         ENET_TIME_DIFFERENCE(host->serviceTime, peer->earliestTimeout) >= peer->timeoutMinimum)))
{
   enet_protocol_notify_disconnect(host, peer, event);
```

默认值（`enet.h:217-219`）：`timeoutLimit = 32`、`timeoutMinimum = 5000 ms`、`timeoutMaximum = 30000 ms`。即：

- 某个可靠命令连续重传、RTO 已放大到 32 倍，且最早超时已持续 ≥ 5 s → 断开；
- 或无论 RTO 如何，最早超时累计 ≥ 30 s → 断开。

对**不可靠**流量，ENet 用“定期 ping + `lastReceiveTime`”维持连接活性；`pingInterval` 默认 500 ms（`enet.h:220`），空闲时会自动插 ping。

### 2.9 事件循环顺序

```c
// source/enet/protocol.c:1767-1837（精简）
int enet_host_service(ENetHost *host, ENetEvent *event, enet_uint32 timeout)
{
    dispatch_incoming_commands(...);            // 先吐已排队事件
    host->serviceTime = enet_time_get();
    timeout += host->serviceTime;
    do {
        if (带宽节流到期) enet_host_bandwidth_throttle(host);
        send_outgoing_commands(host, event, 1);  // 发：ACK → 超时检查 → 可靠 → 自动 ping → 不可靠
        receive_incoming_commands(host, event);  // 收：recvfrom → 解析 → 可能产生事件
        send_outgoing_commands(host, event, 1);  // 再发一次，把刚收到的 ACK 立即反映出去
        dispatch_incoming_commands(...);
    } while (超时未到);
}
```

`enet_host_flush` 是“只发不收”：

```c
// source/enet/protocol.c:1725-1729
void enet_host_flush (ENetHost * host)
{
    host->serviceTime = enet_time_get();
    enet_protocol_send_outgoing_commands(host, NULL, 0);
}
```

`enet_protocol_send_outgoing_commands` 内部按 **ACK → 超时重排 → 可靠 → 自动 ping → 不可靠** 的顺序填充同一个数据报（`protocol.c:1580-1613`），这样“确认”永远比“数据”先上路，缩短重传反馈回路。

---

## 3. AC 会话层：三通道 + 40ms 世界态

### 3.1 通道划分

| 通道 | 内容 | 可靠性 | 发送时机 | 代码 |
| --- | --- | --- | --- | --- |
| 0 | `SV_POS` / `SV_POSC*`（位置） | 不可靠、通道内有序（旧包丢弃） | 客户端 ≥ 40 ms 一包 | `client.cpp:456`、`server.cpp:510` |
| 1 | 所有 `SV_*` 控制/事件消息、`SV_PING`/`SV_PONG` | 包级：任一消息要求可靠则整包可靠 | 客户端 250 ms 或有攒包；服务器即时或随世界态 | `client.cpp:488`、`server.cpp:520` |
| 2 | 地图 / demo 裸文件 | 可靠（ENet 自动分片） | 事件驱动 | `client.cpp:657`、`clients2c.cpp:1478` |

服务端发送入口只有一个（`n < 0` 表示广播，本地客户端走直调）：

```cpp
// source/src/server.cpp:431-451
void sendpacket(int n, int chan, ENetPacket *packet, int exclude, bool demopacket)
{
    if(n<0)
    {
        recordpacket(chan, packet->data, (int)packet->dataLength);
        loopv(clients) if(i!=exclude && (clients[i]->type!=ST_TCPIP || clients[i]->isauthed)) sendpacket(i, chan, packet, -1, demopacket);
        return;
    }
    switch(clients[n]->type)
    {
        case ST_TCPIP:
        {
            enet_peer_send(clients[n]->peer, chan, packet);
            break;
        }

        case ST_LOCAL:
            localservertoclient(chan, packet->data, (int)packet->dataLength, demopacket);
            break;
    }
}
```

**容易误解的一点**：channel 1 不等于“可靠”。可靠性是 packet flag，不是通道属性。多条消息打进一个包时，只要有一条标了 `p.reliable()`，整包（连同里面的 ping）都会要求 ACK：

```cpp
// source/src/client.cpp:473-481（精简）
while(i < messages.length()) // 发送上一帧攒下的消息
{
    int len = messages[i] | ((messages[i+1]&0x7F)<<8);
    if(p.remaining() < len) break;
    if(messages[i+1]&0x80) p.reliable();     // addmsg 的 'r' 标记
    p.put(&messages[i+2], len);
    i += 2 + len;
}
```

### 3.2 服务端收包：只入队，不转发

`process()` 开头处理**未认证**连接：未认证时只允许 `SV_SERVINFO_RESPONSE` 与 `SV_CONNECT`，且禁止 channel 0：

```cpp
// source/src/server.cpp:3146-3151
if(cl && !cl->isauthed)
{
    int clientrole = CR_DEFAULT;
    if(chan==0) return;
    else if(chan!=1 || ((type = getint(p)) != SV_SERVINFO_RESPONSE && type != SV_CONNECT))
        disconnect_client(sender, DISC_TAGT);
```

认证通过后进入消息循环，把“需要中继出去”的末尾字节原样收进 `cl->messages`：

```cpp
// source/src/server.cpp:3324-3344（精简）
if(packet->flags&ENET_PACKET_FLAG_RELIABLE) reliablemessages = true;

#define QUEUE_MSG { if(cl->type==ST_TCPIP) while(curmsg<p.length()) cl->messages.add(p.buf[curmsg++]); }
#define QUEUE_BUF(body) { if(cl->type==ST_TCPIP) { curmsg = p.length(); { body; } } }
#define QUEUE_INT(n) QUEUE_BUF(putint(cl->messages, n))
```

位置消息则不只是入队，还要**解析校验 + 覆盖服务器侧状态**（服务器要知道每个人的位置，用于生成事件、判断出生点/视野）：

```cpp
// source/src/server.cpp:3800-3846（精简）
case SV_POSC: case SV_POSC2: case SV_POSC3: case SV_POSC4:
{
    bitbuf<ucharbuf> q(p);
    int cn = q.getbits(5);
    if(cn!=sender) { disconnect_client(sender, DISC_CN); return; }
    int usefactor = type - SV_POSC + 7;
    int xt = q.getbits(usefactor + 4);
    int yt = q.getbits(usefactor + 4);
    cl->yaw = (int)decodeyaw(q.getbits(YAWBITS));
    cl->pitch = (int)decodepitch(q.getbits(PITCHBITS));
    cl->f = q.getbits(FLAGBITS);
    ...
    if(!sg->curmap) break;                       // 没有地图时不接受紧凑包
    if(!cl->isonrightmap || p.remaining() || p.overread()) { p.flags = 0; break; }
    if(((cl->f >> 6) & 1) != (cl->state.lifesequence & 1) ||
        usefactor != (sg->curmap->sfactor < 7 ? 7 : sg->curmap->sfactor)) break;   // 生命序号奇偶 + 地图尺寸校验
    cl->state.o.x = xt / DMF;
    cl->state.o.y = yt / DMF;
    cl->state.o.z = zt / DMF;
    if(cl->type==ST_TCPIP && (cl->state.state==CS_ALIVE || cl->state.state==CS_EDITING))
    {
        cl->position.setsize(0);
        while(curmsg<p.length()) cl->position.add(p.buf[curmsg++]);   // 原始字节入队，稍后广播
    }
    break;
}
```

注意 `lifesequence` 奇偶位：服务器**不阻止**客户端瞬移/加速，只能用“生命序号必须匹配”“地图必须一致”“clientnum 必须是发送者”“包不能有剩余字节”这类低成本一致性检查过滤畸形/串线包。反作弊逻辑在 `ACAC`、vita 白名单、demo 签名等路径里，不在这层。

### 3.3 世界态聚合：零拷贝 + 引用计数 + 环形轮转

`buildworldstate()` 是整层最精妙的一段。目标：**一次拼接，服务所有客户端，不复制 payload**。

```cpp
// source/src/server.cpp:455-536（精简）
bool buildworldstate()
{
    static struct { int posoff, poslen, msgoff, msglen; } pkt[MAXCLIENTS];
    worldstate &ws = *new worldstate;
    loopv(clients)
    {
        client &c = *clients[i];
        if(c.type!=ST_TCPIP || !c.isauthed) continue;
        c.overflow = 0;
        if(c.position.empty()) pkt[i].posoff = -1;
        else
        {
            pkt[i].posoff = ws.positions.length();
            ws.positions.put(c.position.getbuf(), c.position.length());
            pkt[i].poslen = ws.positions.length() - pkt[i].posoff;
            c.position.setsize(0);                  // 取走即清空
        }
        if(c.messages.empty()) pkt[i].msgoff = -1;
        else
        {
            pkt[i].msgoff = ws.messages.length();
            putint(ws.messages, SV_CLIENT);         // 中继消息统一包一层 SV_CLIENT + cn + len
            putint(ws.messages, c.clientnum);
            putuint(ws.messages, c.messages.length());
            ws.messages.put(c.messages.getbuf(), c.messages.length());
            pkt[i].msglen = ws.messages.length() - pkt[i].msgoff;
            c.messages.setsize(0);
        }
    }
    int psize = ws.positions.length(), msize = ws.messages.length();
    if(psize)
    {
        recordpacket(0, ws.positions.getbuf(), psize);   // 同时写 demo
        ucharbuf p = ws.positions.reserve(psize);        // 尾部再复制一份，见下文
        p.put(ws.positions.getbuf(), psize);
        ws.positions.addbuf(p);
    }
    ...
    loopv(clients)                              // 第二遍：给每个客户端切一段连续 buffer
    {
        client &c = *clients[i];
        if(c.type!=ST_TCPIP || !c.isauthed) continue;
        ENetPacket *packet = enet_packet_create(&ws.positions[pkt[i].posoff<0 ? 0 : pkt[i].posoff+pkt[i].poslen],
                                                pkt[i].posoff<0 ? psize : psize-pkt[i].poslen,
                                                ENET_PACKET_FLAG_NO_ALLOCATE);
        sendpacket(c.clientnum, 0, packet);
        if(!packet->referenceCount) enet_packet_destroy(packet);
        else { ++ws.uses; packet->freeCallback = cleanworldstate; }   // 谁还在引用，就晚点再释放
    }
}
```

三个设计点：

1. **零拷贝**：`ENET_PACKET_FLAG_NO_ALLOCATE` 让 `ENetPacket::data` 直接指向 `ws` 的 buffer；ENet 发送/重传期间只持有指针。
2. **引用计数 + freeCallback**：同一份 buffer 被 N 个 peer 的发送队列引用；`worldstate.uses` 记录引用数，最后一个包被 ENet 释放时回调 `cleanworldstate()`（`server.cpp:415-429`）递减，归零才 `delete ws`。这样既避免了 per-client 复制，也避免了悬垂指针。
3. **`[A][A]` 双写实现“环形连续切片”**：客户端 `i` 的包从“自己那段之后”取到缓冲区末尾。由于“绕过末尾回到开头”在内存里不连续，所以把整段再复制一份接在尾部，使任意起点到末尾都连续。顺带一个优化：**自己的位置不再回显**（客户端本来就是权威），包更小。

`worldstate` 的释放回调：

```cpp
// source/src/server.cpp:415-429
void cleanworldstate(ENetPacket *packet)
{
   loopv(worldstates)
   {
       worldstate *ws = worldstates[i];
       if(ws->positions.inbuf(packet->data) || ws->messages.inbuf(packet->data)) ws->uses--;
       else continue;
       if(!ws->uses)
       {
           delete ws;
           worldstates.remove(i);
       }
       break;
   }
}
```

### 3.4 节拍器

```cpp
// source/src/server.cpp:4396-4406
void sendworldstate()
{
    static enet_uint32 lastsend = 0;
    if(clients.empty()) return;
    enet_uint32 curtime = enet_time_get()-lastsend;
    if(curtime<40) return;                       // 25 Hz 上限
    bool flush = buildworldstate();
    lastsend += curtime - (curtime%40);          // 相位对齐，避免累积漂移
    if(flush) enet_host_flush(serverhost);
    if(demorecord) sg->recordpackets = true;     // 旧世界态发完再开始录新包
}
```

`lastsend += curtime - curtime%40` 让节拍锁在 40 ms 的整数倍上；如果用 `lastsend = now`，抖动会累积成漂移。

服务器主循环（专用服务器）：

```cpp
// source/src/server.cpp:4641-4697（精简）
ENetEvent event;
bool serviced = false;
while(!serviced)
{
    if(enet_host_check_events(serverhost, &event) <= 0)
    {
        if(enet_host_service(serverhost, &event, timeout) <= 0) break;
        serviced = true;
    }
    entropy_add_byte(event.type);
    switch(event.type)
    {
        case ENET_EVENT_TYPE_CONNECT: { client &c = addclient(); ... sendservinfo(c); } break;
        case ENET_EVENT_TYPE_RECEIVE:
            if(valid_client(cn)) process(event.packet, cn, event.channelID);
            if(event.packet->referenceCount==0) enet_packet_destroy(event.packet);
            break;
        case ENET_EVENT_TYPE_DISCONNECT: disconnect_client(cn); break;
    }
}
sendworldstate();
```

`serverslice(5)` 的 5 ms 只是等待事件的上限，不决定发包频率；发包频率由 `sendworldstate()` 的 40 ms 门限决定。循环的行为是：**先用 `check_events` 把已排队的事件抽干，再最多等待并处理一个新事件**（`serviced` 标志），避免一次唤醒里长时间阻塞在网络上。

### 3.5 客户端发送

帧内顺序是刻意排的：`gets2c()` 早（拿到最新远端状态），`c2sinfo()` 最后（把本帧输入发出去，减少“有效帧延迟”）。

```cpp
// source/src/clientgame.cpp:682-695
syncentchanges();
physicsframe();
checkweaponstate();
if(getclientnum()>=0) shoot(player1, worldpos);     // only shoot when connected to server
movebounceents();
moveotherplayers();
gets2c();
showrespawntimer();
if(m_botmode) BotManager.Think();
movelocalplayer();
c2sinfo(player1);   // do this last, to reduce the effective frame lag
```

完整发送逻辑：

```cpp
// source/src/client.cpp:389-493（精简）
void c2sinfo(playerent *d)
{
    if(d->clientnum<0) return;               // 还没收到 WELCOME
    if(totalmillis-lastupdate<40) return;    // 不超过 25 Hz

    if(d->state==CS_ALIVE || d->state==CS_EDITING)
    {
        packetbuf q(100);
        int cn = d->clientnum,
            x = (int)(d->o.x*DMF + 0.5f),    // 1/16 格量化
            y = (int)(d->o.y*DMF + 0.5f),
            z = (int)floorf((d->o.z - d->eyeheight)*DMF + 0.5f),
            zsign = z < 0 ? 1 : 0,
            ya = encodeyaw(d->yaw),
            pi = encodepitch(d->pitch),
            dx = (int)floorf(d->vel.x*DVELF + 0.5f),
            dy = (int)floorf(d->vel.y*DVELF + 0.5f),
            dz = (int)floorf(d->vel.z*DVELF + 0.5f);
        int f = (d->strafe + 4 + d->move*3 + (d->onladder?9:0) + (d->crouching?18:0))  // 6 种状态压进 5 bit
                 | (((int)d->scoping)<<5) | ((d->lifesequence&1)<<6) | (((int)d->onfloor)<<7)
                 | (((int)d->jumpd)<<8) | (((int)(dx||dy||dz))<<9) | (zsign << 10);
        ...
        bitbuf<packetbuf> b(q);
        putint(q, SV_POSC + usefactor - 7);
        b.putbits(5, cn);
        b.putbits(usefactor + 4, x);
        b.putbits(usefactor + 4, y);
        b.putbits(YAWBITS, ya);
        b.putbits(PITCHBITS, pi);
        b.putbits(FLAGBITS, f);
        if(f & (1<<9)) { b.putbits(4, dx+8); b.putbits(4, dy+8); b.putbits(4, dz+8); }
        int s = (b.rembits() - 1 + 8) % 8;   // z 用 3..10 bit 动态宽度（放不下就 11 bit）
        if(s < 3) s += 8;
        if(z >= (1 << s)) s = 11;
        b.putbits(1, s == 11 ? 1 : 0);
        b.putbits(s, z);
        sendpackettoserv(0, q.finalize());   // 通道 0，不可靠
        d->jumpd = false;
    }

    if(sendmapidenttoserver || messages.length() || totalmillis-lastping>250)
    {
        packetbuf p(MAXTRANS);
        ...
        if(totalmillis-lastping>250) { putint(p, SV_PING); putint(p, totalmillis); lastping = totalmillis; }
        if(p.length()) sendpackettoserv(1, p.finalize());
    }

    if(clienthost) enet_host_flush(clienthost);
    lastupdate = totalmillis;
}
```

几个要点：

- **位置包只有玩家活着/在编辑时发**；观战/死亡时 ch0 静默，靠 ch1 的事件驱动状态切换。
- `SV_POSC + usefactor - 7`：`usefactor` 由地图尺寸决定（7..10），直接映射到 `SV_POSC`..`SV_POSC3` 四个消息号，接收端据此恢复 x/y 位宽。
- 经典 `SV_POS`（`client.cpp:442-455`）是给“坐标超出紧凑范围”兜底的，约 20 字节。
- 每帧只 flush 一次，把 ch0 与 ch1 的待发包合并成尽量少的 UDP 数据报。

### 3.6 客户端接收与分发

```cpp
// source/src/client.cpp:550-589（精简）
while(clienthost!=NULL && enet_host_service(clienthost, &event, 0)>0)
switch(event.type)
{
    case ENET_EVENT_TYPE_CONNECT:
        disconnect(1); curpeer = connpeer; connpeer = NULL; connected = 1;
        conoutf("connected to server");
        exechook(HOOK_SP_MP, "onConnect", "%d", -1);
        throttle();
        if(editmode) toggleedit(true);
        break;

    case ENET_EVENT_TYPE_RECEIVE:
        pktlogger.queue(event.packet);          // 抓包/调试用，所有权转移给 logger
        if(discmillis) conoutf("attempting to disconnect...");
        else servertoclient(event.channelID, event.packet->data, (int)event.packet->dataLength);
        break;                                  // packet 由 logger 释放

    case ENET_EVENT_TYPE_DISCONNECT:
        if(event.peer==connpeer) { conoutf("\f3could not connect to server"); abortconnect(); }
        else { conoutf("\f3server network error, disconnecting (%s) ...", disc_reason(event.data)); disconnect(); }
        return;
}
```

通道到处理函数的映射极简（见 §3.1）：

```cpp
// source/src/clients2c.cpp:1471-1480
void servertoclient(int chan, uchar *buf, int len, bool demo)
{
    ucharbuf p(buf, len);
    switch(chan)
    {
        case 0: parsepositions(p); break;
        case 1: parsemessages(-1, NULL, p, demo); break;
        case 2: receivefile(p.buf, p.maxlen); break;
    }
}
```

`parsepositions()` 在一次调用里解析**多个**玩家的位置块（因为服务器把多人的位置拼进了一个包）：

```cpp
// source/src/clients2c.cpp:114-234（精简）
void parsepositions(ucharbuf &p)
{
    int type;
    while(p.remaining()) switch(type = getint(p))
    {
        case SV_POS: case SV_POSC: case SV_POSC2: case SV_POSC3: case SV_POSC4:
        {
            int cn, f, yaw, pitch, z;
            vec o, vel;
            if(type != SV_POS)
            {
                bitbuf<ucharbuf> q(p);
                cn = q.getbits(5);
                int usefactor = type - SV_POSC + 7;
                o.x = q.getbits(usefactor + 4) / DMF;
                o.y = q.getbits(usefactor + 4) / DMF;
                yaw = q.getbits(YAWBITS);
                pitch = q.getbits(PITCHBITS);
                f = q.getbits(FLAGBITS);
                if(f & (1 << 9)) { vel.x = (q.getbits(4) - 8) / DVELF; ... }
                else vel.x = vel.y = vel.z = 0.0f;
                int full = q.getbits(1);
                int s = q.rembits();
                if(s < 3) s += 8;
                if(full) s = 11;
                z = q.getbits(s);
            }
            ...
            int seqcolor = (f>>6)&1;
            playerent *d = getclient(cn);
            if(!d || seqcolor!=(d->lifesequence&1)) continue;   // 生命序号不匹配 → 丢弃
            ...
            d->o = o; d->o.z += d->eyeheight;
            d->yaw = decodeyaw(yaw);
            d->pitch = decodepitch(pitch);
            ...
            d->last_pos = totalmillis;
            updateplayerpos(d);
            updatelagtime(d);
            ...
        }
    }
}
```

注意 `while(p.remaining())`：**一个 UDP 包 = 多个位置块**，这就是服务器聚合带来的带宽收益（IP/UDP/ENet 头只付一次）。

### 3.7 应用层 PING/PONG

ENet 自己有 ping（500 ms，用于 RTT 与保活），AC 又做了一套业务级 ping（250 ms，用于计分板显示，并与服务器回包走同一条可靠/不可靠通道）：

```cpp
// source/src/server.cpp:3752-3761
case SV_PING:
    sendf(sender, 1, "ii", SV_PONG, getint(p));
    break;

case SV_CLIENTPING:
{
    int ping = getint(p);
    if(cl) cl->ping = cl->ping == 9999 ? ping : (cl->ping * 4 + ping) / 5;
    QUEUE_MSG;          // 顺带广播给所有人（记分板用）
    break;
}
```

客户端收到 `SV_PONG` 后用 1/6 平滑算 ping，并立刻回一个 `SV_CLIENTPING`（服务器再广播）：

```cpp
// source/src/clients2c.cpp:927-932
case SV_PONG:
{
    int millis = getint(p);
    addmsg(SV_CLIENTPING, "i", player1->ping = max(0, (player1->ping*5+totalmillis-millis)/6));
    break;
}
```

因为 `SV_PONG` 是**即时回包**（不等 40 ms 节拍），ping 数值反映的是真实 RTT，而非 tick 粒度。

### 3.8 单机与联机共用一套协议

单机/局域网房主模式下 `serverhost` 不必存在，客户端与“服务器”通过直接函数调用交互，协议代码 100% 复用：

```cpp
// source/src/client.cpp:375-379
void sendpackettoserv(int chan, ENetPacket *packet)
{
    if(curpeer) enet_peer_send(curpeer, chan, packet);
    else localclienttoserver(chan, packet);
}
```

```cpp
// source/src/server.cpp:4348-4351
void localclienttoserver(int chan, ENetPacket *packet)
{
    process(packet, 0, chan);
}
```

反方向：`sendpacket()` 的 `ST_LOCAL` 分支调 `localservertoclient()` → `servertoclient()`（`clients2c.cpp:1482-1486`）。这把“网络问题”与“游戏逻辑问题”解耦得很好：单人模式也能跑完整的 `process()` 路径，便于调试。代价是**单机路径没有 ENet 的丢包/乱序/重传行为**，网络相关的 bug 只能在联机或 `localconnect` 下复现。

### 3.9 demo：把“广播包序列”存下来再放一遍

demo 不是“重放物理”，而是**录制服务器发出的原始包**：

```cpp
// source/src/server.cpp:953-982
void writedemo(int chan, void *data, int len)
{
    if(demorecord && !demorecord->sequence) demorecord = NULL;
    if(!demorecord || !demorecord->rb) return;
    int stamp[3] = { sg->gamemillis, chan, len };     // 时间戳 + 通道 + 长度
    if(demorecord->rb->maxsize() - demorecord->rb->length() > int(sizeof(stamp)) + len)
    {
        lilswap(stamp, 3);
        demorecord->rb->add((uchar *)stamp, sizeof(stamp));
        tigerhash_add(demorecord->tiger, (uchar *)stamp, sizeof(stamp), demorecord->tigerstate);
        demorecord->rb->add((uchar *)data, len);
        tigerhash_add(demorecord->tiger, (uchar *)data, len, demorecord->tigerstate);
        sem_demoworkerthread.post();                  // 后台线程落盘/压缩
    }
    ...
}

void recordpacket(int chan, void *data, int len)
{
    if(sg->recordpackets) writedemo(chan, data, len);
}
```

回放时按 `gamemillis` 到点重放，走的还是 `sendpacket(-1, chan, ...)` 广播路径，于是“回放”与“真实联机”共享同一套接收代码：

```cpp
// source/src/server.cpp:1256-1285（精简）
void readdemo()
{
    if(!demoplayback) return;
    while(sg->gamemillis >= nextplayback)
    {
        int chan, len;
        demoplayback->read(&chan, sizeof(chan));
        demoplayback->read(&len, sizeof(len));
        lilswap(&chan, 1); lilswap(&len, 1);
        ENetPacket *packet = enet_packet_create(NULL, len, 0);
        demoplayback->read(packet->data, len);
        sendpacket(-1, chan, packet, -1, true);
        if(!packet->referenceCount) enet_packet_destroy(packet);
        demoplayback->read(&nextplayback, sizeof(nextplayback));
        lilswap(&nextplayback, 1);
    }
}
```

副作用：demo 文件天然包含“原始未压缩字节”，所以**体积 ≈ 整局游戏的出网流量**；也解释了为什么 demo 校验用 Tiger 哈希 + 服务器/客户端签名（防篡改）。

### 3.10 带外通道：服务器查询与 master

游戏流量之外还有一组**不复用游戏 ENet host** 的 socket，用于服务器列表/查询：

- `pongsock`：绑 `游戏端口 + 1`（28764），收到查询就回 `协议版本/模式/人数/剩余分钟/地图/描述/maxclients/flags`，再按需回 `EXT_PLAYERSTATS` 等扩展（`serverms.cpp:178-270`，`EXT_*` 定义在 `protocol.h:92-103`）。
- `lansock`：绑 28762，用于局域网广播发现。
- `mastersock`：TCP 连 master server，定期 `regserv`（`serverms.cpp:46-70`、`167-176`）。

```cpp
// source/src/serverms.cpp:219-236（精简）
ucharbuf pi(data, len), po(&data[len], sizeof(data)-len);
bool std = false;
if(getint(pi) != 0) // std pong
{
    (*mnum)++; *mrec += len; std = true;
    putint(po, protocol_version);
    putint(po, mode);
    putint(po, numplayers);
    putint(po, minremain);
    sendstring(smapname, po);
    sendstring(servdesccur, po);
    putint(po, scl.maxclients);
    putint(po, getpongflags(addr.host));
    ...
}
```

---

## 4. 应用层编码

### 4.1 变长整数

```cpp
// source/src/protocol.cpp:13-35
template<class T>
static inline void putint_(T &p, int n)
{
    DEBUGVAR(n);
    if(n<128 && n>-127) p.put(n);                                           // 1 字节
    else if(n<0x8000 && n>=-0x8000) { p.put(0x80); p.put(n); p.put(n>>8); }  // 3 字节
    else { p.put(0x81); p.put(n); p.put(n>>8); p.put(n>>16); p.put(n>>24); } // 5 字节
}
```

配套的还有：

| 函数 | 编码 | 用途 |
| --- | --- | --- |
| `putuint` / `getuint` | 7-bit 分组，最多 28 位 | 坐标、长度、索引（`protocol.cpp:65-104`） |
| `putaint` / `getaint` | -1..252 一字节，-256..65279 三字节 | 多为正数的差值/ID（`protocol.cpp:38-61`） |
| `putfloat` | 小端原始 4 字节 | 少量必须保留精度的标量 |
| `sendstring` | 逐字符 `putint` + `\0` | 名字/聊天/地图名 |

### 4.2 字符串 / 浮点 / IP

```cpp
// source/src/protocol.cpp:124-135
template<class T>
static inline void sendstring_(const char *text, T &p)
{
    const char *t = text;
    if(t) { while(*t) putint(p, *t++); }
    putint(p, 0);
}
```

注意 `getstring` 有**越界保护**：缓冲区满或包读尽就返回（`protocol.cpp:137-150`），配合 `msgsizelookup` 与 `p.overread()` 构成“长度校验”防线。IP 用固定 4 字节小端（`putip4`/`getip4`，`protocol.cpp:152-169`）。

### 4.3 位置与角度量化

```cpp
// source/src/protocol.h:77-83
#define DMF 16.0f        // 位置：1/16 格
#define DNF 100.0f
#define DVELF 4.0f       // 速度：1/4
#define MAXPITCH 90.0f
#define PITCHBITS 8
#define YAWBITS 10
#define FLAGBITS 11
```

```cpp
// source/src/protocol.cpp:547-579（精简）
int encodepitch(float p) // -30°..30° 双倍精度，其余一半精度
{
    const int thres = (1 << 24) / 3;
    int r = (int)(p * (1 << 24)) / MAXPITCH;
    if(r > thres) r = r / 4 + (1 << 22);
    else if(r < -thres) r = r / 4 - (1 << 22);
    r += (1 << 23) + (1 << (23 - PITCHBITS));
    if(r < 0) r = 0;
    else if(r >= (1 << 24)) r = (1 << 24) - 1;
    return r >> (24 - PITCHBITS);
}

int encodeyaw(float y) // 简单四舍五入成 10 bit（360° 一圈）
{
    int r = (int)floorf(y * (1 << YAWBITS) / 360.0f + 0.5f);
    return r & ((1 << YAWBITS) - 1);
}
```

pitch 的“分段精度”很实用：射击游戏大部分时间俯仰在 ±30° 内，给双倍分辨率；抬头/低头极端值降精度，省出位数。

### 4.4 位打包

`bitbuf` 是纯 C++ 的位流适配器（`source/src/tools.h:280-317`）：

```cpp
// source/src/tools.h:303-317
void putbits(int n, int v)
{
    while(n > 0)
    {
        if(!blen) { q.put(0); if(q.overwrote()) return; }
        int r = 8 - blen;
        if(r > n) r = n;
        q.buf[q.len - 1] |= (v & ((1 << r) - 1)) << blen;
        n -= r; v >>= r;
        blen = (blen + r) % 8;
    }
}

int rembits() { return (8 - blen) % 8; }   // 0..7 bits remaining in current byte
```

`rembits()` 让 `SV_POSC` 能“把 z 塞进剩余位宽”：先算当前字节剩余 3..10 位，若 z 放不下就退回 11 位并置 `zfull=1`。这就是为什么一个位置包能稳定在 9–11 字节（含 1 字节消息号）。

`SV_POSC` 位布局（客户端 `client.cpp:421-439` / 服务端 `server.cpp:3805-3833` / 客户端解析 `clients2c.cpp:129-148` 三处必须完全一致）：

| 字段 | 位宽 | 说明 |
| --- | --- | --- |
| clientnum | 5 | 0–31（`MAXPLAYERS 32`） |
| x | `usefactor+4`（11–14） | 1/16 格 |
| y | `usefactor+4`（11–14） | 1/16 格 |
| yaw | 10 | 360°/1024 |
| pitch | 8 | 分段精度 |
| flags | 11 | bit0-4 移动/蹲/梯，bit5 开镜，bit6 生命奇偶，bit7 onfloor，bit8 jumpd，bit9 有速度，bit10 z 符号 |
| vel x/y/z | 4×3（仅 bit9） | 1/4 格每帧，偏移 +8 |
| zfull | 1 | 是否需要 11 位 z |
| z | 3–10 或 11 | 动态宽度 |

### 4.5 消息长度表

固定长度消息在 `msgsizes[]` 里登记：客户端 `addmsg()` 发送前断言长度与表一致；服务端在 `process()` 的 `default:` 分支用 `msgsizelookup()` 跳过不需要逐字段解释的定长消息（`size<=0` 视为非法并断开）：

```cpp
// source/src/protocol.cpp:581-621（精简）
static const int msgsizes[] =               // size inclusive message token, 0 for variable or not-checked sizes
{
    SV_SERVINFO, 1, SV_SERVINFO_RESPONSE, 0, SV_SERVINFO_CONTD, 0, SV_WELCOME, 2, SV_INITCLIENT, 0, SV_POS, 0, SV_POSC, 0, ...
    SV_SHOOT, 0, SV_EXPLODE, 0, SV_SUICIDE, 1, SV_AKIMBO, 2, SV_RELOAD, 3,
    SV_GIBDIED, 5, SV_DIED, 5, SV_GIBDAMAGE, 7, SV_DAMAGE, 7, SV_HITPUSH, 6, SV_SHOTFX, 6, SV_THROWNADE, 8,
    ...
    -1
};

int msgsizelookup(int msg)
{
    static int sizetable[SV_NUM] = { -1 };
    if(sizetable[0] < 0) { ... }
    return msg >= 0 && msg < SV_NUM ? sizetable[msg] : -1;
}
```

`addmsg()` 在 `_DEBUG` 之外也会 `fatal()`：

```cpp
// source/src/client.cpp:364-365
int num = nums?0:numi, msgsize = msgsizelookup(type);
if(msgsize && num!=msgsize) { fatal("inconsistent msg size for %d (%d != %d)", type, num, msgsize); }
```

服务端对“已知但不单独处理”的消息按表跳过（既保证长度正确，也把原始字节转发出去）：

```cpp
// source/src/server.cpp:4330-4336
default:
{
    int size = msgsizelookup(type);
    if(size<=0) { if(sender>=0) disconnect_client(sender, DISC_TAGT); return; }
    loopi(size-1) getint(p);
    QUEUE_MSG;
    break;
}
```

### 4.6 为什么不用 struct memcpy

- 跨平台字节序/对齐/`float` 表示不一致 → 全部显式小端；
- 带宽是第一约束（目标 56 Kbps）→ 变长 + 量化 + 位打包能省 40%–60%；
- 消息可嵌套（`SV_CLIENT` 内再套一段原始消息流），需要长度前缀而不是固定 struct；
- 便于做长度校验与越界保护（`ucharbuf` / `msgsizelookup` / `p.overread()`）。

---

## 5. 时序链条

### 5.1 启动

```
main() (client/main.cpp)                     dedicated server main (server.cpp:5020)
 ├ SDL_Init(TIMER|VIDEO)                      ├ enet_initialize()
 ├ enet_initialize()                          ├ initserver(true)
 ├ localconnect() → initserver(false)          │   ├ serverparameters.load()
 └ for(;;)                                     │   ├ enet_host_create(&addr, maxclients+1, 3, 0, uprate)
     ├ checkinput()                            │   └ 后台线程：readmapsthread / demoworkerthread / deferred auth
     ├ updateworld() → physics … gets2c … c2sinfo
     ├ serverslice(0)                          └ for(;;) serverslice(5)
     └ gl_drawframe()                              ├ gamemillis += diff
                                                   ├ processevents / checkitemspawns / votec
                                                   ├ enet_host_check_events / service
                                                   └ sendworldstate()
```

单机时 `serverslice(0)` 跑同一套服务器逻辑，只是网络部分退化为函数调用（见 §3.8）。

### 5.2 连接握手

```
客户端                                                   服务器
  │                                                        │
  │── CONNECT (ACK, ch=0xFF, connectID, mtu=1400,           │
  │            windowSize=32768, channelCount=3) ─────────▶│ enet_protocol_handle_connect
  │                                                        │ peer.state = ACKNOWLEDGING_CONNECT
  │◀──────────────── VERIFY_CONNECT (ACK) ─────────────────│
  │  peer.state = ACKNOWLEDGING_CONNECT                     │
  │── ACK ────────────────────────────────────────────────▶│ ENET_EVENT_TYPE_CONNECT
  │  ENET_EVENT_TYPE_CONNECT                               │ addclient(); c.peer->data = cn
  │                                                        │ sendservinfo(c)
  │◀───────────── SV_SERVINFO (ch1, reliable) ─────────────│ 含 cn / 协议版本 / salt / 公钥 / 时钟
  │                                                        │
  │── SV_SERVINFO_RESPONSE (ch1, ed25519 签名) ───────────▶│ process(): !isauthed 只放行这两条
  │                                                        │ servinfoauth → 后台线程验签
  │◀───────────── SV_SERVINFO_CONTD (ch1) ─────────────────│ polldeferredprocessing()
  │  player1->clientnum = cn; sendintro()                  │
  │                                                        │
  │── SV_CONNECT (ch1, reliable: 版本/build/名字/          │ process(): 封禁/白名单/密码/
  │               pwdhash/lang/role/皮肤/FOV) ────────────▶│   maxclients/private → isauthed
  │                                                        │ sendwelcome(cl) + sendinitclient(*)
  │◀── SV_WELCOME + SV_MAPCHANGE + SV_TIMEUP + SV_ITEMLIST  │
  │    + SV_RESUME + SV_INITCLIENT + SV_SERVERMODE + MOTD ─│
  │                                                        │
  │  (本地没有地图)                                         │
  │── SV_RECVMAP (ch2, reliable) ─────────────────────────▶│ sendmap() → SV_RECVMAP (ch2)
  │◀──────────── 地图（ENet 自动切成 ~48 片）───────────────│
  │  writemap() → changemapserv()                          │
```

关键顺序保证：

1. ENet 的 `CONNECT` 事件先于任何业务消息产生，所以 `curpeer` 在 `SV_SERVINFO` 到达前一定就绪；
2. 验签在后台线程，结果通过 `dropbox` 回主线程，主线程不阻塞（`server.cpp:3053-3131`）；
3. 未认证时 **channel 0 直接丢弃**，防止未认证客户端注入位置；
4. `SV_SERVINFO` 里带 `salt`/`serverclock`/公钥，客户端据此生成 `SERVINFOCHALLENGE` 并对服务器签名做验证（`clients2c.cpp:282-393`）。

### 5.3 稳态：25 Hz 世界态 + 250 ms PING

```
时间(ms)   客户端                                        服务器
  0        updateworld()
           ├ gets2c()：抽干事件 → parsepositions / parsemessages
           ├ moveotherplayers()：对别人做 75ms 插值 + 物理外推
           ├ movelocalplayer()
           └ c2sinfo()：距上次 ≥40ms → 发 SV_POSC (ch0)
                        有攒消息或距上次 >250ms → 发 ch1（含 SV_PING）
                        enet_host_flush()
  5                                                      serverslice(5)
                                                          ├ 收包 → process() → cl->position / cl->messages
                                                          ├ sendf() 立即回包（SV_PONG/SV_SPAWN/…）
  40       （下一帧，位置包继续 25 Hz）                    └ sendworldstate()：聚合 → ch0/ch1
                                                            enet_host_flush()
  250      下一次 SV_PING
```

两条独立节拍（客户端 40 ms 发送门限、服务器 40 ms 广播门限）不要求同步；最坏情况下单个位置包经历“客户端等待 + 网络 + 服务器等待 + 网络”约 80–120 ms，接收端再用 75 ms 插值掩盖。

### 5.4 一个位置包的生命周期

```
t=0ms      客户端 A 采样输入 → 量化成 ~10 字节 SV_POSC（ch0）
t=0ms      enet_peer_send(ch0) → SEND_UNRELIABLE(seq=N) → flush 成 UDP 包
t≈RTT/2    服务器 recvfrom → handle_send_unreliable（旧 seq 丢弃）→ RECEIVE 事件
           process(): 校验 cn==sender / isonrightmap / 生命序号奇偶 / usefactor / 无剩余字节
                      → cl->position 追加原始字节（含 SV_POSC token）
t=下一 40ms 边界  sendworldstate(): 所有 pending 位置拼成 [A][B][C]，尾部双写
                     每个客户端收到“除自己外”的连续切片（NO_ALLOCATE 零拷贝）
t+RTT      客户端 B: parsepositions() → 更新 d->o/d->yaw/d->pitch
                     → 若位移 < smoothdist(8)：存 deltapos，smoothmillis=now
t..+75ms   moveotherplayers() 每帧：newpos + deltapos*(1-Δ/75)，并做物理外推
```

插值实现（`clients2c.cpp:206-223` + `clientgame.cpp:539-560`）：

```cpp
// 收到包：记录“旧位置→新位置”的差值，先把玩家放回旧位置
d->newpos = d->o; d->newpos.z -= d->eyeheight;
d->newyaw = d->yaw; d->newpitch = d->pitch;
d->o = oldpos; d->yaw = oldyaw; d->pitch = oldpitch;
(d->deltapos = oldpos).sub(d->newpos);
d->smoothmillis = lastmillis;

// 每帧：物理外推 + 按剩余时间线性收尾
void predictplayer(playerent *d, bool move)
{
    d->o = d->newpos; d->o.z += d->eyeheight;
    d->yaw = d->newyaw; d->pitch = d->newpitch;
    if(move) { moveplayer(d, 1, false); d->newpos = d->o; d->newpos.z -= d->eyeheight; }
    float k = 1.0f - float(lastmillis - d->smoothmillis)/smoothmove;   // smoothmove = 75
    if(k>0) { d->o.add(vec(d->deltapos).mul(k)); d->yaw += d->deltayaw*k; ... }
}
```

超过 1 秒没更新则标记 `CS_LAGGED`（`clientgame.cpp:569-572`），玩家停止移动/半透明，避免“鬼影”。

### 5.5 可靠消息：ACK 与重传

```
t0        SEND_RELIABLE(seq=42) → sentReliableCommands，RTO = RTT + 4·RTTVAR
t0+RTT    接收端回 ACKNOWLEDGE(receivedReliableSequenceNumber=42, receivedSentTime)
          → remove_sent_reliable_command，RTT 做 EWMA，packetThrottle 可能 +2
t0+RTO    若 ACK 丢失：check_timeouts 判定超时 → RTO *= 2 → 重新入 outgoing 队列
          （packetsLost++，用于链路质量统计；通道内其它包不受影响）
t0+...    连续失败：RTO 达到 timeoutLimit(32)× 且最早超时 ≥5s，或总时长 ≥30s
          → ENET_EVENT_TYPE_DISCONNECT(event.data=…) → disc_reason(event.data)
```

因为可靠包在**独立 channel（1/2）**上，ch0 的位置流不会被它的重传阻塞——这就是多通道的真实收益。

### 5.6 地图传输

```
Client A                          Server
  │── SV_RECVMAP (ch2, reliable) ─▶│ 地图可分发 → sendmap()
  │                                │  packetbuf(MAXTRANS + mapsize + cfgsizegz, RELIABLE)
  │                                │  p.put(mapdata, ≤64KB)      ← 一个大 ENet packet
  │                                │  enet_peer_send(ch2) → 切成 ~48 个 fragment
  │◀──── 47 × SEND_FRAGMENT ───────│  每片独立 ACK/重传，窗口受 throttle 限制
  │  重组 → SV_RECVMAP → writemap() / writecfggz()
  │── SV_MAPIDENT (ch1, reliable) ─▶│  校验地图版本一致
```

上限：`MAXMAPSENDSIZE 65536`、`MAXCFGFILESIZE 65536`、`MAXTRANS 5000`（`protocol.h:4,15-16`）；服务器还会校验 `revision`、RO 标记、上传权限与 `incoming_limit`（`server.cpp:3849-3915`）。

### 5.7 demo 下载

demo 文件（`MAXDEMOSENDSIZE 10240001`）用**一个可靠包**发，走 ch2：

```cpp
// source/src/server.cpp:1164-1174
packetbuf p(MAXTRANS + d->len, ENET_PACKET_FLAG_RELIABLE);
putint(p, SV_SENDDEMO);
putint(p, d->sequence);
sendstring(d->mapname, p);
putint(p, d->gmode);
putint(p, d->timeplayed);
putint(p, d->timeremain);
putint(p, d->timestamp);
putint(p, d->len);
p.put(d->data, d->len);
sendpacket(cl->clientnum, 2, p.finalize());
```

10 MB 单包 = 约 7500 个分片，全部在一个通道的可靠窗口里排队；这段代码里也有 `FIXME....` 注释，是已知的“大对象传输不够优雅”的点（见 §7）。

### 5.8 断线

```
Client                               Server
  │── DISCONNECT(data=DISC_BECAUSE) ─▶│
  │   enet_host_flush()               │  ENET_EVENT_TYPE_DISCONNECT
  │   discmillis = now                │  disconnect_client():
  │                                   │    保存比分 → zap → SV_CDIS 广播
  │◀──────── DISCONNECT ACK ──────────│    enet_peer_disconnect(peer, reason)
  │   DISCONNECTED → 清理 player1      │
```

服务端踢人把原因塞进 `disconnect` 的 `data`，客户端用 `disc_reason()` 翻译（`protocol.cpp:645-680`）：

```cpp
// source/src/server.cpp:2825-2828
c.peer->data = (void *)-1;
if(reason>=0) enet_peer_disconnect(c.peer, reason);
clients[n]->zap();
sendf(-1, 1, "rii", SV_CDIS, n);
```

```cpp
// source/src/protocol.cpp:645-651（精简）
const char *disc_reason(int reason)
{
    static const char *prot[] = { "terminated by enet", "end of packet", "client num", "tag type", "duplicate connection", "overflow", "random", "voodoo", "sync", "auth failed" },
        *refused[] = { "connection refused", "due to ban", "due to blacklisting", "wrong password", "server FULL", "server mastermode is \"private\"", "server overloaded" },
        ...
}
```

`DISC_*` 的完整枚举在 `protocol.h:85-90`，分四段：协议错误（0–15）、拒绝连接（16–31）、被移除（32–47）、踢/封（48+）。

---

## 6. 调试与观测

| 手段 | 代码 | 用法 |
| --- | --- | --- |
| 协议调试打印 | `protocoldebug()` / `DEBUGCOND`（`protocol.cpp:5-9`、`server.cpp:3351-3359`） | `_DEBUG` 构建下逐条打印 `messagenames[]` |
| 抓包队列 | `packetqueue`（`packetqueue.cpp`） | 客户端收到的每个 `ENetPacket` 入队，`flushtolog()` 落盘成可读文本 |
| 60 秒带宽统计 | `server.cpp:4618-4633` | 日志输出 send/recv K/s、消息数/字节数 |
| 链路质量 | `linequalitystats()`（`server.cpp:4466+`）、`bandwidthThrottleEpoch` | chokes/loss/RTT 变化 |
| ENet 内部统计 | `ENET_DEBUG` 编译开关（`protocol.c:1623-1630`） | 打印丢包率、RTT、throttle、队列长度 |
| demo 回放 | `readdemo()` | 用记录的原始包复现客户端视角，适合定位“只有联机才出现”的问题 |

`packetqueue` 的核心很小，但很实用——它把包的所有权接过来，避免 `enet_packet_destroy` 与业务读取竞争：

```cpp
// source/src/packetqueue.cpp:15-19
void packetqueue::queue(ENetPacket *p)
{
    if(packets.length() >= packets.maxsize()) enet_packet_destroy(packets.remove());
    packets.add(p);
}
```

---

## 7. 已知限制与风险

| 级别 | 问题 | 位置 | 说明/建议 |
| --- | --- | --- | --- |
| 高 | **客户端权威移动**，服务器不模拟 | `server.cpp:3133-3135`、`3764-3846` | 只能靠 `lifesequence` 奇偶、地图一致性、`cn==sender`、无剩余字节等弱校验；speedhack/teleport 主要靠 ACAC/vita/统计异常兜底。若做竞技向改造，应在服务端做移动模拟 + 客户端回滚 |
| 高 | demo 单包传输 | `server.cpp:1164-1174`（代码内含 `FIXME....`） | 10 MB 单可靠包 = 数千分片全部占一个通道窗口，弱网下会长时间占满带宽；建议分块（每块独立 sequence，客户端确认后续传） |
| 中 | 不可靠流没有应用层序号 | `client.cpp:389-493` | ENet 的 16 位不可靠序号回绕后可能误判“旧包”；极端长局（>65535 包）配合乱序有理论风险，实际 25 Hz 下约 43 分钟回绕一次 |
| 中 | 单线程处理所有收发与逻辑 | `main.cpp:1558-1562`、`server.cpp:4641` | 大包（地图上传）会拉高单帧耗时；已有 `readmapsthread`/`demoworkerthread`/deferred auth 缓解，但网络 IO 本身无异步化 |
| 中 | 无加密 | `crypto.cpp`（ed25519 只做认证/签名） | 流量可被嗅探/篡改（位置包伪造在弱校验下更危险）；可加 DTLS 或应用层 AEAD，或整体换 QUIC |
| 低 | 版本号多处硬编码 | `cube.h:70-76`、`protocol.h:10-13` | 协议/版本升级需同步多处；建议集中到单一 `version.h` |
| 低 | 通道 2 与游戏流量共享同一 socket | 全局 | 大文件传输会与位置流竞争带宽；ENet 的 throttle 只能做粗粒度限制 |

---

## 8. 扩展指南

### 8.1 新增一条网络消息

1. `protocol.h` 的 `SV_*` 枚举**尾部**追加（不要插队，否则与旧客户端错位），必要时更新 `PROTOCOL_VERSION`；
2. `protocol.cpp` 的 `msgsizes[]` 登记固定长度（变长填 0）；
3. 客户端发送：`addmsg(SV_XXX, "ri...", ...)`（`'r'` 表示可靠，`'i'`/`'a'`/`'s'`/`'v'` 见 `client.cpp:317-370`）；
4. 服务端发送：`sendf(cn, chan, "ri...", ...)`（`server.cpp:678-740`）；
5. 服务端接收：`process()` 的 `switch(type)` 加分支；如需转发，用 `QUEUE_MSG`/`QUEUE_BUF` 宏；
6. 客户端接收：`clients2c.cpp` 的 `parsemessages()` 加分支；
7. 双向都做长度/越界校验（`p.remaining()`、`p.overread()`），必要时 `disconnect_client(sender, DISC_EOP)`。

### 8.2 调整 tick

- 只改 `server.cpp:4401` 的 `40` 与 `client.cpp:392` 的 `40` **必须一起改**，否则会出现“发送频率 > 广播频率”的累积延迟；
- 提高 tick 会线性增加带宽与 CPU，注意 `scl.uprate` 与 `packetThrottle` 的相互作用；
- 插值窗口 `smoothmove`（`clientgame.cpp:536`）应 ≥ 2 个 tick，否则会出现“追不上”的抖动。

### 8.3 新增通道

1. `enet_host_create` 的 channel 数改为 4（`client.cpp:90`、`server.cpp:4932` 两处）；
2. `servertoclient()` 加 `case 3`，服务端 `sendpacket(cn, 3, ...)`；
3. 注意 `enet_host_connect(..., channelCount, ...)` 也要同步（`client.cpp:94`），且 `channelCount` 在握手时由服务端 `channelLimit` 上限约束（`protocol.c:293-294`）。

### 8.4 替换传输层

若要换 QUIC/KCP：

- 保留 `ENetPacket` 抽象（`packetbuf`、`ENET_PACKET_FLAG_RELIABLE`、`NO_ALLOCATE`、`referenceCount`/`freeCallback`）作为适配层接口，改动面最小；
- AC 依赖的三件事必须在新传输层实现：**多流/多通道独立序号**、**包级可靠/不可靠**、**零拷贝 buffer 引用计数**；
- `enet_host_service` 的“收 → 处理 → 发”单线程模型要保留，否则 `process()` 里的静态状态会出竞态。

---

## 附录 A：常量表

| 常量 | 值 | 位置 | 含义 |
| --- | --- | --- | --- |
| `PROTOCOL_VERSION` | 1300 | `protocol.h:10` | 协议版本（mod 用负数） |
| `CUBE_DEFAULT_SERVER_PORT` | 28763 | `protocol.h:5` | 默认游戏端口 |
| `CUBE_SERVINFO_PORT` | 28764 | `protocol.h:7` | 查询端口 = 游戏端口 +1 |
| `MAXTRANS` | 5000 | `protocol.h:4` | 单次处理/发送消息上限 |
| `MAXMAPSENDSIZE` | 65536 | `protocol.h:15` | 地图传输上限 |
| `MAXDEMOSENDSIZE` | 10240001 | `protocol.h:17` | demo 传输上限（约 10 MB） |
| `MAXCLIENTS` / `MAXPLAYERS` | 256 / 32 | `protocol.h:1-2` | 连接槽 / 玩家槽 |
| `DMF` / `DVELF` | 16.0 / 4.0 | `protocol.h:77-79` | 位置 / 速度量化因子 |
| `PITCHBITS` / `YAWBITS` / `FLAGBITS` | 8 / 10 / 11 | `protocol.h:81-83` | 位宽 |
| MTU | 1400 | `enet.h:205` | ENet 默认 MTU |
| 可靠窗口 | 16 × 4096，8 free | `enet.h:224-226` | 每通道 |
| 流控窗口 | 32768 B | `protocol.c:348-364` | 由带宽协商 |
| RTO 上限倍数 | 32 | `enet.h:217` | `timeoutLimit` |
| 断线阈值 | 5 s / 30 s | `enet.h:218-219` | min / max |
| ENet ping 间隔 | 500 ms | `enet.h:220` | 自动保活 |
| AC 位置发送 | ≥ 40 ms | `client.cpp:392` | 25 Hz |
| AC 世界态 | 40 ms | `server.cpp:4401` | 25 Hz |
| AC ping | 250 ms | `client.cpp:482` | 业务 RTT |
| 插值窗口 | 75 ms | `clientgame.cpp:536` | `smoothmove` |

## 附录 B：通道路由表

| 消息类 | 代表消息 | 通道 | 可靠性 | 备注 |
| --- | --- | --- | --- | --- |
| 位置 | `SV_POS`、`SV_POSC`…`SV_POSC4` | 0 | 不可靠 | 服务器聚合成一包 |
| 连接/认证 | `SV_SERVINFO`、`SV_SERVINFO_RESPONSE`、`SV_SERVINFO_CONTD`、`SV_CONNECT`、`SV_WELCOME` | 1 | 可靠 | 未认证时仅 `SV_SERVINFO_RESPONSE` / `SV_CONNECT` 被放行 |
| 状态同步 | `SV_MAPCHANGE`、`SV_ITEMLIST`、`SV_RESUME`、`SV_INITCLIENT`、`SV_SPAWNSTATE`、`SV_SETTEAM` | 1 | 可靠 | 进入地图的关键状态 |
| 事件 | `SV_SHOOT`、`SV_EXPLODE`、`SV_DAMAGE`、`SV_DIED`、`SV_SOUND`、`SV_TEXT`、`SV_VOTE*` | 1 | 依消息（多数可靠） | 通过 `SV_CLIENT` 中继的客户端消息按原 flag |
| 测量 | `SV_PING`、`SV_PONG`、`SV_CLIENTPING` | 1 | 不可靠 | 即时回包 |
| 文件 | `SV_SENDMAP`、`SV_RECVMAP`、`SV_SENDDEMO`、`SV_GETDEMO` | 2 | 可靠 | ENet 自动分片 |
| 带外 | `EXT_*`（查询端口） | — | UDP 裸包 | 不进游戏 host（`serverms.cpp`） |

## 附录 C：术语表

| 术语 | 含义 |
| --- | --- |
| host / peer / channel | ENet 的 socket 容器 / 连接 / 独立序号流 |
| 可靠窗口 | 通道内允许“已发未确认”的序号区间（16 × 4096） |
| RTO | Retransmission Timeout，`RTT + 4·RTTVAR`，重传后翻倍 |
| packetThrottle | 0–32 的拥塞窗口比例，按 RTT 变化加减 |
| worldstate | 一次 40 ms tick 内所有客户端位置/消息的聚合缓冲 |
| 中继（relay） | 服务器把客户端消息原样转发给其他客户端，不解释语义 |
| 客户端权威 | 客户端自行模拟移动并上报位置，服务器只校验与转发 |
| `SV_CLIENT` | 中继消息的包装：`SV_CLIENT + cn + len + 原始消息流` |
| 生命序号奇偶位 | `lifesequence & 1`，用于丢弃“上一条命”的迟到位置包 |

## 附录 D：核对命令

```bash
# 通道数 / host 创建
grep -n "enet_host_create" source/src/client.cpp source/src/server.cpp

# 40ms 节拍与 25Hz 门限
grep -n "curtime<40\|totalmillis-lastupdate<40\|lastsend +=" source/src/client.cpp source/src/server.cpp

# 三种投递语义的选择
grep -n "SEND_RELIABLE\|SEND_UNRELIABLE\|ENET_PACKET_FLAG_RELIABLE" source/enet/peer.c | head

# RTO 与超时
grep -n "roundTripTimeout\|timeoutMinimum\|timeoutMaximum" source/enet/protocol.c

# 通道到处理函数的映射
grep -n "case 0: parsepositions\|case 1: parsemessages\|case 2: receivefile" source/src/clients2c.cpp
```

---

**相关文档**：工程全貌见 [`docs/PROJECT_OUTLINE.md`](PROJECT_OUTLINE.md)（技术栈、目录、构建、模块、玩法数据）；不啃代码的读者建议先看大白话版 [`docs/NETWORK_TRANSPORT_PLAIN.md`](NETWORK_TRANSPORT_PLAIN.md)，本文只覆盖“字节如何从 A 的键盘走到 B 的屏幕”。
