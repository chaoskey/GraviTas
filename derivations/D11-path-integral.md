# D11 · 路径积分：从传播子到配分函数

> 建档 2026-12-16 · 上游：[D00](D00-commutator-axiom.md)、[D01](D01-spectral-theorem.md)、[D02](D02-gelfand-maurin.md)、[D04](D04-position-eigen-equation.md)、[D05](D05-functional-calculus-and-kernel.md)、[D06](D06-momentum-translation-stone.md)、[D07](D07-exponential-map-and-bch.md)、[D10](D10-hamiltonian.md)
> 下游：[D12](D12-density-matrix.md)、[D13](D13-energy-basis.md)
> 本卡覆盖文章 D11 的全部内容：时间切片与路径积分、相空间形式、欧氏化、取迹与配分函数、自由粒子与谐振子两个精确例、温度 = 欧氏周期倒数。

---

## 0. 命题

取 $\hbar=1$（涉及温度时再取 $k_B=1$，即 $\beta=1/T$）。设 $\hat H=\hat p^{2}/2m+V(\hat q)$，$t>0$，$\varepsilon=t/N$，$q_0=q_i$、$q_N=q_f$。

**（一）时间切片（Trotter）。** 对 $t>0$，
$$
e^{-i\varepsilon\hat H}=e^{-i\varepsilon V(\hat q)}e^{-i\varepsilon\hat p^{2}/2m}\bigl(1+O(\varepsilon^{2})\bigr).\tag{1}
$$
$N$ 片累加的截断误差为 $O(t\varepsilon)$，故取 $N\to\infty$ 后消失。

**（二）路径积分。**
$$
\left\langle q_f\left\lvert e^{-i\hat Ht}\right\lvert q_i\right\rangle
=\lim_{N\to\infty}\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{N/2}
\int\Bigl(\prod_{j=1}^{N-1}dq_j\Bigr)
\exp\Bigl(i\varepsilon\sum_{j=1}^{N}\Bigl[\frac{m}{2}\Bigl(\frac{q_j-q_{j-1}}{\varepsilon}\Bigr)^{2}-V(q_j)\Bigr]\Bigr)
=\int_{q(0)=q_i}^{q(t)=q_f}\mathcal{D}q\,e^{iS[q]},\tag{2}
$$
其中
$$
S[q]=\int_0^t ds\Bigl[\frac{m}{2}\dot q^{2}-V(q)\Bigr],
\qquad
\int_{q(0)=q_i}^{q(t)=q_f}\mathcal{D}q\,F[q]\equiv
\lim_{N\to\infty}\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{N/2}
\int\Bigl(\prod_{j=1}^{N-1}dq_j\Bigr)F(q_0,\dots,q_N).
$$

**（三）相空间形式。**
$$
\left\langle q_f\left\lvert e^{-i\hat Ht}\right\lvert q_i\right\rangle
=\int\mathcal{D}q\,\mathcal{D}p\,e^{i\int_0^t ds\,[p\dot q-H(q,p)]},
\qquad
\mathcal{D}q\,\mathcal{D}p\equiv
\lim_{N\to\infty}\Bigl(\prod_{j=1}^{N-1}dq_j\Bigr)\Bigl(\prod_{j=1}^{N}\frac{dp_j}{2\pi}\Bigr).\tag{3}
$$
这里 $\mathcal{D}q\,\mathcal{D}p$ 中的 $\mathcal{D}q$ **没有** (2) 中每片的 $(m/2\pi i\varepsilon)^{1/2}$ —— 两种记号的归一化方式不同。

**（四）欧氏化与热核。** 令 $t=-i\beta$：
$$
K_E(q_f,q_i;\beta)\equiv\left\langle q_f\left\lvert e^{-\beta\hat H}\right\lvert q_i\right\rangle
=\int_{q(0)=q_i}^{q(\beta)=q_f}\mathcal{D}q\,e^{-S_E[q]},
\qquad
S_E[q]=\int_0^\beta d\tau\Bigl[\frac{m}{2}\dot q^{2}+V(q)\Bigr].\tag{4}
$$
此时 $\mathcal{D}q$ 的每片因子换成 $(m/2\pi\delta)^{1/2}$（$\delta=\beta/N$）。自由粒子（$V=0$）：
$$
K_E(q_f,q_i;\beta)=\sqrt{\frac{m}{2\pi\beta}}\exp\Bigl(-\frac{m(q_f-q_i)^{2}}{2\beta}\Bigr).\tag{5}
$$

