# CMC 积分结论速记（背诵版）

> 📌 来源：[Claude 分享](https://claude.ai/share/03c2206f-9577-40f5-b813-05da31c0d2be) · 2026-10-27
> CMC 竞赛高频积分公式与结论速查：不定积分表、定积分结构性结论、Gamma/Beta、必背具体值、极限与积分。

---

## 一、不定积分（超出基本表的）

| 被积式 | 结果 |
|---|---|
| $\frac{1}{a^2+x^2}$ | $\frac1a\arctan\frac xa$ |
| $\frac{1}{x^2-a^2}$ | $\frac{1}{2a}\ln\left\lvert\frac{x-a}{x+a}\right\rvert$ |
| $\frac{1}{\sqrt{x^2\pm a^2}}$ | $\ln\lvert x+\sqrt{x^2\pm a^2}\rvert$ |
| $\sqrt{a^2-x^2}$ | $\frac x2\sqrt{a^2-x^2}+\frac{a^2}2\arcsin\frac xa$ |
| $\sqrt{x^2\pm a^2}$ | $\frac x2\sqrt{x^2\pm a^2}\pm\frac{a^2}2\ln\lvert x+\sqrt{x^2\pm a^2}\rvert$ |
| $\sec x$ / $\csc x$ | $\ln\lvert\sec x+\tan x\rvert$ / $\ln\lvert\csc x-\cot x\rvert$ |
| $e^{ax}\sin bx$ | $\frac{e^{ax}(a\sin bx-b\cos bx)}{a^2+b^2}$ |
| $e^{ax}\cos bx$ | $\frac{e^{ax}(a\cos bx+b\sin bx)}{a^2+b^2}$ |

## 二、定积分的"结构性"结论

1. **区间再现**：$\int_a^b f(x)dx=\int_a^b f(a+b-x)dx$。
   - 典型：$\int_0^{\pi/2}\frac{dx}{1+\tan^\alpha x}=\frac\pi4$，与 $\alpha$ 无关。
2. $\int_0^{\pi/2}f(\sin x)dx=\int_0^{\pi/2}f(\cos x)dx$
3. $\int_0^{\pi}xf(\sin x)dx=\frac\pi2\int_0^\pi f(\sin x)dx$
   - 条件：被积函数是 $x\cdot f(\sin x)$ 的形式。
4. **奇偶性**：在 $[-a,a]$ 上，$\int f=\int[f(x)+f(-x)]_{0}^{a}$，奇函数积分为 0。
5. **周期性**：$\int_a^{a+T}f=\int_0^Tf$，且 $\int_0^{nT}f=n\int_0^Tf$。
6. **Wallis**：$\int_0^{\pi/2}\sin^nx\,dx=\int_0^{\pi/2}\cos^nx\,dx=\frac{(n-1)!!}{n!!}\cdot\begin{cases}\frac\pi2 & n\text{ 偶}\\1 & n\text{ 奇}\end{cases}$
   - 注意：区间必须是 $[0,\frac\pi2]$。区间为 $[0,\pi]$ 时偶数次幂乘 2，奇数次幂（$\sin$）也乘 2，$\cos$ 奇数次幂为 0。

## 三、Gamma / Beta

- $\Gamma(s)=\int_0^\infty x^{s-1}e^{-x}dx$，$\Gamma(n+1)=n!$，$\Gamma(\frac12)=\sqrt\pi$
- $B(p,q)=\frac{\Gamma(p)\Gamma(q)}{\Gamma(p+q)}=2\int_0^{\frac\pi2}\sin^{2p-1}x\cos^{2q-1}x\,dx$
- 推广：$\int_0^{\pi/2}\sin^mx\cos^nx\,dx=\frac12B\left(\frac{m+1}2,\frac{n+1}2\right)$
- $\int_0^\infty\frac{x^{s-1}}{1+x}dx=\frac{\pi}{\sin\pi s}\ (0<s<1)$

## 四、必背具体值

| 积分 | 值 |
|---|---|
| $\int_0^\infty e^{-x^2}dx$ | $\frac{\sqrt\pi}2$ |
| $\int_0^\infty\frac{\sin x}{x}dx$ | $\frac\pi2$ |
| $\int_0^\infty\frac{\sin^2x}{x^2}dx$ | $\frac\pi2$ |
| $\int_0^{\pi/2}\ln\sin x\,dx$ | $-\frac\pi2\ln2$ |
| $\int_0^{\pi}\ln\sin x\,dx$ | $-\pi\ln2$ |
| $\int_0^{\pi/4}\ln(1+\tan x)dx$ | $\frac\pi8\ln2$ |
| $\int_0^1\frac{\ln(1+x)}{1+x^2}dx$ | $\frac\pi8\ln2$ |
| $\int_0^1\frac{\ln(1+x)}{x}dx$ | $\frac{\pi^2}{12}$ |
| $\int_0^1\frac{\ln x}{1+x}dx$ | $-\frac{\pi^2}{12}$ |
| $\int_0^1\frac{\ln(1-x)}{x}dx$ | $-\frac{\pi^2}{6}$ |
| $\int_0^1 x^n\ln x\,dx$ | $-\frac1{(n+1)^2}$ |
| $\int_0^\infty\frac{dx}{(1+x^2)(1+x^\alpha)}$ | $\frac\pi4$ |

## 五、极限与积分（CMC 高频）

- **Frullani**：$\int_0^\infty\frac{f(ax)-f(bx)}{x}dx=[f(0)-f(\infty)]\ln\frac ba$
  - 条件：$f$ 连续，$f(0)$ 与 $f(\infty)$ 均存在。
- **Riemann–Lebesgue**：$f$ 可积 $\Rightarrow\lim_{n\to\infty}\int_a^bf(x)\sin nx\,dx=0$
- **周期函数均值**：$g$ 以 $T$ 为周期，$\lim_{n\to\infty}\int_a^bf(x)g(nx)dx=\left(\frac1T\int_0^Tg\right)\int_a^bf$
  - 典型：$\lim\int_0^\pi f(x)|\sin nx|dx=\frac2\pi\int_0^\pi f$。
- **含参积分**：$\frac{d}{dt}\int_{a(t)}^{b(t)}f(x,t)dx=f(b,t)b'-f(a,t)a'+\int\frac{\partial f}{\partial t}dx$
  - 条件：$f$ 与 $f_t$ 连续。

## 六、易错点

- 用区间再现前，先确认积分区间对称，并且换元后的被积函数与原式相加或相减能消项。
- 反常积分必须先判敛散，再套公式。
- $\ln|\cdot|$ 的绝对值不能丢。
