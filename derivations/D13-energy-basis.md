# D13 · 能量表象与热核谱展开

> 建档 2026-11-08 · 上游：[D01](D01-spectral-theorem.md)、[D02](D02-gelfand-maurin.md)、[D05](D05-functional-calculus-and-kernel.md)、[D11](D11-path-integral.md)、[D12](D12-density-matrix.md)
> 下游：无卡片依赖
> 本卡只讲 [D11](D11-path-integral.md) 没有讲过的内容：热核在能量表象下的谱展开，以及它在低温、高温、简并、连续谱下的读法。$Z=\sum_n e^{-\beta E_n}$ 与路径积分、取迹的关系已在 [D11](D11-path-integral.md) §4，本卡不重复。

---

## 0. 命题

设 $\hat H$ 的谱**离散**，本征值 $E_n$、本征矢 $\lvert n\rangle$，$\psi_n(q)\equiv\langle q\lvert n\rangle$。则热核的核为

$$
K_E(q_f,q_i;\beta)
=\left\langle q_f\left\lvert e^{-\beta\hat H}\right\lvert q_i\right\rangle
=\sum_n e^{-\beta E_n}\,\psi_n(q_f)\,\psi_n^*(q_i).
$$

取对角积分即回到 [D11](D11-path-integral.md) §4 的 (7)：

$$
\int dq\,K_E(q,q;\beta)=\sum_n e^{-\beta E_n}=Z(\beta).
$$

**一般谱**：设 $P$ 为 $\hat H$ 的投影值测度（[D01](D01-spectral-theorem.md) §0），则

$$
K_E(q_f,q_i;\beta)=\int e^{-\beta E}\,\langle q_f\lvert dP(E)\lvert q_i\rangle,
\qquad
Z(\beta)=\int e^{-\beta E}\,dN(E),
$$

其中 $N(B)=\mathrm{Tr}\,P(B)$（[D11](D11-path-integral.md) §4.3）。离散、连续、简并都合在这一个式子里。

---

## 1. 证明

**第一步：函数演算给出 $e^{-\beta\hat H}$ 的谱分解。** 由 [D05](D05-functional-calculus-and-kernel.md) §1.3（本征基展开），对离散谱

$$
f(\hat H)=\sum_n f(E_n)\lvert n\rangle\langle n\rvert.
$$

取 $f(\lambda)=e^{-\beta\lambda}$ 即得 $e^{-\beta\hat H}=\sum_n e^{-\beta E_n}\lvert n\rangle\langle n\rvert$。

**第二步：插完备性取矩阵元。** 用 [D02](D02-gelfand-maurin.md) §3 的完备性 $\sum_n\lvert n\rangle\langle n\rvert=1\!\!1$：

$$
\left\langle q_f\left\lvert e^{-\beta\hat H}\right\lvert q_i\right\rangle
=\sum_n e^{-\beta E_n}
\left\langle q_f\lvert n\right\rangle
\left\langle n\lvert q_i\right\rangle
=\sum_n e^{-\beta E_n}\psi_n(q_f)\psi_n^*(q_i).
$$

**一般谱**同理：把 $e^{-\beta\hat H}=\int e^{-\beta E}\,dP(E)$（[D01](D01-spectral-theorem.md) §1）夹在位置基之间即得。

---

## 2. 后果

**① 低温：基态投影主导。** 设基态能量 $E_0$、基态子空间投影 $P_0$，且谱除 $E_0$ 外都落在 $[E_0+\Delta,\infty)$ 内（正间隙 $\Delta>0$）。则 $\beta\to\infty$ 时

$$
K_E(q_f,q_i;\beta)
=e^{-\beta E_0}\langle q_f\lvert P_0\lvert q_i\rangle
+O\bigl(e^{-\beta(E_0+\Delta)}\bigr),
\qquad
Z=e^{-\beta E_0}\mathrm{Tr}P_0\bigl(1+O(e^{-\beta\Delta})\bigr).
$$