**（五）取迹、配分函数与能级展开。**
$$
Z(\beta)=\mathrm{Tr}\,e^{-\beta\hat H}
=\int dq\,K_E(q,q;\beta)
=\oint_{q(0)=q(\beta)}\mathcal{D}q\,e^{-S_E[q]}.\tag{6}
$$
离散谱下
$$
Z(\beta)=\sum_n e^{-\beta E_n};\tag{7}
$$
连续谱下 $Z(\beta)=\int e^{-\beta E}\,dN(E)$，$N(B)=\mathrm{Tr}\,P(B)$，$P$ 为 $\hat H$ 的投影值测度（[D01](D01-spectral-theorem.md) §0）。

**（六）两个精确例。** 自由粒子：$Z=L/\lambda_T$，$\lambda_T=\sqrt{2\pi\beta/m}$。谐振子：
$$
Z_{\mathrm{osc}}(\beta)=\frac{1}{2\sinh(\beta\omega/2)}
=\sum_{n\ge0}e^{-\beta\omega(n+1/2)},
\qquad
E_n=\omega\Bigl(n+\frac12\Bigr).\tag{8}
$$

**（七）温度 = 欧氏周期倒数。**
$$
\text{温度}\ \longleftrightarrow\ \frac{1}{\text{欧氏时间周期}}.\tag{9}
$$

**适用条件**：$\hat H$ 自伴且有下界；$V$ 局部可积；极限按 $N\to\infty$ 的分布意义理解；取迹要求 $e^{-\beta\hat H}$ 可迹（有限体积、$\beta>0$）；本卡只处理单粒子、非相对论、定常 $\hat H$。

**它在讲什么**：(1) 是逐片近似，取极限后成为严格等式；(2) 把传播子写成对所有折线的求和；(3) 是同一个传播子的相空间写法；(4) 把振荡变成衰减；(5) 是自由热核；(6) 把两端焊死成闭合路径；(7) 是同一个 $Z$ 的能量表象算法；(8) 是谐振子的精确例（自由粒子见 §5）；(9) 把 $\beta$ 的两种身份摆到一起。

---

## 1. 时间切片与路径积分

### 1.1 切片

由 [D10](D10-hamiltonian.md) §1 的群律 $\hat U(t)=\hat U(\varepsilon)^{N}$，在相邻片段之间插入位置完备性（[D04](D04-position-eigen-equation.md) §3；乘积核见 [D05](D05-functional-calculus-and-kernel.md) §5）$N-1$ 次：

$$
\left\langle q_f\left\lvert e^{-i\hat Ht}\right\lvert q_i\right\rangle
=\int\Bigl(\prod_{j=1}^{N-1}dq_j\Bigr)\prod_{j=1}^{N}
\left\langle q_j\left\lvert e^{-i\varepsilon\hat H}\right\lvert q_{j-1}\right\rangle ,
\qquad q_0=q_i,\ q_N=q_f.
$$

用 BCH（[D07](D07-exponential-map-and-bch.md) §5）拆单片。取 $A=-i\varepsilon V(\hat q)$、$B=-i\varepsilon\hat p^{2}/2m$，则 $[A,B]=O(\varepsilon^{2})$，于是（形式上）

$$
e^{-i\varepsilon\hat H}
=e^{A+B}
=e^{A}e^{B}\bigl(1+O(\varepsilon^{2})\bigr)
=e^{-i\varepsilon V(\hat q)}e^{-i\varepsilon\hat p^{2}/2m}\bigl(1+O(\varepsilon^{2})\bigr).
$$

**为什么截断误差会消失。** 每片误差 $O(\varepsilon^{2})$；$N=t/\varepsilon$ 片，累加为 $N\cdot O(\varepsilon^{2})=O(t\varepsilon)\to0$。这里必须“先把总误差算出来，再取极限”；单片近似本身在 $N$ 有限时不是等式。

**单段核。** 动能部分由 [D10](D10-hamiltonian.md) §6.1 的自由传播子（取 $t=\varepsilon$）给出：

$$
\left\langle q_j\left\lvert e^{-i\varepsilon\hat p^{2}/2m}\right\lvert q_{j-1}\right\rangle
=\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{1/2}
\exp\Bigl(\frac{im(q_j-q_{j-1})^{2}}{2\varepsilon}\Bigr).
$$

位能 $V(\hat q)$ 在位置基对角，故 $e^{-i\varepsilon V(\hat q)}\lvert q_j\rangle=e^{-i\varepsilon V(q_j)}\lvert q_j\rangle$（形式上）。代回并把 $N$ 个因子相乘：

