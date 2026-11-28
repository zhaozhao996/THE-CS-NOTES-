# CMC 极限实战专题

> 📌 来源：[Claude 分享](https://claude.ai/share/ca047529-3e64-4fbc-ad8b-1d247c55a0da) · 2026-10-27
> 交互式练习实录：四个专题的实战讲解 + 批改记录，保留当时的错误答案与纠错，比单纯背公式更有用。
> 基础公式见 [[CMC极限速记（背诵版）]]。

---

## 专题一：幂指函数（$1^\infty$）实战

**练习 1**：$\displaystyle\lim_{x\to0}\left[\frac{(1+x)^{1/x}}{e}\right]^{1/x}$

- 我的答案：$-1/2$ ❌ → 正确答案 $e^{-1/2}$
- 错因：$-1/2$ 是取对数后的极限，最后漏了还原 $L=e^{\ln L}$
- 要点：$1^\infty$ 型取对数后求出的是 $\ln L$，**最后一定要还原成 $e$**

**练习 2**：$\displaystyle\lim_{x\to0}\left(\frac{\sin x}{x}\right)^{\frac{1}{1-\cos x}}$（不会，重点讲解）

1. 判型：$1^\infty$
2. 取对数 → $\frac00$ 型，分母 $\sim x^2/2$，**分子展开到 $x^2$ 阶**（这就是"配平"）
3. 内层 $\frac{\sin x}{x}=1-\frac{x^2}{6}+o(x^2)$；外层 $u=-\frac{x^2}{6}+o(x^2)\to0$，$\ln(1+u)\sim u$（安全：$u$ 已是 $x^2$ 阶，二阶项是 $x^4$ 阶不影响）
4. $\ln L=-\frac13\Rightarrow L=e^{-1/3}$
- 快捷法：$u\to1,\ v\to\infty$ 时 $u^v\to e^{\lim v(u-1)}$，一步出结果
- 卡点自查：展开到几阶→看分母的阶；$\ln$ 里面→先化 $\ln(1+u)$；忘还原→少乘 $e$

**练习 3**：$\displaystyle\lim_{x\to0}\left(\frac{\tan x}{x}\right)^{\frac{1}{1-\cos x}}$

- 我的答案：$e^{-1/3}$ ❌（套用了上一题）→ 正确答案 $e^{2/3}$
- 错因：$\sin x/x$ 的 $x^2$ 系数是 $-\frac16$，$\tan x/x$ 是 $+\frac13$，**每次都要重新查系数**
- 对照记忆（分母都是 $1-\cos x\sim\frac{x^2}{2}$）：

| 底数 | $x^2$ 系数 | 极限 |
|---|---|---|
| $\frac{\sin x}{x}$ | $-\frac16$ | $e^{-1/3}$ |
| $\frac{\tan x}{x}$ | $+\frac13$ | $e^{2/3}$ |
| $\frac{\arcsin x}{x}$ | $+\frac16$ | $e^{1/3}$ |

**练习 4**：$\displaystyle\lim_{x\to0}\left(\frac{\arctan x}{x}\right)^{\frac{1}{1-\cos x}}$

- 我的答案：$0$ ❌ → 正确答案 $e^{-2/3}$
- **规律**：底数是 $1+c\,x^2$ 时，分母 $1-\cos x\sim\frac{x^2}{2}$，极限恒为 $e^{2c}$

| 底数 | $c$ | 极限 |
|---|---|---|
| $\frac{\sin x}{x}$ | $-\frac16$ | $e^{-1/3}$ |
| $\frac{\tan x}{x}$ | $+\frac13$ | $e^{2/3}$ |
| $\frac{\arcsin x}{x}$ | $+\frac16$ | $e^{1/3}$ |
| $\frac{\arctan x}{x}$ | $-\frac13$ | $e^{-2/3}$ |

---

## 专题二：Stolz 定理

**两种形式**

- $\frac\infty\infty$ 型：$b_n$ 严格单增且 $b_n\to+\infty$，若 $\lim\frac{a_{n+1}-a_n}{b_{n+1}-b_n}=l$（有限或 $\pm\infty$），则 $\lim\frac{a_n}{b_n}=l$
- $\frac00$ 型：$a_n\to0$，$b_n$ 严格单减且 $b_n\to0$，其余同上
- $a_n$ 本身不需要单调，也不需要趋于 ∞

**证明思路**：对 $n>N$ 有 $|\Delta a_k-l\,\Delta b_k|<\varepsilon\,\Delta b_k$，求和裂项相消，除以 $b_n$ 后常数项被压成 0。直观上 $\frac{a_n}{b_n}$ 是各步增量比的加权平均——离散版洛必达。

**使用信号**

| 信号 | 取法 |
|---|---|
| 分子是求和 $\sum_{k\le n}$，分母是 $n^\alpha,\ n\ln n$ 等 | $a_n=$ 和，$b_n=$ 分母 |
| 要证 $x_n\to l\Rightarrow\frac{x_1+\cdots+x_n}{n}\to l$ | $b_n=n$（Cesàro 是特例） |
| 递推 $x_{n+1}=f(x_n)$，$x_n\to0$，求 $x_n$ 的阶 | $a_n=x_n^{-p},\ b_n=n$ |

**例 1**：$\lim\frac{\ln n!}{n\ln n}=1$（分母差分拆出 $\ln(n+1)+n\ln(1+\frac1n)$，常数 1 被 $\ln(n+1)\to\infty$ 吞掉；与 Stirling 一致）

**例 2**：$\lim\frac{1^p+2^p+\cdots+n^p}{n^{p+1}}=\frac1{p+1}\ (p>0)$

**例 3**：$x_{n+1}=\sin x_n$，$\lim n\,x_n^2=3$。先证单调有界收敛到 0；取 $a_n=\frac1{x_n^2}$，差分 $\frac{x^2-\sin^2x}{x^2\sin^2x}\to\frac13$，故 $\frac1{nx_n^2}\to\frac13$

**套路**：递推型一律取 $a_n=x_n^{-p}$（$p$ = 首个非零修正项的阶），差分后用 Taylor 配平。

**练习**：$x_1>0,\ x_{n+1}=\ln(1+x_n)$，求 $\lim n\,x_n$

- 我的答案：$1$ ❌ → 正确答案 $2$
- 错因：和 $x_{n+1}=x_n-x_n^2$（答案 $nx_n\to1$）混了。修正项系数不同：$\ln(1+x)$ 的 $a=\frac12$，$x-x^2$ 的 $a=1$

**通用结论**：$x_{n+1}=x_n-a\,x_n^{p+1}+o(x_n^{p+1})$ 时取 $a_n=x_n^{-p}$，差分 $\to ap$，$x_n\sim\left(\frac1{apn}\right)^{1/p}$

| 递推 | $a$ | $p$ | 结果 |
|---|---|---|---|
| $\ln(1+x_n)$ | $\frac12$ | 1 | $nx_n\to2$ |
| $x_n-x_n^2$ | 1 | 1 | $nx_n\to1$ |
| $\sin x_n$ | $\frac16$ | 2 | $nx_n^2\to3$ |

**易错点**

1. $b_n$ 必须严格单调且趋于 ∞，漏验证扣分
2. Stolz 是充分条件不是必要条件：差分之比振荡时（如 $a_n=n+(-1)^n$）不能判发散，换夹逼/积分和式
3. $\frac00$ 型要求 $a_n\to0$
4. 差分的分母要提公因子用 $(1+\frac1n)^\alpha-1\sim\frac\alpha n$ 化简，不要硬算

---

## 专题三：∞−∞ 与 Taylor 配平

**本质**：$\infty-\infty$ 是主导项相互抵消，真正的极限藏在次主导项里。做法：①化单一分式（$\frac00$ 型）②Taylor 把分子展开到能看到首个不抵消项的阶。

**配平原则**：分母乘除结构→等价无穷小取主项 $D\sim cx^m$；分子加减结构→展开到 $x^m$；极限 = 分子 $x^m$ 系数 ÷ $c$。**分母几阶，分子就展开到几阶**——少了误判为 0，多了只是浪费。

**化型四招**

| 招式 | 适用 | 做法 |
|---|---|---|
| 通分 | $\frac1f-\frac1g$ | $\frac{g-f}{fg}$ |
| 有理化 / 提公因子 | 根式差 | $\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B}$；或提 $x$ 后用 $(1+t)^\alpha-1\sim\alpha t$ |
| 倒代换 | $x\to\infty$ | $t=\frac1x\to0$，转成 0 点 Taylor |
| 指数提取 | $e^f-e^g$ | $e^g\left(e^{f-g}-1\right)\sim e^g(f-g)$，要求 $f-g\to0$ |

