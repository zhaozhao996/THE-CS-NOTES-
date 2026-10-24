# 计组图解 —— 存储器与Cache

> 补充 [[计组-第4章-存储器|第4章]] 的图解

---

## 4.3 存储器的层次结构

```mermaid
graph TB
    subgraph 速度更快
        REG[CPU 寄存器<br/>ns级, <1KB]
        CACHE[Cache SRAM<br/>几ns, 几百KB~几MB]
        MEM[主存 DRAM<br/>几十ns, GB级]
        DISK[辅助存储器 硬盘/SSD<br/>ms级, TB级]
        TAPE[离线存储 磁带/光盘<br/>秒级, 无限]
    end

    REG --- CACHE
    CACHE --- MEM
    MEM --- DISK
    DISK --- TAPE

    CACHE -.->|硬件管理| MEM
    MEM -.->|OS虚拟存储管理| DISK
```

---

## 4.22 多体并行存储器（8体低位交叉）

```mermaid
flowchart TB
    CPU[CPU<br/>地址线 A0~A15]
    
    subgraph 地址分割
        ABH[A0~A2<br/>3位→体号]
        ABL[A3~A15<br/>13位→体内地址]
    end

    CPU --> ABH
    CPU --> ABL

    subgraph 译码器
        DEC[3-8译码器<br/>74138]
    end

    ABH --> DEC

    subgraph 存储体
        M0[体0<br/>8KB]
        M1[体1<br/>8KB]
        M2[体2<br/>8KB]
        M3[体3<br/>8KB]
        M4[体4<br/>8KB]
        M5[体5<br/>8KB]
        M6[体6<br/>8KB]
        M7[体7<br/>8KB]
    end

    DEC -->|CS0| M0
    DEC -->|CS1| M1
    DEC -->|CS2| M2
    DEC -->|CS3| M3
    DEC -->|CS4| M4
    DEC -->|CS5| M5
    DEC -->|CS6| M6
    DEC -->|CS7| M7

    ABL --> M0
    ABL --> M1
    ABL --> M2
    ABL --> M3
    ABL --> M4
    ABL --> M5
    ABL --> M6
    ABL --> M7
```

### 低位交叉编址时序

```mermaid
gantt
    title 8体低位交叉流水访问时序
    dateFormat X
    axisFormat %s

    section 体0
    启动访问 :crit, 0, 1
    数据就绪 :1, 8

    section 体1
    启动访问 :crit, 1, 2
    数据就绪 :2, 9

    section 体2
    启动访问 :crit, 2, 3
    数据就绪 :3, 10

    section 体3
    启动访问 :crit, 3, 4
    数据就绪 :4, 11

    section 体4
    启动访问 :crit, 4, 5
    数据就绪 :5, 12

    section 体5
    启动访问 :crit, 5, 6
    数据就绪 :6, 13

    section 体6
    启动访问 :crit, 6, 7
    数据就绪 :7, 14

    section 体7
    启动访问 :crit, 7, 8
    数据就绪 :8, 15
```

> 每隔 T/8 启动一个体，连续访问时等效带宽提高 8 倍！

---

## 4.28 Cache-主存地址映射

### 直接映射

```mermaid
flowchart LR
    subgraph 主存地址格式
        TAG[标记 7位] --- LINE[Cache行号 9位] --- OFF[块内偏移 2位]
    end

    subgraph Cache结构
        DIR[目录表<br/>标记比较]
        RAM[数据RAM<br/>512行×4字]
    end

    LINE -->|索引| DIR
    TAG -->|比较| DIR
    DIR -->|命中?| RAM
    LINE --> RAM
```

### 四路组相联映射

```mermaid
flowchart LR
    subgraph 主存地址格式
        TAG2[标记 9位] --- SET[组号 7位] --- OFF2[块内偏移 2位]
    end

    subgraph Cache结构128组×4路
        S0[组0: 路0 路1 路2 路3]
        S1[组1: 路0 路1 路2 路3]
        S127[组127: 路0 路1 路2 路3]
    end

    SET -->|组索引| S0
    SET --> S1
    SET --> S127
    TAG2 -->|与4路同时比较| S0
```

### 三种映射方式对比

```mermaid
graph TD
    subgraph 全相联
        A1[主存任意块→Cache任意行]
        A2[利用率最高]
        A3[比较电路最复杂]
    end

    subgraph 直接映射
        B1[主存块j→Cache行 j mod N]
        B2[电路最简单]
        B3[冲突概率最高]
    end

    subgraph 组相联
        C1[主存块→同组内任意行]
        C2[折中方案]
        C3[最常用 4/8路]
    end
```

---

## DRAM 刷新方式对比

```mermaid
gantt
    title 三种刷新方式对比 (2ms周期)
    dateFormat X
    axisFormat %s

    section 集中刷新
    正常读写 :done, 0, 1944
    集中刷新(死区) :crit, 1944, 2000

    section 分散刷新
    读写+刷新 :done, 0, 2000

    section 异步刷新
    读写 :done, 0, 8
    刷新一行 :crit, 8, 9
    读写 :done, 9, 16
    刷新一行 :crit, 16, 17
    读写 :done, 17, 24
    刷新一行 :crit, 24, 25
```