$$
\left\langle q_f\left\lvert e^{-i\hat Ht}\right\lvert q_i\right\rangle
=\lim_{N\to\infty}\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{N/2}
\int\Bigl(\prod_{j=1}^{N-1}dq_j\Bigr)
\exp\Bigl(i\varepsilon\sum_{j=1}^{N}\Bigl[\frac{m}{2}\Bigl(\frac{q_j-q_{j-1}}{\varepsilon}\Bigr)^{2}-V(q_j)\Bigr]\Bigr).
$$

指数上的和是 $iS$ 的 Riemann 和：$(q_j-q_{j-1})/\varepsilon\to\dot q$、$\varepsilon\sum_j\to\int_0^t ds$。这就是 (2) 的第一个等号。

### 1.2 测度与归一化

中间点 $q_j$（$1\le j\le N-1$）作为第 $j$ 段终点与第 $j+1$ 段起点各出现一次，合并后每个内部点只积一次；两个端点各一次。对 $N-1$ 个中间位置积分、再取极限，就是 $\mathcal{D}q$ 的定义。

**两个必须记住的点**：

1. **$\mathcal{D}q$ 自带归一化**。因子 $(m/2\pi i\varepsilon)^{N/2}$ 是每片自由核各带一个 $(m/2\pi i\varepsilon)^{1/2}$ 乘出来的；它属于测度记号，不属于被积函数。漏掉它，系数和量纲都会错（见 §5 的自由粒子检验）。
2. **它不是 Lebesgue 测度**。“$\mathcal{D}q$”是“有限维积分取极限”的记号；实时间被积函数模长为 $1$，该极限只在分布意义下成立。$t\to-i\beta$ 之后每片是正的高斯权重，才得到通常的收敛积分（见 §3）。

---

## 2. 相空间形式

在单段核里插入动量完备性（[D06](D06-momentum-translation-stone.md) §4.3）$1\!\!1=\int dp\,\lvert p\rangle\langle p\rvert$，并用 [D06](D06-momentum-translation-stone.md) §4.2 的 $\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq}$。因为 $V(\hat q)$ 在 $q$ 基对角、$\hat p^{2}$ 在 $p$ 基对角：

$$
\begin{align}
\left\langle q_j\left\lvert e^{-i\varepsilon\hat H}\right\lvert q_{j-1}\right\rangle
&=e^{-i\varepsilon V(q_j)}
\int dp_j\,
\left\langle q_j\lvert p_j\right\rangle
e^{-i\varepsilon p_j^{2}/2m}
\left\langle p_j\lvert q_{j-1}\right\rangle\\
&=\int\frac{dp_j}{2\pi}\,
\exp\Bigl(ip_j(q_j-q_{j-1})-i\varepsilon\Bigl[\frac{p_j^{2}}{2m}+V(q_j)\Bigr]\Bigr).
\end{align}
$$

把 $N$ 段乘起来即得 (3)。这里每个 $p_j$ 带一个 $1/2\pi$；它与 (2) 中每片 $(m/2\pi i\varepsilon)^{1/2}$ 来源不同，**不能合并**。

**积掉动量回到 (2)。** 对 $p_j$ 配平方：

$$
\int\frac{dp_j}{2\pi}\,
e^{ip_j\Delta q-i\varepsilon p_j^{2}/2m}
=\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{1/2}
\exp\Bigl(\frac{im(\Delta q)^{2}}{2\varepsilon}\Bigr),
\qquad \Delta q\equiv q_j-q_{j-1}.
$$

再乘 $e^{-i\varepsilon V(q_j)}$，正是 §1 的单段核；连乘后回到 (2)。所以相空间形式与拉格朗日形式是同一个传播子的两种写法——“相空间写法是积掉动量前，坐标写法是积掉动量后”。

**两点边界**：一是取 $e^{-i\varepsilon V}e^{-i\varepsilon\hat p^{2}/2m}$ 的次序时 $V$ 取 $q_j$；若反过来则取 $q_{j-1}$，两者差 $O(\varepsilon^{2})$，极限相同。二是若 $H$ 含 $p$ 的非二次项，$p$ 积分不再高斯，“积掉动量”这一步不能显式完成——相空间形式更一般之处正在这里。

---

## 3. 欧氏化与热核

### 3.1 变量替换

令 $t=-i\beta$（$\beta$ 是虚时间总长度），并把实时间 $s$ 换成虚时间 $\tau$：$s=-i\tau$，$0\le\tau\le\beta$。则 $\frac{dq}{ds}=i\frac{dq}{d\tau}$，作用量逐项变成

