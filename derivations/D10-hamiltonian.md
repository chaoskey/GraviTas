# D10 · Hamiltonian 与时间演化

> 建档 2026-11-08 · 上游：[D00](D00-commutator-axiom.md)、[D01](D01-spectral-theorem.md)、[D05](D05-functional-calculus-and-kernel.md)、[D06](D06-momentum-translation-stone.md)、[D08](D08-weyl-stone-von-neumann.md)（旁证）、[D09](D09-uncertainty.md)
> 下游：[D11](D11-path-integral.md)、[D12](D12-density-matrix.md)、[D13](D13-symmetry-generators-conservation.md)
> 本卡覆盖文章 D10 的全部内容：演化公设、薛定谔方程、海森堡方程、Ehrenfest 定理、相互作用绘景、$\hat H$ 的形式与自由粒子。

---

## 0. 命题

取 $\hbar=1$。设 $\hat H$ 自伴，$\hat U(t)=e^{-i\hat Ht}$。

**（一）演化公设。** 态随时间的演化是

$$
\lvert\psi(t)\rangle=\hat U(t)\lvert\psi(0)\rangle,\qquad \hat U(t)=e^{-i\hat Ht}\tag{1}
$$

**（二）薛定谔方程。** (1) 等价于

$$
i\partial_t\lvert\psi(t)\rangle=\hat H\lvert\psi(t)\rangle\tag{2}
$$

**（三）海森堡方程。** 记 $\hat A_H(t)\equiv\hat U^{\dagger}\hat A\hat U$，则（$\hat A$ 不显含时间）

$$
i\frac{d}{dt}\hat A_H=\bigl[\hat A_H,\hat H\bigr],
\qquad
\frac{d}{dt}\langle\hat A\rangle=i\bigl\langle[\hat H,\hat A]\bigr\rangle\tag{3}
$$

**（四）Ehrenfest 定理。** 取 $\hat A=\hat q,\hat p$：

$$
\frac{d}{dt}\langle\hat q\rangle=\frac{\langle\hat p\rangle}{m},
\qquad
\frac{d}{dt}\langle\hat p\rangle=-\bigl\langle V'(\hat q)\bigr\rangle\tag{4}
$$

**（五）相互作用绘景。** 若 $\hat H=\hat H_0+\hat V$，取 $\hat W=e^{i\hat H_0t}$、$\lvert\psi_I\rangle=\hat W\lvert\psi\rangle$，则

$$
i\partial_t\lvert\psi_I\rangle=\hat V_I\lvert\psi_I\rangle,\qquad \hat V_I\equiv\hat W\hat V\hat W^{\dagger}\tag{5}
$$

**（六）$\hat H$ 的形式。** $\hat H=\dfrac{\hat p^{2}}{2m}+V(\hat q)$，是三条要求逼出的**最小形式**，不是从公理推出来的。

**（七）自由粒子。** 传播子与波包宽度：

$$
K(q,q';t)=\Bigl(\frac{m}{2\pi it}\Bigr)^{1/2}\exp\Bigl(\frac{im(q-q')^{2}}{2t}\Bigr)\tag{6}
$$

$$
\Delta q(t)^{2}=\sigma^{2}+\Bigl(\frac{\Delta p\,t}{m}\Bigr)^{2},
\qquad
\Delta q(t)\,\Delta p=\frac12\sqrt{1+\Bigl(\frac{t}{\tau}\Bigr)^{2}},
\qquad
\tau\equiv 2m\sigma^{2}\tag{7}
$$

**它在讲什么**：(1)(2) 是同一条演化公设的两种写法；(3) 把时间依赖从态搬到算子上；(4) 是 (3) 的 $\hat q,\hat p$ 特例；(5) 把可解的部分挂到算子上，只把微扰留给态；(6)(7) 是自由粒子的一次完整求解。

---

## 1. 演化公设与薛定谔方程

**公设。** 本文对动力学的全部假设是 (1)：$\lvert\psi(t)\rangle=\hat U(t)\lvert\psi(0)\rangle$，$\hat U(t)=e^{-i\hat Ht}$，$\hat H$ 自伴。