**例题**

- 例 1：$\lim(\frac1{x^2}-\cot^2x)=\frac23$。分母 $\sim x^4$，分子展开到 $x^4$：$\sin^2x=x^2-\frac{x^4}{3}$，$x^2\cos^2x=x^2-x^4$，$x^2$ 项抵消，首个不抵消项在 $x^4$。只展到 $x^2$ 会得 0
- 例 2：$\lim[x-x^2\ln(1+\frac1x)]=\frac12$（倒代换 $t=\frac1x$）
- 例 3：$\lim x[(1+\frac1x)^x-e]=-\frac e2$（提 $e$ 再展开指数）
- 例 4：$\lim x^2(e^{1/x}-e^{1/(x+1)})=1$（指数提取）

**二级结论速记**

| 极限 | 值 |
|---|---|
| $\dfrac1{\sin^2x}-\dfrac1{x^2}$ ($x\to0$) | $\dfrac13$ |
| $\dfrac1{x^2}-\cot^2x$ | $\dfrac23$ |
| $\dfrac1{\ln(1+x)}-\dfrac1x$ | $\dfrac12$ |
| $\dfrac1{e^x-1}-\dfrac1x$ | $-\dfrac12$ |
| $\dfrac1{\sin x}-\dfrac1x$ | $\sim\dfrac x6$（极限 0） |
| $\cot x$ 展开 | $\dfrac1x-\dfrac x3-\dfrac{x^3}{45}$ |
| $\ln\cos x$ 展开 | $-\dfrac{x^2}2-\dfrac{x^4}{12}$（注意 $-\frac{u^2}{2}$ 不能漏） |
| $\sqrt{x^2+x}-x$ ($x\to+\infty$) | $\dfrac12$ |