$$
\begin{align}
iS[q]
&=i\int_0^t ds\Bigl[\frac{m}{2}\dot q^{2}-V(q)\Bigr]\\
&=i\int_0^\beta(-i\,d\tau)\Bigl[\frac{m}{2}\Bigl(i\frac{dq}{d\tau}\Bigr)^{2}-V(q)\Bigr]
=-\int_0^\beta d\tau\Bigl[\frac{m}{2}\Bigl(\frac{dq}{d\tau}\Bigr)^{2}+V(q)\Bigr]
\equiv-S_E[q].
\end{align}
$$

每片步长 $\varepsilon=t/N=-i\beta/N=-i\delta$，故每片因子

$$
\Bigl(\frac{m}{2\pi i\varepsilon}\Bigr)^{1/2}
=\Bigl(\frac{m}{2\pi\delta}\Bigr)^{1/2}
$$

是正实数。于是振荡权重 $e^{iS}$ 变成正权重 $e^{-S_E}$，这就是 (4)。

**自由粒子的核对。** 把 [D10](D10-hamiltonian.md) §6.1（6）的自由核中的 $t$ 换成 $-i\beta$：

$$
\sqrt{\frac{m}{2\pi it}}\;\longrightarrow\;\sqrt{\frac{m}{2\pi\beta}},
\qquad
\exp\Bigl(\frac{im(q_f-q_i)^{2}}{2t}\Bigr)\;\longrightarrow\;
\exp\Bigl(-\frac{m(q_f-q_i)^{2}}{2\beta}\Bigr),
$$

合起来正是 (5)。

### 3.2 这一步的含义

实时间被积函数 $e^{iS}$ 模长为 $1$，路径彼此抵消，积分只在分布意义下成立；转到虚轴后 $e^{-S_E}$ 让作用量大的路径被指数压掉，求和才收敛、才能算。算出来的 $K_E$ 是 $e^{-\beta\hat H}$ 的核，不是“另一个理论”。

**边界**：$K_E$ 与 (6)(7) 都是虚时间对象；要算实时间动力学（跃迁振幅、响应函数、谱函数、因果性）才需要把它解析延拓回实轴。有相互作用时欧氏路径积分是否存在、能否延拓，是构造性量子场论的问题；本卡只做有限维、高斯可算的情形。

---

## 4. 取迹、配分函数与能级展开

### 4.1 迹与基无关

对任意一组正交完备基，**定义** $\mathrm{Tr}\,\hat A\equiv\sum_n\langle n\lvert\hat A\lvert n\rangle$。取两组正交完备基 $\{\lvert n\rangle\}$、$\{\lvert m\rangle\}$，用两次完备性（[D02](D02-gelfand-maurin.md) §3）：

$$
\begin{align}
\sum_n\langle n\lvert\hat A\lvert n\rangle
&=\sum_{n,m}\langle n\lvert m\rangle\langle m\lvert\hat A\lvert n\rangle\\
&=\sum_{n,m}\langle m\lvert\hat A\lvert n\rangle\langle n\lvert m\rangle
=\sum_m\left\langle m\left\lvert\hat A\left(\sum_n\lvert n\rangle\langle n\rvert\right)\right\lvert m\right\rangle
=\sum_m\langle m\lvert\hat A\lvert m\rangle.
\end{align}
$$

中间用了 $\sum_n\lvert n\rangle\langle n\rvert=1\!\!1$ 与 $\langle n\lvert m\rangle=\overline{\langle m\lvert n\rangle}$；求和按绝对收敛理解（需要时要求 $\hat A$ 可迹）。因为两组基任意，**迹与基无关**。

取位置基（[D04](D04-position-eigen-equation.md) §3 的完备性换成积分、[D05](D05-functional-calculus-and-kernel.md) §3 的核语言）：

$$
\mathrm{Tr}\,\hat A=\sum_n\langle n\lvert\hat A\lvert n\rangle=\int dq\,\langle q\lvert\hat A\lvert q\rangle.
$$

**四条性质**：线性、$\mathrm{Tr}(\hat A\hat B)=\mathrm{Tr}(\hat B\hat A)$、正定（$\hat A\ge0\Rightarrow\mathrm{Tr}\hat A\ge0$）、相似不变。循环性在下文“把两端焊起来、切点可放在任意处”处用到。

### 4.2 闭合路径

由 §4.1，在位置基下取迹，再代入 (4)：

