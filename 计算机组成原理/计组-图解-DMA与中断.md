# 计组图解 —— DMA 与中断

> 补充 [[计组-第5章-输入输出系统|第5章]] 和 [[计组-第8章-CPU的结构和功能|第8章]] 的图解

---

## 5.29 DMA 接口工作过程

### DMA 传送流程图

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> DMA请求: I/O设备发DREQ
    DMA请求 --> 总线申请: DMA接口发HRQ给CPU
    总线申请 --> 总线响应: CPU发HLDA
    总线响应 --> 传送数据: DMA控制总线
    传送数据 --> 地址递增
    地址递增 --> 计数递减
    计数递减 --> 传送数据: 未传送完
    计数递减 --> 传送完成: 计数=0
    传送完成 --> 发中断: 通知CPU
    发中断 --> 空闲
```

### CPU暂停方式 vs 周期挪用方式

```mermaid
gantt
    title DMA 两种工作方式对比
    dateFormat X
    axisFormat %s

    section CPU暂停方式
    CPU工作 :done, 0, 3
    DMA批量传送 :crit, 3, 7
    CPU恢复 :done, 7, 10

    section 周期挪用方式
    CPU :done, 0, 2
    DMA :crit, 2, 3
    CPU :done, 3, 5
    DMA :crit, 5, 6
    CPU :done, 6, 8
    DMA :crit, 8, 9
    CPU :done, 9, 10
```

**区别**：
- **CPU 暂停**：DMA 期间 CPU 完全停止，批量传送 → 适合大量连续数据
- **周期挪用**：DMA 每次"偷"一个总线周期 → CPU 和 DMA 交替工作，效率更高

---

## 三种 I/O 控制方式对比

```mermaid
sequenceDiagram
    participant CPU
    participant IO as I/O接口
    participant DEV as I/O设备

    Note over CPU,DEV: === 程序查询方式 ===
    CPU->>IO: 读状态寄存器
    IO-->>CPU: 状态字
    Note over CPU: 检查就绪位，未就绪则循环
    CPU->>IO: 读状态(循环...)
    CPU->>IO: 传送数据

    Note over CPU,DEV: === 程序中断方式 ===
    CPU->>DEV: 启动设备
    Note over CPU: CPU继续执行其他任务
    DEV-->>IO: 设备就绪
    IO-->>CPU: 中断请求 INTR
    CPU->>IO: 中断响应 INTA
    CPU->>IO: 传送数据

    Note over CPU,DEV: === DMA方式 ===
    CPU->>IO: 设置DMA参数(地址、计数)
    Note over CPU: CPU继续工作
    DEV-->>IO: DMA请求 DREQ
    IO-->>CPU: 总线请求 HRQ
    CPU-->>IO: 总线允许 HLDA
    IO->>DEV: 直接传送(不经过CPU)
```

---

## 6.23 Booth 算法运算器框图

> 实现补码一位乘（Booth 算法）

```mermaid
flowchart TB
    subgraph 运算器
        ACC[累加器 ACC<br/>n+1位]
        MQ[乘商寄存器 MQ<br/>n位 + 附加位]
        X[被乘数寄存器 X<br/>n位]
        ALU[全加器<br/>n+1位]
    end

    subgraph 控制
        CTR[计数器 C<br/>初值=n]
        CU[控制逻辑]
    end

    ACC --> ALU
    X --> ALU
    ALU --> ACC

    ACC -->|右移一位| ACC
    ACC -->|最低位→| MQ
    MQ -->|最高位→| ACC
    MQ -->|最低位 Qn| CU
    MQ -->|附加位 Qn+1| CU

    CU -->|加/减控制| ALU
    CU -->|移位控制| ACC
    CU -->|移位控制| MQ
    CU -->|计数| CTR
    CTR -->|计满n次| CU
```

**Booth 算法规则**：
| Qn | Qn+1 | 操作 |
|---|---|---|
| 0 | 0 | 仅右移 |
| 0 | 1 | +X，右移 |
| 1 | 0 | -X，右移 |
| 1 | 1 | 仅右移 |

---

## 8.27 中断轨迹图（5次中断请求）

> 3 个中断源 1→2→3 降序优先级，处理时间均为 τ

```
时间:    0     τ    2τ    3τ    4τ    5τ    6τ    7τ    8τ
         |-----|-----|-----|-----|-----|-----|-----|-----|
主程序    ██████                             ██████████████
1级服务           ██████████████████████████
2级服务                  ██████████████████
3级服务                         ██████████████

请求:       ①            ②     ③                 ①     ②
```

```mermaid
gantt
    title 中断轨迹 (8.27) - 5次中断请求
    dateFormat X
    axisFormat %s

    section 主程序
    主程序 :done, 0, 1
    主程序 :done, 7, 9

    section 1级(最高)
    1级ISR :crit, 1, 7

    section 2级
    2级ISR :active, 2, 6

    section 3级(最低)
    3级ISR :active, 3, 5
```

---

## 8.28 中断轨迹（改处理次序为 4→1→3→2）

```mermaid
gantt
    title 中断轨迹 (8.28) - 处理次序 4→1→3→2
    dateFormat X
    axisFormat %s

    section 主程序
    主程序 :done, 0, 20
    主程序 :done, 80, 100

    section 4号(最高处理)
    4号ISR :crit, 20, 40

    section 1号
    1号ISR :active, 20, 40
    1号ISR :active, 60, 80

    section 3号
    3号ISR :active, 40, 60
    3号ISR :active, 60, 80

    section 2号(最低处理)
    2号ISR :active, 60, 80
```
