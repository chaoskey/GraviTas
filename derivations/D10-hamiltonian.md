# D10 · Hamiltonian 与时间演化

> 建档 2026-11-08 · 上游：[D00](D00-commutator-axiom.md)、[D05](D05-functional-calculus-and-kernel.md)、[D06](D06-momentum-translation-stone.md)
> 下游：[D13](D13-path-integral-representation.md)、[D15](D15-density-matrix.md)、[D16](D16-energy-basis.md)、[D17](D17-heisenberg-equation.md)、[D19](D19-interaction-picture.md)、[D20](D20-free-propagator.md)
> 本卡补的是"$\hat H$ 从哪来"——下游会反复用到它，这里先把它定下来。

---

## 0. 命题

$$
\hat H=\frac{\hat p^{2}}{2m}+V(\hat q),
\qquad
\lvert\psi(t)\rangle=e^{-i\hat Ht}\lvert\psi(0)\rangle,
\qquad
i\,\partial_{t}\lvert\psi\rangle=\hat H\lvert\psi\rangle
$$

**它在讲什么**：$\hat H$ 是"动能 + 位能"两块的叠加。**它不是一个从公理推出来的东西，而是三项要求逼出来的最小形式**。

---

## 1. 演化公设与薛定谔方程

**公设（演化算符）**：$\lvert\psi(t)\rangle=\hat U(t)\lvert\psi(0)\rangle$，其中

$$
\hat U(t)=e^{-i\hat Ht},\qquad t\in\mathbb R,\qquad \hat H\ \text{自伴}
$$

**生成元由 Stone 定理定出。** [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理说：任何强连续单参数酉群都可写成 $e^{-it\hat A}$，$\hat A$ 自伴且由群唯一确定，且

$$
\hat A\psi=i\left.\frac{d}{dt}\hat U(t)\psi\right|_{t=0}
$$

把公设代进去（$\dot{\hat U}(0)=-i\hat H$），得 $\hat A=\hat H$：**$\hat H$ 生成时间平移**。

**群 $\to$ 方程。** 对 $\psi_0\in D(\hat H)$：

$$
\begin{align}
\frac{d}{dt}\hat U(t)\psi_0
&=\lim_{\Delta\to0}\frac{\hat U(t+\Delta)-\hat U(t)}{\Delta}\psi_0\\
&=\lim_{\Delta\to0}\frac{\hat U(\Delta)-1\!\!1}{\Delta}\,\hat U(t)\psi_0
&&\text{群律}\\
&=-i\hat H\,\hat U(t)\psi_0
&&\text{生成元}
\end{align}
$$

两边乘 $i$，并用 $\lvert\psi(t)\rangle=\hat U(t)\lvert\psi_0\rangle$，即得 $i\partial_t\lvert\psi\rangle=\hat H\lvert\psi\rangle$。

**方程 $\to$ 群。** 若 $\lvert\psi(t)\rangle$ 满足方程且始终在 $D(\hat H)$ 内，令 $\lvert\chi(t)\rangle=\hat U(-t)\lvert\psi(t)\rangle$，则

$$
\begin{align}
\frac{d}{dt}\lvert\chi(t)\rangle
&=\Bigl(\frac{d}{dt}\hat U(-t)\Bigr)\lvert\psi(t)\rangle+\hat U(-t)\lvert\dot\psi(t)\rangle
&&\text{乘积法则}\\
&=i\hat H\hat U(-t)\lvert\psi(t)\rangle+\hat U(-t)\bigl(-i\hat H\lvert\psi(t)\rangle\bigr)
&&\text{上面的群导数与方程}\\
&=0
&&\text{因 }[\hat U,\hat H]=0
\end{align}
$$

故 $\lvert\chi(t)\rangle\equiv\lvert\chi(0)\rangle=\lvert\psi_0\rangle$，即 $\lvert\psi(t)\rangle=\hat U(t)\lvert\psi_0\rangle$。**两种表述等价。**

---

## 2. 为什么是这个形式

| 要求 | 逼出的部分 |
|---|---|
| 平移应当由某个自伴算子生成（[D06](D06-momentum-translation-stone.md)） | 动能必须是 $\hat p$ 的函数，最低阶是 $\hat p^{2}/2m$ |
| 位置测量要有"势"（经典极限 $\to V(q)$） | 位能是 $\hat q$ 的函数 $V(\hat q)$，在 $q$ 基对角（[D05](D05-functional-calculus-and-kernel.md)） |
| 概率守恒（演化必须酉） | $\hat H$ 必须**自伴**（[D05](D05-functional-calculus-and-kernel.md) 的酉判据） |

**第三条最要紧**：不是"我们喜欢自伴"，而是**只有自伴的生成元才给出酉演化**，酉演化才保住概率。

---

## 3. 三条直接后果

**① 演化算子酉。** $\hat H$ 自伴随 $\Rightarrow$ $\lVert e^{-i\hat Ht}\rVert=1$（[D05](D05-functional-calculus-and-kernel.md) §2.3 的酉判据），故

$$
\langle\psi(t)\lvert\psi(t)\rangle=\langle\psi(0)\lvert\psi(0)\rangle
$$

**② 定态。** 若 $\hat H\lvert E\rangle=E\lvert E\rangle$，则

$$
\lvert\psi(t)\rangle=e^{-iEt}\lvert E\rangle
$$

——只差一个相位，所有概率都不随时间变。

**③ 欧氏化。** 取 $\beta=it$：

$$
e^{-i\hat Ht}\;\longrightarrow\;e^{-\beta\hat H}
$$

**这件事的意义**：实时间下是"振荡"（$\lvert e^{-iEt}\rvert=1$），虚时间下变成"衰减"（$e^{-\beta E}$）。**这是下游全部内容的起点。**

---

## 4. 一致性检验

| 检验 | 结果 |
|---|---|
| 概率守恒 | $\frac{d}{dt}\langle\psi\lvert\psi\rangle=\langle\psi\lvert i\hat H^{\dagger}-i\hat H\lvert\psi\rangle=0$ ✅ |
| 经典极限 | 位能 $V(\hat q)$ 在 $\hbar\to0$ 时回到经典势 ✅ |
| 与 [D05](D05-functional-calculus-and-kernel.md) 相容 | $V(\hat q)$ 在 $q$ 基对角，故 $\langle q\lvert V(\hat q)\lvert q'\rangle=V(q)\delta(q-q')$ ✅ |

---

## 5. 边界

1. **这是非相对论的。** 相对论要用场（[D08](D08-weyl-stone-von-neumann.md) §4 的失效处），$\hat p^{2}/2m$ 换成 Dirac 或 Klein–Gordon 型。
2. **时间不是自伴算子**（见 [D09](D09-uncertainty.md) §6）。本卡的 $t$ 不是可观测量；这是 [P11](../problems/P11-problem-of-time.md) 的入口。
3. **时变的 $\hat H$ 不在本卡范围。** 若 $\hat H=\hat H(t)$，不同时刻的 $\hat H$ 未必对易，$e^{-i\hat Ht}$ 不再是解，要引入时间序（编时指数）——那需要另一套工具。
4. **$V$ 的形式是输入。** 谐振子、库仑势、自由粒子，都是你选的，不是推出来的。
5. **多粒子要加张量积与相互作用项**，本卡只写单粒子。

---

## 6. 自检

- [ ] 说明为什么 $\hat H$ 必须自伴，以及这与概率守恒的关系
- [ ] 写出欧氏化的替换，并说明"振荡→衰减"意味着什么
- [ ] 说明定态为什么"概率不随时间变"
- [ ] 指出本卡哪一条是物理输入（不是推导）