$$
\begin{align}
Z(\beta)=\mathrm{Tr}\,e^{-\beta\hat H}
&=\int dq_0\,\left\langle q_0\left\lvert e^{-\beta\hat H}\right\lvert q_0\right\rangle\\
&=\int dq_0\int_{q(0)=q_0}^{q(\beta)=q_0}\mathcal{D}q\,e^{-S_E[q]}\\
&\equiv\oint_{q(0)=q(\beta)}\mathcal{D}q\,e^{-S_E[q]}.
\end{align}
$$

**“闭合”不是新假设**：取迹要求端点相同（$q_i=q_f$），再对起点积分。用离散化看最清楚：$q_N=q_0$ 把第 $N$ 段接回第 $1$ 段，$\prod_{j=1}^{N-1}dq_j$ 并成 $\prod_{j=0}^{N-1}dq_j$。**端点条件不是 $q(0)=q(\beta)=0$，也不是自由端点，而是周期 $q(0)=q(\beta)$，且闭合点要积分。**

### 4.3 能量表象与连续谱

若 $\hat H$ 的谱离散、本征值为 $E_n$，由函数演算（[D05](D05-functional-calculus-and-kernel.md) §1.3）

$$
e^{-\beta\hat H}=\sum_n e^{-\beta E_n}\lvert n\rangle\langle n\rvert,
$$

再取迹，即得 (7)。

若谱连续，设 $P(\cdot)$ 为 $\hat H$ 的投影值测度（[D01](D01-spectral-theorem.md) §0 记作 $E(\cdot)$）。定义

$$
\mu_q(B)\equiv\langle q\lvert P(B)\lvert q\rangle,
\qquad
N(B)\equiv\mathrm{Tr}\,P(B)=\int dq\,\mu_q(B).
$$

由函数演算 $e^{-\beta\hat H}=\int e^{-\beta E}\,dP(E)$，

$$
Z(\beta)=\int dq\int e^{-\beta E}\,\langle q\lvert dP(E)\lvert q\rangle
=\int e^{-\beta E}\,dN(E).
$$

$N(B)$ 是计入简并的**迹测度**（态密度）：离散谱时 $P(B)=\sum_{E_n\in B}\lvert n\rangle\langle n\rvert$，于是 $\mu_q(B)=\sum_{E_n\in B}\lvert\psi_n(q)\rvert^{2}$，代回正是 (7)。有限体积下 (6)(7) 与连续谱写法给出同一个数；无限体积时 $Z$ 按体积发散，只能取单位体积量或比值。

**几种写法何时用**：谱已知时用 (7)；作用量简单而谱未知时用 (6) 的闭合路径；核有闭式时用 $\int dq\,K_E(q,q;\beta)$；连续谱用 $\int e^{-\beta E}\,dN(E)$。

---

## 5. 自由粒子

$V=0$，用 (5) 取 $q_f=q_i=q$，再对 $q$ 积分：

$$
\begin{align}
Z(\beta)
&=\int dq\,K_E(q,q;\beta)
=\int_0^L dq\,\sqrt{\frac{m}{2\pi\beta}}\\
&=L\sqrt{\frac{m}{2\pi\beta}}=\frac{L}{\lambda_T},
\qquad
\lambda_T\equiv\sqrt{\frac{2\pi\beta}{m}}.
\end{align}
$$

这里用长度 $L$ 的盒子把体积正规化；$\lambda_T$ 是热波长，量度粒子在虚时间 $\beta$ 内能扩散的距离。$\beta$ 大（低温）则 $\lambda_T$ 大，$\beta$ 小（高温）则 $\lambda_T$ 小。

**边界项**：严格说，硬壁盒中的 $Z=\sum_n e^{-\beta E_n}$ 与 $L/\lambda_T$ 相差相对 $O(\lambda_T/L)$ 的边界项（周期边界时为指数小量）；上式给的是 $L\gg\lambda_T$ 的领头项。$L\to\infty$ 时 $Z$ 线性发散，物理量要看单位体积量或比值。

---

## 6. 谐振子

$V=\frac12m\omega^{2}q^{2}$。此时离散化的欧氏作用量是二次型，配分函数是一个循环三对角高斯积分。

### 6.1 离散作用量与循环矩阵

应用 §4 中 $S_E$ 的离散化版本（$\delta=\beta/N$）：

$$
\begin{align}
S_E[q_0,\dots,q_N]
&=\sum_{k=1}^{N}\delta\Bigl[\frac{m}{2}\Bigl(\frac{q_k-q_{k-1}}{\delta}\Bigr)^{2}+\frac12m\omega^{2}q_k^{2}\Bigr]\\
&=\frac12\sum_{k=1}^{N}\Bigl[b\,q_{k-1}^{2}-2b\,q_{k-1}q_k+(b+\delta m\omega^{2})q_k^{2}\Bigr],
\qquad b\equiv\frac{m}{\delta}.
\end{align}
$$

