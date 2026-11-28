# CMC 极限速记（背诵版）

> 📌 来源：[Claude 分享](https://claude.ai/share/ca047529-3e64-4fbc-ad8b-1d247c55a0da) · 2026-10-27
> CMC 极限核心结论速查：等价无穷小、x³ 系数表、Maclaurin 展开、幂指函数、数列极限、递推渐近、均值与比值。
> 配套实战讲解见 [[CMC极限实战专题]]。

---

## 1. x→0 等价无穷小（一阶）

$\sin x,\ \tan x,\ \arcsin x,\ \arctan x,\ \ln(1+x),\ e^x-1 \sim x$
$a^x-1\sim x\ln a$, $(1+x)^\alpha-1\sim\alpha x$, $1-\cos x\sim \frac{x^2}{2}$

## 2. 二级结论：x³ 系数表

| 函数 | $\sin x$ | $\tan x$ | $\arcsin x$ | $\arctan x$ |
|---|---|---|---|---|
| $x^3$ 项系数 | $-\frac16$ | $+\frac13$ | $+\frac16$ | $-\frac13$ |

任意两个相减 = 系数差 × $x^3$。例如:
- $x-\sin x\sim\frac{x^3}{6}$, $\tan x-x\sim\frac{x^3}{3}$
- $\tan x-\sin x\sim\frac{x^3}{2}$, $\arcsin x-\arctan x\sim\frac{x^3}{2}$
- $\arcsin x-\sin x\sim\frac{x^3}{3}$, $\tan x-\arcsin x\sim\frac{x^3}{6}$

其他二阶:
- $x-\ln(1+x)\sim\frac{x^2}{2}$
- $e^x-1-x\sim\frac{x^2}{2}$
- $\cos x-1+\frac{x^2}{2}\sim\frac{x^4}{24}$
- $x^x-1\sim x\ln x$

## 3. Maclaurin 展开

- $e^x=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\cdots$
- $\sin x=x-\frac{x^3}{6}+\frac{x^5}{120}$, $\cos x=1-\frac{x^2}{2}+\frac{x^4}{24}$
- $\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}$
- $\tan x=x+\frac{x^3}{3}+\frac{2x^5}{15}$
- $\arctan x=x-\frac{x^3}{3}+\frac{x^5}{5}$
- $\arcsin x=x+\frac{x^3}{6}+\frac{3x^5}{40}$
- $(1+x)^\alpha=1+\alpha x+\frac{\alpha(\alpha-1)}{2}x^2+\cdots$

**原则**: 加减法中不能直接替换等价无穷小，应展开到分子分母同阶。

## 4. 幂指函数 / $1^\infty$

- $\lim u^v=e^{\lim v(u-1)}$（$u\to1,\ v\to\infty$）
- $(\frac{\sin x}{x})^{1/x^2}\to e^{-1/6}$, $(\frac{\tan x}{x})^{1/x^2}\to e^{1/3}$
- $(\cos x)^{1/x^2}\to e^{-1/2}$, $(\frac{\arcsin x}{x})^{1/x^2}\to e^{1/6}$
- $\lim_{x\to0}\frac{(1+x)^{1/x}-e}{x}=-\frac e2$
- $\left(\frac{a^x+b^x}{2}\right)^{1/x}\to\sqrt{ab}$ ($x\to0$)，n 项同理得几何平均 $(a_1\cdots a_n)^{1/n}$
- $\left(\frac{\sum a_i^{1/x}}{n}\right)^{nx}\to\prod a_i$ ($x\to\infty$)
- $\lim(a_1^n+\cdots+a_m^n)^{1/n}=\max a_i$（$a_i>0$）

## 5. 数列常用极限

- $\sqrt[n]{n}\to1$, $\sqrt[n]{a}\to1$, $n(a^{1/n}-1)\to\ln a$
- $\sqrt[n]{n!}/n\to\frac1e$, Stirling: $n!\sim\sqrt{2\pi n}(n/e)^n$
- 调和级数: $1+\frac12+\cdots+\frac1n=\ln n+\gamma+o(1)$
- 不等式: $\frac{1}{n+1}<\ln(1+\frac1n)<\frac1n$, $\frac{x}{1+x}<\ln(1+x)<x$ ($x>0$)
- $(1+\frac1n)^n\uparrow e$, $(1+\frac1n)^{n+1}\downarrow e$
- 增长阶: $\ln^a n\ll n^b\ll c^n\ll n!\ll n^n$

## 6. 递推数列渐近（高频）

若 $x_{n+1}=x_n-a\,x_n^{p+1}+o(x_n^{p+1})$，$x_n\to0$，则
$$x_n\sim\left(\frac{1}{apn}\right)^{1/p}$$

- $x_{n+1}=\sin x_n$: $a=\frac16,p=2\Rightarrow x_n\sim\sqrt{3/n}$
- $x_{n+1}=\ln(1+x_n)$: $a=\frac12,p=1\Rightarrow nx_n\to2$
- $x_{n+1}=x_n-x_n^2$: $nx_n\to1$

## 7. 均值与比值

- Cauchy: $a_n\to a\Rightarrow\frac{a_1+\cdots+a_n}{n}\to a$，且（$a_n>0$）$\sqrt[n]{a_1\cdots a_n}\to a$
- 比值: $\frac{a_{n+1}}{a_n}\to l\Rightarrow\sqrt[n]{a_n}\to l$
- Stolz: $\lim\frac{a_n}{b_n}=\lim\frac{a_{n+1}-a_n}{b_{n+1}-b_n}$（$b_n$ 严格单调趋于 ∞，或 $b_n\downarrow0$ 且 $a_n\to0$）
- 积分和式: $\lim\frac1n\sum f(\frac kn)=\int_0^1f$

## 8. 易错点

1. 等价无穷小只能在乘除中替换，加减需谨慎。
2. 洛必达要求导数比极限存在或为 ∞，且每步确认 $\frac00$ 或 $\frac\infty\infty$。
3. 递推 $\sin$ 型要先证单调有界，再求渐近。
4. Stolz 的前提 $b_n$ 单调发散不能漏。
