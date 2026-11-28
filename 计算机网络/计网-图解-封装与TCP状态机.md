# 计网图解 — 封装、握手与状态机

> 用途：把"看不见的过程"画成图，配合正文理解
> 说明：下文 mermaid 图在 Obsidian 中可直接渲染；若你的主题不支持，可切到阅读模式查看

---

## 1. 封装与解封装

```mermaid
flowchart TD
    A["应用进程数据"] --> B["应用层报文<br/>＋应用首部（HTTP/DNS…）"]
    B --> C["报文段 / 用户数据报<br/>＋TCP 20B 或 UDP 8B"]
    C --> D["IP 分组<br/>＋IP 20B"]
    D --> E["帧<br/>＋帧首 14B ＋FCS 4B"]
    E --> F["比特流<br/>编码/调制后上链路"]
```

接收端**反向**逐层剥首部：链路层看"类型"→ 网络层看"协议"→ 运输层看"端口"→ 应用层看"应用协议"。

---

## 2. TCP 三次握手

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant S as 服务器
    Note over S: LISTEN（监听）
    C->>S: SYN=1, seq=x
    Note over C: SYN_SENT
    S->>C: SYN=1, ACK=1, seq=y, ack=x+1
    Note over S: SYN_RCVD
    C->>S: ACK=1, seq=x+1, ack=y+1
    Note over C,S: ESTABLISHED（可传数据）
```

**三个要点**：① SYN 占一个序号；② 前两次不携带数据；③ 第三次可带数据。**为什么三次**：防失效连接请求 + 双向确认初始序号。

---

## 3. TCP 四次挥手

```mermaid
sequenceDiagram
    autonumber
    participant C as 主动关闭方
    participant S as 被动关闭方
    C->>S: FIN=1, seq=u
    Note over C: FIN_WAIT_1
    S->>C: ACK=1, ack=u+1
    Note over S: CLOSE_WAIT（半关闭，仍可发数据）
    Note over C: FIN_WAIT_2
    S->>C: FIN=1, ACK=1, seq=w, ack=u+1
    Note over S: LAST_ACK
    C->>S: ACK=1, ack=w+1
    Note over C: TIME_WAIT（等 2MSL）
```

**TIME_WAIT 的 two reasons**：① 最后一个 ACK 丢了能重发；② 让旧连接的残留报文消失。

---

## 4. TCP 有限状态机（简化）

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: 被动打开
    CLOSED --> SYN_SENT: 主动打开/发SYN
    LISTEN --> SYN_RCVD: 收SYN/发SYN+ACK
    SYN_SENT --> ESTABLISHED: 收SYN+ACK/发ACK
    SYN_RCVD --> ESTABLISHED: 收ACK
    ESTABLISHED --> FIN_WAIT_1: 发FIN
    ESTABLISHED --> CLOSE_WAIT: 收FIN/发ACK
    FIN_WAIT_1 --> FIN_WAIT_2: 收ACK
    FIN_WAIT_1 --> TIME_WAIT: 收FIN+ACK
    FIN_WAIT_2 --> TIME_WAIT: 收FIN
    CLOSE_WAIT --> LAST_ACK: 应用关闭/发FIN
    LAST_ACK --> CLOSED: 收ACK
    TIME_WAIT --> CLOSED: 超时2MSL
```

**排障速记**：`TIME_WAIT` 多 → 短连接太多；`CLOSE_WAIT` 多 → 应用忘了 `close()`；`SYN_RCVD` 多 → SYN Flood。

---

## 5. 拥塞窗口变化（慢开始 + 拥塞避免）

```
cwnd
 24 ┤                                      ╱
 20 ┤                                ╱────
 16 ┤                          ╱────          ← ssthresh
 12 ┤                    ╱────
  8 ┤              ╱────
  4 ┤        ╱────
  2 ┤     ╱
  1 ┤  ╱
    └──┬───┬───┬───┬───┬───┬───┬───→ RTT
       1   2   3   4   5   6   7
       └─ 指数（慢开始）─┘└─ 线性（拥塞避免）─┘
```

- **超时**：ssthresh = cwnd/2，cwnd = 1（重新慢开始）
- **3 个重复 ACK**：ssthresh = cwnd/2，cwnd = ssthresh（快恢复，不回 1）

---

## 6. ARP 跨网段解析（A → R1 → R2 → B）

```mermaid
sequenceDiagram
    participant A as 主机A
    participant R1 as 路由器R1
    participant R2 as 路由器R2
    participant B as 主机B
    A->>R1: ARP请求（广播）：网关IP对应的MAC是谁？
    R1->>A: ARP响应（单播）：我的MAC
    A->>R1: 数据帧（源A/目的R1）
    R1->>R2: ARP请求（广播）：下一跳IP的MAC？
    R2->>R1: ARP响应
    R1->>R2: 数据帧（源R1/目的R2）
    R2->>B: ARP请求（广播）：B的IP对应MAC？
    B->>R2: ARP响应
    R2->>B: 数据帧（源R2/目的B）
```

**一路变化**：IP 首部（A→B）**始终不变**；MAC 帧头**换了 3 次**；ARP 共 **3 次**。

---

## 7. NAT（NAPT）转换

```mermaid
flowchart LR
    A["内网 192.168.1.10:1234"] --> N["NAT 路由器<br/>改写源为 202.1.1.1:5001"]
    B["内网 192.168.1.11:1234"] --> N
    N --> I["Internet<br/>目的 8.8.8.8:53"]
    I --> N
    N -->|"按转换表反查"| A
    N --> B
```

- 出方向：改**源 IP + 源端口**，记表
- 入方向：按表改**目的 IP + 目的端口**
- 副作用：外网**不能主动连内网**（除非端口映射）、破坏端到端透明

---

## 8. CSMA/CD 时间轴（争用期 2τ）

```
A 发送 ─────────────────────────────► 发完（T0）
        │                            │
        │ τ 后到达最远 B              │
        │        B 开始发送 ─────►     │
        │        碰撞 ──► 干扰信号返回 │
        └────── 2τ（争用期）──────────┘

若 T0 ≥ 2τ，则发送方在发完前必定能检测到碰撞 → 最短帧 = 2τ × 数据率
10 Mb/s 以太网：2τ = 51.2 μs → 最短帧 512 bit = 64 B
```

---

## 9. 802.11 四地址（STA → AP → 服务器）

```mermaid
flowchart LR
    S["手机 STA<br/>MAC=S"] -->|"802.11 帧<br/>ToDS=1<br/>地址1=A 地址2=S 地址3=D"| AP["AP<br/>BSSID=A"]
    AP -->|"以太网帧<br/>源=S 目的=D"| SW["交换机/路由器"]
    SW --> D["服务器<br/>MAC=D"]
```

**记忆法**：地址1 = 这一跳的**接收者**；地址2 = 这一跳的**发送者**；地址3 = 跨 DS 时的**最终目的/最初源**。

---

## 10. 移动 IP 的三角路由

```mermaid
flowchart LR
    C["通信对端"] -->|"① 发往归属地址"| HA["归属代理"]
    HA -->|"② 隧道封装"| FA["外地代理 / 转交地址"]
    FA --> M["移动主机"]
    M -->|"③ 直接回复（不绕道）"| C
```

去程绕道、回程直连 → 路径不对称（**三角路由**），可用"路由优化"让对端缓存绑定后直发。

---

> **创建日期**：2026-11-27
> **来源**：谢希仁《计算机网络》第8版 各章原理绘制