记 $a\equiv2b+\delta m\omega^{2}$。对 $k$ 求和后中间点各贡献两次、两个端点各一次，得 $(N+1)\times(N+1)$ 三对角矩阵 $\mathbf B$：

$$
\mathbf B=
\begin{pmatrix}
b&-b&&&\\
-b&a&-b&&\\
&\ddots&\ddots&\ddots&\\
&&-b&a&-b\\
&&&-b&a-b
\end{pmatrix},
\qquad
S_E=\frac12\mathbf q^{T}\mathbf B\,\mathbf q,
\quad
\mathbf q=(q_0,\dots,q_N)^{T}.
$$

取迹令 $q_N=q_0$：两端对角元合并为 $a$；第 $N$ 段的交叉项 $-b\,q_{N-1}q_N$ 变成 $-b\,q_{N-1}q_0$，即角元。于是得到 $N\times N$ 循环三对角矩阵

$$
\mathbf A=
\begin{pmatrix}
a&-b&&&-b\\
-b&a&-b&&\\
&\ddots&\ddots&\ddots&\\
&&-b&a&-b\\
-b&&&-b&a
\end{pmatrix},
\qquad
S_E=\frac12\mathbf q^{T}\mathbf A\,\mathbf q,
\quad
\mathbf q=(q_0,\dots,q_{N-1})^{T}\quad(N>2).
$$

边界情形单独写出：

$$
\mathbf A_{2\times2}=
\begin{pmatrix}
a&-2b\\
-2b&a
\end{pmatrix},
\qquad
\mathbf A_{1\times1}=\delta m\omega^{2}.
$$

对 $N>2$，非零分量为 $A_{kk}=a$、$A_{k,k\pm1}=-b$、$A_{0,N-1}=A_{N-1,0}=-b$。

由 (6) 的离散化，$N$ 段配分函数为

$$
\begin{align}
Z_N
&=\Bigl(\frac{m}{2\pi\delta}\Bigr)^{N/2}
\int\Bigl(\prod_{k=0}^{N-1}dq_k\Bigr)
e^{-\frac12\mathbf q^{T}\mathbf A\,\mathbf q}\\
&=\Bigl(\frac{m}{2\pi\delta}\Bigr)^{N/2}
\frac{(2\pi)^{N/2}}{\sqrt{\det\mathbf A}}
=\Bigl(\frac{m}{\delta}\Bigr)^{N/2}\frac{1}{\sqrt{\det\mathbf A}},
\end{align}
$$

最后一步是正定矩阵的 $N$ 维高斯积分（$\mathbf A$ 的正定性见 §6.2）。

### 6.2 本征值与本征矢

试 $v_k=z^{k}$。由 $(\mathbf A\mathbf v)_k=a v_k-b v_{k+1}-b v_{k-1}$，得

$$
a-b(z+z^{-1})=\lambda.
$$

周期条件 $v_{k+N}=v_k$ 给出 $z^{N}=1$，于是 $z_j=e^{2\pi i j/N}$（$j=0,\dots,N-1$），

$$
\lambda_j=a-2b\cos\frac{2\pi j}{N}
=\frac{4m}{\delta}\Bigl[\sin^{2}\frac{\pi j}{N}+s^{2}\Bigr],
\qquad
s\equiv\frac{\delta\omega}{2},
\qquad
v_k^{(j)}=e^{2\pi ijk/N}.
$$

$\lambda_j\ge\frac{4m}{\delta}s^{2}=\delta m\omega^{2}>0$，故 $\mathbf A$ 正定，上面的高斯积分成立。$N=1$ 时 $\mathbf A=\delta m\omega^{2}$，公式给出 $\lambda_0=\delta m\omega^{2}$；$N=2$ 时直接对角化 $\mathbf A$ 得 $a\mp2b$，也与公式的 $j=0,1$ 一致。

### 6.3 行列式

由 $\lambda_j$ 的表达式，

$$
\det\mathbf A=\prod_{j=0}^{N-1}\lambda_j
=\Bigl(\frac{4m}{\delta}\Bigr)^{N}\prod_{j=0}^{N-1}\Bigl[\sin^{2}\frac{\pi j}{N}+s^{2}\Bigr].
$$

用 $\cosh2\theta\equiv1+2s^{2}$（$\theta>0$）把括号写成