**这族算子确实是强连续单参数酉群。** 由函数演算（[D05](D05-functional-calculus-and-kernel.md) §1.2、§2.3）得酉性与群律；强连续性由谱分解（[D01](D01-spectral-theorem.md) §1）按控制收敛给出：$\int\lvert e^{-i\lambda t}-1\rvert^{2}\,d\mu_{\psi}(\lambda)\to0$。三条齐备：

1. **保概率（酉）**：$\hat U(t)^{\dagger}\hat U(t)=1\!\!1$，等价地 $\lVert\hat U(t)\psi\rVert=\lVert\psi\rVert$；
2. **群律**：$\hat U(t)\hat U(s)=\hat U(t+s)$，且 $\hat U(0)=1\!\!1$；
3. **强连续**：$t\to0$ 时 $\hat U(t)\psi\to\psi$（对每个 $\psi$，按范数收敛）。

三条合起来正是**强连续单参数酉群**；群律的含义是"先挪 $s$ 再挪 $t$ 等于一次挪 $t+s$"。

**生成元由 Stone 定理定出。** [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理说：任何强连续单参数酉群都可写成 $e^{-it\hat A}$，$\hat A$ 自伴且由群唯一确定，且

$$
\hat A\psi=i\left.\frac{d}{dt}\hat U(t)\psi\right|_{t=0}
$$

把公设代进去（$\dot{\hat U}(0)=-i\hat H$），得 $\hat A=\hat H$：**$\hat H$ 生成时间平移**。

**为什么生成元必须自伴。** 对 $\hat U(t)^{\dagger}=\hat U(-t)$ 在 $t=0$ 求导：

$$
\hat U(t)^{\dagger}=\hat U(-t)
\Longrightarrow\bigl(\dot{\hat U}(0)\bigr)^{\dagger}=-\dot{\hat U}(0)
\Longrightarrow(-i\hat A)^{\dagger}=i\hat A
\Longrightarrow\hat A=\hat A^{\dagger}.
$$

反过来，自伴的 $\hat H$ 由 [D05](D05-functional-calculus-and-kernel.md) §2.3 的酉判据保证 $e^{-i\hat Ht}$ 是酉算子。**自伴等价于"概率不随时间变"。** 显式保留 $\hbar$ 时生成元是 $\hat H/\hbar$。

**群 $\to$ 方程。** 对 $\psi_0\in D(\hat H)$：

$$
\begin{align}
\frac{d}{dt}\hat U(t)\psi_0
&=\lim_{\Delta\to0}\frac{\hat U(t+\Delta)-\hat U(t)}{\Delta}\psi_0
&&\text{导数定义}\\
&=\lim_{\Delta\to0}\frac{\hat U(\Delta)-1\!\!1}{\Delta}\,\hat U(t)\psi_0
&&\text{群律}\\
&=-i\hat H\,\hat U(t)\psi_0
&&\text{生成元}
\end{align}
$$

两边乘 $i$，并用 $\lvert\psi(t)\rangle=\hat U(t)\lvert\psi_0\rangle$，即得 (2)。

**方程 $\to$ 群。** 若 $\lvert\psi(t)\rangle$ 满足 (2) 且始终在 $D(\hat H)$ 内，令 $\lvert\chi(t)\rangle=\hat U(-t)\lvert\psi(t)\rangle$，则

$$
\begin{align}
\frac{d}{dt}\lvert\chi(t)\rangle
&=\Bigl(\frac{d}{dt}\hat U(-t)\Bigr)\lvert\psi(t)\rangle+\hat U(-t)\lvert\dot\psi(t)\rangle
&&\text{乘积法则}\\
&=i\hat H\hat U(-t)\lvert\psi(t)\rangle+\hat U(-t)\bigl(-i\hat H\lvert\psi(t)\rangle\bigr)
&&\text{上面的群导数与 (2)}\\
&=0
&&\text{因 }[\hat U,\hat H]=0
\end{align}
$$

故 $\lvert\chi(t)\rangle\equiv\lvert\chi(0)\rangle=\lvert\psi_0\rangle$，即 (1)。**两种表述等价。**

**(2) 只在 $\lvert\psi\rangle\in D(\hat H)$ 时有意义**：不在定义域里的态照样有 $\hat U(t)\psi$，但不满足方程。$\hat U$ 是酉群，反向演化 $\hat U(-t)$ 存在，因此动力学是可逆的。

---

## 2. 海森堡绘景与方程

**定义。** 让态不动、把时间依赖搬到算子上：

$$
\hat A_H(t)\equiv\hat U(t)^{\dagger}\hat A\,\hat U(t)
$$

期望值不变：$\langle\psi_0\lvert\hat A_H(t)\lvert\psi_0\rangle=\langle\psi(t)\lvert\hat A\lvert\psi(t)\rangle$。

**算子方程。** 用 $\frac{d}{dt}\hat U=-i\hat H\hat U$ 及其共轭 $\frac{d}{dt}\hat U^{\dagger}=i\hat U^{\dagger}\hat H$：

$$
\begin{align}
i\frac{d}{dt}\hat A_H
&=i\Bigl(\frac{d}{dt}\hat U^{\dagger}\Bigr)\hat A\hat U+i\hat U^{\dagger}\hat A\Bigl(\frac{d}{dt}\hat U\Bigr)
&&\text{乘积法则}\\
&=i\bigl(i\hat U^{\dagger}\hat H\bigr)\hat A\hat U+i\hat U^{\dagger}\hat A\bigl(-i\hat H\hat U\bigr)\\
&=\hat U^{\dagger}\hat A\hat H\hat U-\hat U^{\dagger}\hat H\hat A\hat U\\
&=\hat U^{\dagger}\bigl[\hat A,\hat H\bigr]\hat U
&&\text{提出 }\hat U^{\dagger},\hat U
\end{align}
$$

**把共轭搬进对易子。** 用共轭保乘法 $\hat U^{\dagger}\hat X\hat Y\hat U=(\hat U^{\dagger}\hat X\hat U)(\hat U^{\dagger}\hat Y\hat U)$（中间插 $1\!\!1=\hat U\hat U^{\dagger}$），且 $\hat U^{\dagger}\hat H\hat U=\hat H$：

$$
\hat U^{\dagger}\bigl[\hat A,\hat H\bigr]\hat U=\bigl[\hat A_H,\hat H\bigr]
$$

取期望值即得 (3) 的第二式。

---

## 3. Ehrenfest 定理

先推一条要用的引理。

**引理（$[\hat p,f(\hat q)]$）。** 对任意（多项式或解析）函数 $f$，

$$
[\hat p,f(\hat q)]=-i\,f'(\hat q)\tag{8}
$$

**证明。** 作用在波函数上，用 $\hat p=-i\partial_q$（[D06](D06-momentum-translation-stone.md) §1）与乘积求导：

$$
\begin{align}
[\hat p,f(\hat q)]\psi(q)
&=\hat p\,f(q)\psi(q)-f(q)\,\hat p\psi(q)\\
&=-i\frac{d}{dq}\bigl(f(q)\psi(q)\bigr)-f(q)\bigl(-i\psi'(q)\bigr)\\
&=-i\bigl(f'\psi+f\psi'\bigr)+if\psi'\\
&=-i f'(q)\,\psi(q)
\end{align}
$$

剥掉 $\psi$ 即得 (8)。定义域要求 $\psi$ 与 $f\psi$ 都可微。

**位置方程。** 用 (3) 的期望值版本，并注意 $V(\hat q)$ 与 $\hat q$ 对易：

$$
\begin{align}
\frac{d}{dt}\langle\hat q\rangle
&=i\bigl\langle[\hat H,\hat q]\bigr\rangle
=i\Bigl\langle\Bigl[\frac{\hat p^{2}}{2m}+V(\hat q),\hat q\Bigr]\Bigr\rangle
=i\Bigl\langle\Bigl[\frac{\hat p^{2}}{2m},\hat q\Bigr]\Bigr\rangle
&&[V(\hat q),\hat q]=0\\
&=\frac{i}{2m}\bigl\langle\hat p[\hat p,\hat q]+[\hat p,\hat q]\hat p\bigr\rangle
&&\text{Leibniz}\\
&=\frac{i}{2m}\bigl\langle\hat p(-i)+(-i)\hat p\bigr\rangle
&&[\hat p,\hat q]=-i\\
&=\frac{1}{m}\bigl\langle\hat p\bigr\rangle
\end{align}
$$

**动量方程。** 同理，$\hat p^{2}$ 与 $\hat p$ 对易：

$$
\begin{align}
\frac{d}{dt}\langle\hat p\rangle
&=i\bigl\langle[\hat H,\hat p]\bigr\rangle
=i\bigl\langle[V(\hat q),\hat p]\bigr\rangle
&&[\hat p^{2},\hat p]=0\\
&=-i\bigl\langle[\hat p,V(\hat q)]\bigr\rangle
&&[V,\hat p]=-[\hat p,V]\\
&=-i\bigl\langle-iV'(\hat q)\bigr\rangle
&&\text{(8) 取 }f=V\\
&=-\bigl\langle V'(\hat q)\bigr\rangle
\end{align}
$$

两式合起来就是 (4)。

**守恒量与对易子。** 若 $\hat A$ 不显含时间且 $[\hat A,\hat H]=0$，则 $\hat A_H(t)=\hat A$，由 (3) 得 $\frac{d}{dt}\langle\hat A\rangle=0$；反之，若对一切态都有 $\frac{d}{dt}\langle\hat A\rangle=0$，则 $[\hat A,\hat H]=0$。若 $\hat A$ 显含时间，还要加 $(\partial_t\hat A)_H$ 一项。取 $\hat A=\hat H$ 得能量守恒——这是时间平移对称的量子版本。

---

## 4. 相互作用绘景

**定义。** 设 $\hat H=\hat H_0+\hat V$，$\hat H_0$ 可解。取 $\hat W(t)=e^{i\hat H_0t}$，定义

$$
\lvert\psi_I(t)\rangle\equiv\hat W(t)\lvert\psi(t)\rangle,\qquad
\hat A_I(t)\equiv\hat W(t)\hat A\,\hat W(t)^{\dagger},\qquad
\hat V_I(t)\equiv\hat W(t)\hat V\,\hat W(t)^{\dagger}
$$

**期望值不变。** $\langle\psi_I\lvert\hat A_I\lvert\psi_I\rangle=\langle\psi\lvert\hat W^{\dagger}\hat W\hat A\hat W^{\dagger}\hat W\lvert\psi\rangle=\langle\psi\lvert\hat A\lvert\psi\rangle$。

**态方程。** 用乘积法则与 (2)：

$$
\begin{align}
i\partial_t\lvert\psi_I\rangle
&=i\bigl(\partial_t\hat W\bigr)\lvert\psi\rangle+i\hat W\lvert\dot\psi\rangle
&&\text{乘积法则}\\
&=i\bigl(i\hat H_0\hat W\bigr)\lvert\psi\rangle+\hat W\hat H\lvert\psi\rangle\\
&=-\hat H_0\lvert\psi_I\rangle+\hat W(\hat H_0+\hat V)\lvert\psi\rangle\\
&=\hat W\hat V\lvert\psi\rangle
&&\text{因 }\hat W\hat H_0=\hat H_0\hat W\\
&=\hat V_I\lvert\psi_I\rangle
\end{align}
$$

即 (5)。

**$\hat V_I$ 的形式。** 若 $\hat V=V(\hat q)$，则 $\hat V_I(t)=V(\hat q_{H_0}(t))$，其中 $\hat q_{H_0}(t)\equiv e^{i\hat H_0t}\hat q\,e^{-i\hat H_0t}$：它就是"只按 $\hat H_0$ 自由运动时势能如何随时间变"。$\hat V$ 小时，相互作用绘景把"已知的快演化"从态里扣掉，剩下的慢变化才适合做微扰展开（展开本身属下游）。

三种绘景是同一个酉变换的三种选法：$\hat W=1\!\!1$（薛定谔）、$\hat W=\hat U^{\dagger}$（海森堡）、$\hat W=e^{i\hat H_0t}$（相互作用）。

---

## 5. 为什么 $\hat H$ 是这个形式

$\hat H=\frac{\hat p^{2}}{2m}+V(\hat q)$ 由三条要求逼出：

| 要求 | 逼出的部分 |
|---|---|
| 空间平移由某个自伴算子生成；平移不变要求 $[\hat H,T(a)]=0$（[D06](D06-momentum-translation-stone.md) §2–§3） | 动能只依赖 $\hat p$；最低阶是 $\hat p^{2}/2m$ |
| 经典极限要回到 $V(q)$ | 位能是 $\hat q$ 的函数 $V(\hat q)$，在 $q$ 基对角（[D05](D05-functional-calculus-and-kernel.md)） |
| 概率守恒（演化必须酉） | $\hat H$ 必须**自伴**（[D05](D05-functional-calculus-and-kernel.md) §2 的酉判据） |

**为什么是 $\hat p^{2}$ 而不是 $\hat p^{4}$。** 非相对论截断：把相对论色散按 $p^{2}/(mc)^{2}$ 展开，

$$
\sqrt{p^{2}c^{2}+m^{2}c^{4}}
=mc^{2}+\frac{p^{2}}{2m}-\frac{p^{4}}{8m^{3}c^{2}}+\cdots
$$

最低阶就是 $p^{2}/2m$——"低能下高次项可以忽略"，不是"自然界只有二次"。

**两个例子。** 自由粒子 $V=0$：$\hat H=\hat p^{2}/2m$，$\sigma(\hat H)=[0,\infty)$ 为连续谱（[D01](D01-spectral-theorem.md) §2 的谱即支撑）。谐振子 $V=\frac12m\omega^{2}\hat q^{2}$：谱是离散的等间距能级（离散性可由 [D01](D01-spectral-theorem.md) §2–§3 读出；等间距要解具体方程）。

**自伴不等于"这是我们的世界"。** 自伴只保证演化是酉的；$\hat H$ 的具体形式编码质量、外场与相互作用，是物理输入。本文能给的只是"必须自伴、必须由 $\hat p$ 与 $\hat q$ 搭成、最低阶是二次"这三条骨架。

---

## 6. 自由粒子：传播子与波包扩散

### 6.1 传播子

$\lvert p\rangle$ 是 $\hat H$ 的本征态，$e^{-i\hat Ht}\lvert p\rangle=e^{-ip^{2}t/2m}\lvert p\rangle$。插入动量完备性（[D06](D06-momentum-translation-stone.md) §4）：

$$
\begin{align}
K(q,q';t)
&=\int dp\,\langle q\lvert p\rangle\,e^{-ip^{2}t/2m}\,\langle p\lvert q'\rangle
&&\text{插入 }1\!\!1=\int dp\,\lvert p\rangle\langle p\rvert\\
&=\frac{1}{2\pi}\int dp\,e^{ip(q-q')-ip^{2}t/2m}
&&\langle q\lvert p\rangle=\tfrac{1}{\sqrt{2\pi}}e^{ipq}\\
&=\Bigl(\frac{m}{2\pi it}\Bigr)^{1/2}\exp\Bigl(\frac{im(q-q')^{2}}{2t}\Bigr)
&&\text{高斯积分}
\end{align}
$$

最后一步用 $\int dp\,e^{-ap^{2}+bp}=\sqrt{\pi/a}\,e^{b^{2}/4a}$，其中 $a=\frac{it}{2m}$、$b=i(q-q')$。

### 6.2 波包扩散

初态取 [D09](D09-uncertainty.md) 的最小不确定高斯，宽度 $\sigma$、$\Delta p=1/(2\sigma)$，其动量振幅 $\tilde\psi(p)\propto e^{-\sigma^{2}p^{2}}e^{-ipq_0}$（[D06](D06-momentum-translation-stone.md) §4）。代入一般解

$$
\psi(q,t)=\frac{1}{\sqrt{2\pi}}\int dp\,e^{i(pq-p^{2}t/2m)}\,\tilde\psi(p)
$$

被积函数是 $p$ 的高斯：

$$
\psi(q,t)\propto\int dp\,\exp\!\Bigl(-\Bigl(\sigma^{2}+\frac{it}{2m}\Bigr)p^{2}+i(q-q_0)p\Bigr)
\propto\exp\!\Bigl(-\frac{(q-q_0)^{2}}{4A}\Bigr),
\qquad
A\equiv\sigma^{2}+\frac{it}{2m}
$$

取模平方，宽度由 $\operatorname{Re}\frac1A$ 决定：

$$
\lvert\psi(q,t)\rvert^{2}\propto\exp\!\Bigl(-\frac{(q-q_0)^{2}}{2\sigma(t)^{2}}\Bigr),
\qquad
\sigma(t)^{2}=\frac{\sigma^{4}+t^{2}/(4m^{2})}{\sigma^{2}}
=\sigma^{2}+\Bigl(\frac{t}{2m\sigma}\Bigr)^{2}
$$

代入 $\Delta p=\frac{1}{2\sigma}$ 即得 (7)。**扩散不是粒子变大**，是不同动量分量以不同速度 $p/m$ 跑散了。

---

## 7. 一致性检验

| 检验 | 结果 |
|---|---|
| 概率守恒 | $\frac{d}{dt}\langle\psi\lvert\psi\rangle=0$（$\hat H$ 自伴）✅ |
| 群 $\leftrightarrow$ 方程 | (1)(2) 互相推出（§1 两个方向）✅ |
| 海森堡 $\leftrightarrow$ 薛定谔 | 期望值相同（同一内积重排）✅ |
| 守恒量 | $[\hat A,\hat H]=0\Rightarrow\frac{d}{dt}\langle\hat A\rangle=0$ ✅ |
| 经典极限 | 波包窄时 $\langle V'(\hat q)\rangle\to V'(\langle\hat q\rangle)$，Ehrenfest 回到牛顿方程 ✅ |
| 相互作用绘景 | $\hat V=0$ 时 $\lvert\psi_I\rangle$ 定格；$\hat H_0=0$ 时回到薛定谔绘景 ✅ |
| 传播子 | $t\to0$ 时 $K\to\delta(q-q')$ ✅ |
| 波包 | $t=0$ 时 $\Delta q\,\Delta p=\frac12$，与 [D09](D09-uncertainty.md) 的等号态一致 ✅ |

---

## 8. 边界

1. **这是非相对论的。** 相对论要用场（[D08](D08-weyl-stone-von-neumann.md) §4 的失效处），$\hat p^{2}/2m$ 换成 Dirac 或 Klein–Gordon 型。
2. **时间不是自伴算子**（见 [D09](D09-uncertainty.md) §6）。本卡的 $t$ 不是可观测量；这是 [P11](../problems/P11-problem-of-time.md) 的入口。
3. **时变的 $\hat H$ 不在本卡范围。** 若 $\hat H=\hat H(t)$，不同时刻的 $\hat H$ 未必对易，$e^{-i\hat Ht}$ 不再是解，要引入时间序（编时指数）。
4. **$V$ 的形式是输入。** 谐振子、库仑势、自由粒子，都是你选的，不是推出来的。
5. **相互作用绘景要求 $\hat H_0$ 不显含时间且可解**，否则 $\hat W=e^{i\hat H_0t}$ 不再是单参数群。
6. **Ehrenfest 只是期望值的方程**，不等于经典力学成立：$\langle V'(\hat q)\rangle\neq V'(\langle\hat q\rangle)$，除非窄波包。
7. **传播子与波包只对自由粒子**；有势时 $K$ 一般不能闭式写出。
8. **多粒子要加张量积与相互作用项**，本卡只写单粒子。

---

## 9. 自检

- [ ] 说明为什么 $\hat H$ 必须自伴，以及这与概率守恒的关系
- [ ] 用 Stone 定理说明"$\hat H$ 生成时间平移"
- [ ] 写出海森堡方程，并由它取期望值推出 Ehrenfest 定理
- [ ] 证明 $[\hat p,f(\hat q)]=-if'(\hat q)$，并指出定义域要求
- [ ] 写出相互作用绘景的态方程，说明为什么 $\hat H_0$ 被扣掉
- [ ] 用动量完备性推出自由传播子，并说出高斯积分里的 $a,b$
- [ ] 从复宽度 $A$ 的实部读出 $\sigma(t)^{2}$，解释"波包扩散"的物理来源
- [ ] 指出本卡哪一条是物理输入（不是推导）