**练习**：$\displaystyle\lim_{x\to0}\left(\frac1{x^2}-\frac1{x\tan x}\right)$

- 我的答案：$\frac13$ ✅（通分后 $\frac{\tan x-x}{x^2\tan x}\sim\frac{x^3/3}{x^3}$）

**易错点**

1. 加减中禁止直接等价替换（$\frac{\tan x-\sin x}{x^3}$ 替换会得 0，正确 $\frac12$）
2. 分子展开后全抵消或复现 $\frac00$，说明展开少了，升一阶重做
3. 复合展开漏二次项：$\ln(1+u)$ 中 $u$ 是 $x^2$ 阶而分母是 $x^4$ 阶时，$-\frac{u^2}{2}$ 必须保留
4. $x\to\infty$ 不要硬在 ∞ 处展开，先倒代换
5. 洛必达处理 $\infty-\infty$ 要先化分式，求导次数多时 Taylor 更稳

---

## 专题四：积分和式

**原理**：$f$ 在 $[0,1]$ 可积，则 $\lim\frac1n\sum_{k=1}^nf(\frac kn)=\int_0^1f(x)dx$。一般区间：$\sum_{k=1}^{mn}\frac1nf(\frac kn)\to\int_0^mf$，上限是 $mn$ 则积分上限是 $m$。