$$
\sin^{2}\frac{\pi j}{N}+s^{2}
=\frac12\Bigl[\cosh2\theta-\cos\frac{2\pi j}{N}\Bigr].
$$

取 $w\equiv e^{2\theta}$、$\zeta\equiv e^{2\pi i/N}$，则

$$
\cosh2\theta-\cos\frac{2\pi j}{N}
=\frac{1}{2w}(w-\zeta^{j})(w-\zeta^{-j}),
\qquad
\prod_{j=0}^{N-1}(w-\zeta^{j})=w^{N}-1
$$

（单位根 $\zeta^{j}$ 跑遍 $N$ 次单位根）。代回：

$$
\begin{align}
\det\mathbf A
&=\Bigl(\frac{2m}{\delta}\Bigr)^{N}\prod_{j=0}^{N-1}\Bigl[\cosh2\theta-\cos\frac{2\pi j}{N}\Bigr]\\
&=\Bigl(\frac{m}{\delta w}\Bigr)^{N}(w^{N}-1)^{2}\\
&=\Bigl(\frac{m}{\delta}\Bigr)^{N}\bigl(w^{N}-2+w^{-N}\bigr)
=2\Bigl(\frac{m}{\delta}\Bigr)^{N}\bigl(\cosh2N\theta-1\bigr).
\end{align}
$$

于是

$$
Z_N=\frac{1}{\sqrt{2\bigl(\cosh2N\theta-1\bigr)}}
=\frac{1}{2\sinh(N\theta)}.
$$

### 6.4 取极限与能谱

$N\to\infty$ 时 $\delta=\beta/N\to0$，$\theta=\operatorname{arsinh}\frac{\delta\omega}{2}\simeq\frac{\delta\omega}{2}$，故 $N\theta\to\beta\omega/2$：

$$
Z_{\mathrm{osc}}
=\lim_{N\to\infty}Z_N
=\frac{1}{2\sinh(\beta\omega/2)}
=\frac{e^{-\beta\omega/2}}{1-e^{-\beta\omega}}
=\sum_{n\ge0}e^{-\beta\omega(n+1/2)}.
$$

对照 (7) 读出

$$
E_n=\omega\Bigl(n+\frac12\Bigr).
$$

**路径积分反过来给出了能谱。** 这是二次型作用量（高斯积分）可精确计算的直接结果；有相互作用时一般没有闭式。

---

## 7. 温度 = 欧氏周期倒数

### 7.1 逆温度的识别

正则配分函数按定义是 $Z=\mathrm{Tr}\,e^{-\beta\hat H}$、$\beta=1/(k_BT)$；取 $k_B=1$ 即 $\beta=1/T$。**(7) 正是这个表达式**，所以 (7) 中的 $\beta$ 是逆温度。量纲分析只给出 $\beta\propto1/T$；系数 $1$ 由玻尔兹曼权重 $e^{-\beta E}$ 的定义固定。

### 7.2 同一个参数

在 (7) 里，$\beta$ 是**逆温度**；在 (6) 里，$\beta$ 是**虚时间 $\tau$ 的周期**（欧氏圆的周长）：取迹的端点条件是 $q(0)=q(\beta)$，等价于 $q(\tau+\beta)=q(\tau)$。两者是同一个参数，于是

$$
\text{温度}\ \longleftrightarrow\ \frac{1}{\text{欧氏时间周期}}.
$$

低温 $\leftrightarrow$ 长周期、高温 $\leftrightarrow$ 短周期。用 (8) 的谐振子检验：

$$
\beta\to\infty:\ Z_{\mathrm{osc}}\simeq e^{-\beta\omega/2}\ \text{（基态主导）},
\qquad
\beta\to0:\ Z_{\mathrm{osc}}\simeq\frac{1}{\beta\omega}\ \text{（能级被热运动抹平）}.
$$

弯曲时空中的下游结论是：近视界欧氏几何要消掉锥奇点，只能把虚时间卷成周期 $\beta=2\pi/\kappa$（$\kappa$ 为表面引力）——这是 Hawking 温度的几何来源。

---

## 8. 一致性检验