基态简并度 $g_0=\mathrm{Tr}P_0$；若 $g_0=1$，则 $K_E\sim e^{-\beta E_0}\psi_0(q_f)\psi_0^*(q_i)$、$Z\sim e^{-\beta E_0}$。

**② 高温：核趋于恒等算子的核。** 对有限维 $\hat H$，$\beta\to0$ 时 $e^{-\beta\hat H}\to1\!\!1$，形式地 $K_E(q_f,q_i;\beta)\to\delta(q_f-q_i)$、$Z\to\dim\mathcal H$。对无限维或连续谱，$Z$ 通常发散：自由粒子 $Z=L/\lambda_T\to\infty$（$\lambda_T\propto\beta^{1/2}$），谐振子 $Z\simeq1/(\beta\omega)\to\infty$（自由粒子见 [D11](D11-path-integral.md) §5，谐振子见 §7）。所以“高温 $Z\to$ 维数”只对有限维成立。

**③ 简并。** 若 $E_n$ 有 $g_n$ 重简并，取该子空间的一组正交归一基 $\lvert n,a\rangle$，则

$$
Z=\sum_n g_n e^{-\beta E_n},
\qquad
K_E(q_f,q_i;\beta)=\sum_{n,a}e^{-\beta E_n}\psi_{n,a}(q_f)\psi_{n,a}^*(q_i).
$$

**④ 热力学量的能级求和。** 由 [D11](D11-path-integral.md) §4 的 $Z=\sum_n e^{-\beta E_n}$ 与 [D12](D12-density-matrix.md) §3 的 $E=-\partial_\beta\ln Z$、$S=\beta(E-F)$：

$$
E=\frac{\sum_n E_n e^{-\beta E_n}}{\sum_n e^{-\beta E_n}},
\qquad
S=\ln Z+\beta E.
$$

**这就是"配分函数是母函数"的实际含义**：只要知道能谱 $\{E_n\}$，热力学全有。

（与路径积分的等价——同一个 $Z$ 的闭合路径写法与能级求和写法——已在 [D11](D11-path-integral.md) §4 给出，本卡不重复。）

---

## 3. 边界

1. **离散谱是前提。** 连续谱用 $\int e^{-\beta E}\,dN(E)$；一般谱用投影值测度 $P$ 的矩阵元（见 §0）。
2. **简并要加重数。** $Z=\sum_n g_n e^{-\beta E_n}$，$g_n=\operatorname{rank}P(\{E_n\})$。
3. **能谱本身是物理输入。** 解 $\hat H\psi=E\psi$ 属于具体系统问题（谐振子、氢原子……），不在本网格内。
4. **低温展开要求间隔。** 若基态与激发态之间没有正间隔（或基态不唯一），$e^{-\beta E_0}$ 的"基态主导"要换成对整个基态子空间取迹；连续谱在底端可能没有间隙。
5. **高温极限要看维数。** 有限维时 $Z\to\dim\mathcal H$；无限维或连续谱时 $Z$ 发散（[D11](D11-path-integral.md) §9），不能在 $\beta\to0$ 时把 $Z$ 当成有限数。
6. **它不是"新的物理"。** 只是 [D05](D05-functional-calculus-and-kernel.md) 与 [D11](D11-path-integral.md) 取同一条谱分解的两种读法。

---

## 4. 自检

- [ ] 用函数演算写出 $e^{-\beta\hat H}$ 的谱分解，再插完备性取矩阵元
- [ ] 写出带简并的 $Z=\sum_n g_n e^{-\beta E_n}$，说明 $g_n$ 从哪来
- [ ] 说明低温展开为什么需要基态与激发态之间有正间隔
- [ ] 说明高温时 $Z\to\dim\mathcal H$ 只在什么条件下成立；自由粒子与谐振子为什么发散
- [ ] 写出一般谱下 $K_E$ 与 $Z$ 的投影值测度版本
- [ ] 指出本卡哪一步是物理输入（不是推导）