**识别三步**：①提 $\frac1n$（分子分母同除 $n$ 的适当次幂）②凑 $\frac kn$（$n$ 只通过 $\frac kn$ 出现）③定积分限（$\frac kn$ 的最小最大值）。

**例题**

- 例 1：$\sum\frac{n}{n^2+k^2}\to\int_0^1\frac{dx}{1+x^2}=\frac\pi4$
- 例 2：$\sum_{k=1}^{2n}\frac1{n+k}\to\int_0^2\frac{dx}{1+x}=\ln3$
- 例 3：$\frac{\sqrt[n]{n!}}{n}$：取对数 → $\frac1n\sum\ln\frac kn\to\int_0^1\ln x\,dx=-1\Rightarrow e^{-1}$
- 例 4：$\sqrt[n]{(1+\frac1n)\cdots(1+\frac nn)}\to\frac4e$

**什么时候不能直接用**：$\sum\frac{n}{n^2+k}$ 中 $\frac{k}{n^2}$ 不是 $\frac kn$ 的函数 → 夹逼：$\frac{n^2}{n^2+n}\le\text{原式}\le\frac{n^2}{n^2+1}$，两边 $\to1$。判断标准：扰动项相对主项是 $O(\frac1n)$ 相对误差时直接夹逼。

**易错点**

1. $\sum_{k=1}^{2n}$ 的积分上限是 2，不是 1
2. $\frac1n$ 因子必须恰好一个，多或少先调整（$\frac kn$ 并进被积函数）
3. 乘积型先取 $\ln$，最后还原 $e$（和 $1^\infty$ 一样的教训）
4. $k$ 与 $n$ 的次数要配平：$\frac{k}{n^2}$ 是 $\frac1n\cdot\frac kn$ 形式，$\frac{1}{n^2+k}$ 不是

---

## 专题五：积分速补

**本质**：积分是求导的逆运算，$\int_a^b f=F(b)-F(a)$。

**必背原函数表**

| $f(x)$ | $F(x)$ |
|---|---|
| $x^p\ (p\ne-1)$ | $\dfrac{x^{p+1}}{p+1}$ |
| $\dfrac1x$ | $\ln\lvert x\rvert$ |
| $e^x$ | $e^x$ |
| $\dfrac1{1+x^2}$ | $\arctan x$ |
| $\dfrac1{\sqrt{1-x^2}}$ | $\arcsin x$ |
| $\sin x,\ \cos x$ | $-\cos x,\ \sin x$ |
| $\ln x$ | $x\ln x-x$ |

**凑微分（换元）**：被积函数里有 $g(x)$ 且乘着 $g'(x)$（差常数倍也行），令 $u=g(x)$。定积分换元时上下限同步换成 $u$ 的值。

- 例 1：$\int_0^1xe^{x^2}dx=\frac12(e-1)$
- 例 2：$\int_0^1\frac{x^2}{1+x^3}dx=\frac13\ln2$
- **口诀**：分子是分母的导数（差常数倍），结果就是 $\ln\lvert\text{分母}\rvert$

**分部积分**（处理 $\ln$ 和 $\arctan$）：$\int u\,dv=uv-\int v\,du$

- 例：$\int_0^1\ln(1+x)dx=2\ln2-1$

**回到练习**：$\displaystyle\lim\sum_{k=1}^n\frac{k}{n^2+k^2}=\int_0^1\frac{x}{1+x^2}dx$

- 我的答案：$\ln2$ ❌ → 正确答案 $\frac12\ln2$
- 错因：漏了换元时的常数 $\frac12$。令 $u=1+x^2$，$du=2x\,dx$，$x\,dx=\frac12du$
- 自检法：对结果求导验证，$\frac{d}{dx}[\frac12\ln(1+x^2)]=\frac{x}{1+x^2}$ ✓

**巩固练习**：$\displaystyle\int_0^1\frac{x}{(1+x^2)^2}dx$（提示：令 $u=1+x^2$，被积函数变 $\frac12u^{-2}$）