| 检验 | 结果 |
|---|---|
| 自由核 | (5) 与 [D10](D10-hamiltonian.md) §6.1 的自由核在 $t=-i\beta$ 一致 ✅ |
| 合成律 | $\int dq'\,K_E(q_f,q';\beta_2)K_E(q',q_i;\beta_1)=K_E(q_f,q_i;\beta_1+\beta_2)$（[D10](D10-hamiltonian.md) 的群律 + 高斯卷积）✅ |
| 取迹 | $\int dq\,K_E(q,q;\beta)$ 与 (6) 的闭合路径相同 ✅ |
| 能量表象 | (6) 与 (7) 同源，自由粒子的 $Z$ 由两种写法给出同一个数 ✅ |
| 自由粒子 | 结果 $L/\lambda_T$ 的 $\beta^{-1/2}$ 幂次依赖 $\mathcal{D}q$ 的归一化；丢掉它量纲与系数都不对 ✅ |
| 谐振子 | (8) 的极限 $\beta\to\infty,\ 0$ 与 (7) 的能级求和一致 ✅ |
| 相空间 | 对 $p$ 配平方积分回到 (2) ✅ |
| 量纲 | $K_E$ 的量纲是长度$^{-1}$（$\hbar=1$），$Z$ 无量纲 ✅ |

---

## 9. 边界

1. **Trotter 分裂的适用条件。** 动能是 $\hat p$ 的二次型、位能只依赖 $\hat q$；两者都无界，拆分只在适当定义域内形式成立。若 $H$ 含 $\hat p$ 的非二次项，坐标形式要重新讨论排序（相空间形式仍在）；若动能含 $q$（弯曲空间），会出现额外的测度修正。
2. **等式是极限。** 每片 $O(\varepsilon^{2})$ 的误差累加为 $O(t\varepsilon)$，取 $N\to\infty$ 才消失；不能把 (2) 当成有限 $N$ 的恒等式。
3. **$\mathcal{D}q$ 不是 Lebesgue 测度。** 实时间积分只在分布意义下成立；欧氏化后正权重才给出通常的（极限）积分。
4. **迹需要可迹性。** $\hat H$ 有下界只保证 $e^{-\beta\hat H}$ 有界；要断言可迹还需离散谱、有限体积或足够快的衰减。有限体积下自由粒子的 $Z$ 有限；$L\to\infty$ 时按体积发散。
5. **连续谱的“谱”要带重数。** (7) 假定离散且简单；有简并时 $Z=\sum_n g_n e^{-\beta E_n}$；连续谱用 $dN(E)$。
6. **温度的身份是统计力学的输入。** $\beta=1/(k_BT)$ 不是从路径积分推出来的，而是把 $e^{-\beta\hat H}$ 认作正则系综的配分函数；无需解释“为什么平衡态长这样”（属统计力学基础）。
7. **只算欧氏侧。** $K_E$ 与 $Z$ 是虚时间对象；解析延拓回实时间（跃迁振幅、响应、谱函数）是另一类问题，不在本卡。
8. **单粒子、非相对论、定常 $\hat H$。** 多自由度、场论、弯曲时空与含时 $\hat H$ 都在本卡之外；相互作用的多体情形测度与收敛需重新定义。
9. **高斯可算不等于一般可算。** 自由粒子、谐振子之所以有闭式，是因为作用量是二次型；一般 $V$ 没有闭式，只能用半经典、微扰或数值（属下游）。
10. **盒子的边界条件。** 自由粒子的 $L/\lambda_T$ 是 $L\gg\lambda_T$ 的领头项；硬壁边界修正 $O(\lambda_T/L)$，周期边界为指数小量。

---

## 10. 自检

- [ ] 写出切片、Trotter 截断与 $N\to\infty$ 的三步，并说明误差为什么是 $O(t\varepsilon)$
- [ ] 说明 $\mathcal{D}q$ 的每片归一化因子从哪里来；漏掉它会错在哪
- [ ] 插入动量完备性推出相空间形式，再积掉 $p$ 回到坐标形式；指出 $O(\varepsilon^{2})$ 排序差别
- [ ] 写出 $t=-i\beta$ 下的 $S_E$ 与每片因子的变化，并核对自由核
- [ ] 证明迹与基无关，并写出位置基下的 $\int dq\,\langle q\lvert\hat A\lvert q\rangle$
- [ ] 从取迹推出闭合路径；说明端点条件为什么是周期而不是零
- [ ] 从 $e^{-\beta\hat H}$ 的谱分解推出 (7)；写出连续谱的 $dN(E)$ 版本
- [ ] 完成自由粒子的 $Z=L/\lambda_T$，说出盒子的作用与边界修正
- [ ] 对谐振子：写出 $\mathbf B$ 与 $\mathbf A$ 的差别、本征值、用单位根求 $\det\mathbf A$、取极限得 (8)
- [ ] 指出 $\beta$ 的两种身份，并解释 $\beta\to0,\infty$ 的物理含义
- [ ] 指出本卡哪一步是物理输入（不是推导）
