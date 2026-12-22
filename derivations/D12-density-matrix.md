# D12 · 密度矩阵与热力学

> 建档 2026-11-08 · 上游：[D01](D01-spectral-theorem.md)、[D03](D03-born-rule.md)、[D05](D05-functional-calculus-and-kernel.md)、[D10](D10-hamiltonian.md)、[D11](D11-path-integral.md)
> 下游：[D13](D13-symmetry-generators-conservation.md)
> 本卡覆盖文章 D12 的全部内容：密度算子与混合态、迹形式的 Born 规则、von Neumann 方程、吉布斯热平衡假设、von Neumann 熵及其谱展开、由配分函数读出的 $F,E,S$、谐振子检验、热密度核与热退相干。$Z=\mathrm{Tr}\,e^{-\beta\hat H}$ 与欧氏热核见 [D11](D11-path-integral.md) §4。
> 约定：$\hbar=1$；涉及温度时 $k_B=1$，故 $\beta=1/T$。

---

## 0. 命题

取 $\beta>0$，并设 $Z(\beta)=\mathrm{Tr}\,e^{-\beta\hat H}\in(0,\infty)$。用经典概率 $p_i$ 混合单位纯态 $\lvert\psi_i\rangle$，定义密度算子

$$
\hat\rho=\sum_i p_i\lvert\psi_i\rangle\langle\psi_i\rvert,
\qquad p_i\ge0,\qquad \sum_i p_i=1.\tag{1}
$$

本卡证明以下结论：

1. $\hat\rho$ 是迹为 $1$ 的正算子，其非零谱是有限重、可数离散的本征值；在谱分解下，**纯态当且仅当 $\mathrm{Tr}[\hat\rho^2]=1$**；任意正交基下的矩阵 $(\rho_{mn})$ 就是密度矩阵。
2. 混合态的 Born 规则与期望值是
   $$
   p(B)=\mathrm{Tr}\bigl(\hat\rho E(B)\bigr),
   \qquad
   \langle\hat A\rangle=\mathrm{Tr}\bigl(\hat\rho\hat A\bigr);
   $$
   这是 [D03](D03-born-rule.md) §1 对系综的线性延拓，不是新公理。
3. 由 [D10](D10-hamiltonian.md) 的酉演化得到 $\hat\rho(t)=\hat U(t)\hat\rho(0)\hat U^\dagger(t)$ 与 **von Neumann 方程** $i\partial_t\hat\rho=[\hat H,\hat\rho]$；酉演化保持纯度。
4. 热平衡的**吉布斯假设**为
   $$
   \hat\rho_\beta=\frac{e^{-\beta\hat H}}{Z(\beta)}.
   $$
   它不是酉演化推出的定理；其平稳性由 $[\hat H,\hat\rho_\beta]=0$ 与 (12) 给出。若额外假设最大熵原理，它可由变分导出（路径 B）。
5. **von Neumann 熵**定义为 $S_{\mathrm{vN}}(\hat\rho):=-\mathrm{Tr}(\hat\rho\ln\hat\rho)$，其谱展开为 $-\sum_a\lambda_a\ln\lambda_a$；后者是本征值概率分布的香农熵。
6. 取 $k_B=1$、$\beta=1/T$，由同一个 $\ln Z$ 及其一阶导数给出
   $$
   F=-\frac1\beta\ln Z,\qquad
   E=-\partial_\beta\ln Z=\langle\hat H\rangle_{\hat\rho_\beta},\qquad
   S=\beta(E-F)=-\mathrm{Tr}\bigl(\hat\rho_\beta\ln\hat\rho_\beta\bigr),
   $$
   并满足 $-\partial_T F=S$、$E=F+TS$。
7. 位置表象热密度核为 $\rho(q,q';\beta)=K_E(q,q';\beta)/Z(\beta)$；自由粒子的核在热波长 $\lambda_T$ 之外压低非对角相干项。谐振子 $Z_{\mathrm{osc}}$ 给出 $F,E,S$ 与纯度 $\tanh x<1$ 的精确检验。

---

## 1. 密度算子：定义、谱与纯度

### 1.1 从纯态系综到密度算子

统计制备、热平衡以及只保留一个子系统的情形，都不能由单一射线完整描述。以经典概率 $p_i$ 制备单位纯态 $\lvert\psi_i\rangle$（$i$ 可数），密度算子由 (1) 定义。无限维时按迹范数收敛；每一项的迹范数为 $p_i$，而 $\sum_i p_i=1$，故收敛自动成立。

由 [D03](D03-born-rule.md) §2.2 的单位归一化以及 [D11](D11-path-integral.md) §4 的“迹是对角元之和”，

$$
\begin{align}
\mathrm{Tr}\hat\rho
&=\sum_i p_i\,\mathrm{Tr}\bigl(\lvert\psi_i\rangle\langle\psi_i\rvert\bigr)
=\sum_i p_i\langle\psi_i\vert\psi_i\rangle
=\sum_i p_i=1,\\
\langle\phi\vert\hat\rho\vert\phi\rangle
&=\sum_i p_i\bigl\lvert\langle\phi\vert\psi_i\rangle\bigr\rvert^2\ge0,
\qquad
\hat\rho^\dagger=\hat\rho.
\end{align}\tag{2}
$$

所以 $\hat\rho$ 是迹为 $1$ 的正算子。

### 1.2 非零谱的离散性

把迹为 $1$ 看成总权重：固定 $\varepsilon>0$，考察谱值 $\ge\varepsilon$ 的部分。若这里有无穷多个互相正交的方向，取 $N>1/\varepsilon$ 个；每个方向至少贡献 $\varepsilon$ 的权重，总迹就至少为 $N\varepsilon>1$，与 $\mathrm{Tr}\hat\rho=1$ 矛盾。因此，对任意正阈值 $\varepsilon>0$，大于 $\varepsilon$ 的非零本征值只有有限多个，故密度算子的非零谱是可数多个有限重本征值，是离散谱。

更一般地，若 $\mathrm{Tr}\hat\rho=M<\infty$，则阈值 $\varepsilon$ 以上至多有 $M/\varepsilon$ 个互相正交的方向，其余论证不变。

由 [D01](D01-spectral-theorem.md) §0 的谱定理，在 $\hat\rho$ 的本征基下得到

$$
\hat\rho=\sum_a\lambda_a\lvert a\rangle\langle a\rvert,
\qquad
\lambda_a>0,
\qquad
\sum_a\lambda_a=1.\tag{3}
$$

这里 $\lambda_a$ 是非零本征值；零本征值不计入求和，在 $\ker\hat\rho$ 上两边都为零。

### 1.3 纯度判据与纯态射线

由 (3) 计算

$$
\begin{align}
\mathrm{Tr}[\hat\rho^2]
&=\mathrm{Tr}\left(\sum_{a,b}\lambda_a\lambda_b
\lvert a\rangle\langle a\vert b\rangle\langle b\vert\right)\\
&=\mathrm{Tr}\left(\sum_a\lambda_a^2\lvert a\rangle\langle a\rvert\right)
=\sum_a\lambda_a^2
\le\left(\sum_a\lambda_a\right)^2=1.
\end{align}\tag{4}
$$

因此

$$
\mathrm{Tr}[\hat\rho^2]=1
\iff
\sum_a\lambda_a^2=\left(\sum_a\lambda_a\right)^2=1
\iff
\lambda_i\lambda_j=0\ (i\ne j),\quad \sum_a\lambda_a=1
\iff
\exists a:\ \lambda_a=1,\ \text{其余 }\lambda_b=0.
$$

于是**纯态当且仅当 $\mathrm{Tr}[\hat\rho^2]=1$**；混合态满足 $\mathrm{Tr}[\hat\rho^2]<1$。纯态时唯一的非零本征方向给出一个纯态射线；其单位代表元 $\lvert\psi\rangle$ 满足

$$
\hat\rho=\lvert a\rangle\langle a\rvert=\lvert\psi\rangle\langle\psi\rvert,
\qquad
\lvert e^{i\theta}\psi\rangle\langle e^{i\theta}\psi\rvert
=\lvert\psi\rangle\langle\psi\rvert,
$$

与 [D03](D03-born-rule.md) §2.1 的射线结构一致。

这里 $a$ 与 $\psi_i$ 角色不同：$\lvert a\rangle$ 是 (3) 的本征基标签，$\lvert\psi_i\rangle$ 是 (1) 的系综分量标签，不要求两两正交。纯态时二者由唯一本征方向对应；一般混合态没有这种一一对应——$a$ 标记本征方向，$\psi_i$ 只是不唯一的系综分解。

### 1.4 任意基下的密度矩阵

在任一正交基 $\{\lvert m\rangle\}$ 下，

$$
\hat\rho=\sum_{m,n}\rho_{mn}\lvert m\rangle\langle n\rvert,
\quad
\rho_{mn}=\langle m\vert\hat\rho\vert n\rangle,
\quad
\rho_{mn}^*=\rho_{nm},
\quad
\rho_{nn}\ge0,
\quad
\sum_n\rho_{nn}=1.\tag{5}
$$

矩阵 $(\rho_{mn})$ 就是该基下的**密度矩阵**。对角元 $\rho_{nn}$ 是基测量 $\{\lvert n\rangle\langle n\rvert\}$ 的概率；非对角元是基间的相干项，它不被只看对角元的概率分布记录。

---

## 2. 混合态的 Born 规则与密度矩阵

### 2.1 概率与期望值的迹公式

对 (1) 的每一支纯态使用 [D03](D03-born-rule.md) §1 (3)，再对 $i$ 求和：

$$
\begin{align}
p(B)
&=\sum_i p_i\langle\psi_i\vert E(B)\vert\psi_i\rangle\\
&=\sum_i p_i\,\mathrm{Tr}\bigl(\lvert\psi_i\rangle\langle\psi_i\vert E(B)\bigr)\\
&=\mathrm{Tr}\left(\sum_i p_i\lvert\psi_i\rangle\langle\psi_i\vert\,E(B)\right)
=\mathrm{Tr}\bigl(\hat\rho E(B)\bigr).
\end{align}\tag{6}
$$

对 $i$ 的求和可以移入迹内，是因为左侧各项绝对值之和不超过 $\sum_i p_i=1$。

若系综退化为单支纯态（$p_i$ 只有一个为 $1$），(6)–(7) 退回 [D03](D03-born-rule.md)；一般纯态密度算子则由 (3) 只有一个非零 $\lambda_a=1$ 刻画。混合态的期望值同理为

$$
\begin{align}
\langle\hat A\rangle
&=\int_{\sigma(\hat A)}\lambda\,dp(\lambda)\\
&=\int_{\sigma(\hat A)}\lambda\,\mathrm{Tr}\bigl(\hat\rho\,dE(\lambda)\bigr)\\
&=\mathrm{Tr}\left(\hat\rho\int_{\sigma(\hat A)}\lambda\,dE(\lambda)\right)
=\mathrm{Tr}\bigl(\hat\rho\hat A\bigr).
\end{align}\tag{7}
$$

若 $\hat A$ 有界，迹与谱积分可交换，则 (7) 是定理；若 $\hat A$ 无界，则不再保证可交换，此时可在 [D03](D03-born-rule.md) §3 的可积条件下把右侧标量积分作为混合态期望的定义，最后一项 $\mathrm{Tr}(\hat\rho\hat A)$ 只是该定义的记号，不能无条件当作普通算子迹。

**混合态的 Born 规则不是新公理**，而是纯态 Born 规则对系综的线性延拓。

### 2.2 二维例子：相干与经典混合

取正交归一基 $\{\lvert1\rangle,\lvert2\rangle\}$，令 $\lvert\pm\rangle=(\lvert1\rangle\pm\lvert2\rangle)/\sqrt2$，设

$$
\begin{align}
\hat\rho_+
&=\lvert+\rangle\langle+\rvert
=\frac12\begin{pmatrix}1&1\\1&1\end{pmatrix},\\
\hat\rho_{\mathrm{mix}}
&=\frac12\bigl(\lvert1\rangle\langle1\rvert+\lvert2\rangle\langle2\rvert\bigr)
=\frac12\begin{pmatrix}1&0\\0&1\end{pmatrix}.
\end{align}\tag{8}
$$

两者在对角基下的概率都是各占 $1/2$。取自伴算子

$$
\hat A=\lvert1\rangle\langle2\rvert+\lvert2\rangle\langle1\rvert
=\begin{pmatrix}0&1\\1&0\end{pmatrix}.
$$

由 (7)，

$$
\langle\hat A\rangle_+=\mathrm{Tr}(\hat\rho_+\hat A)=1,
\qquad
\langle\hat A\rangle_{\mathrm{mix}}=\mathrm{Tr}(\hat\rho_{\mathrm{mix}}\hat A)=0.\tag{9}
$$

差别全在非对角元：$\hat A$ 只对相干项敏感。同一个 $\hat\rho_{\mathrm{mix}}$ 还可以写成另一分解

$$
\begin{align}
\hat\rho_{\mathrm{mix}}
&=\frac12\bigl(\lvert+\rangle\langle+\rvert+\lvert-\rangle\langle-\rvert\bigr)\\
&=\frac14\left[
\begin{pmatrix}1&1\\1&1\end{pmatrix}
+\begin{pmatrix}1&-1\\-1&1\end{pmatrix}\right]
=\frac12\begin{pmatrix}1&0\\0&1\end{pmatrix}.
\end{align}\tag{10}
$$

对比 (8) 和 (10)，同一个密度算子可以有不同纯态系综分解；密度算子固定的是全部测量统计，不是“实际是哪一列纯态”。

---

## 3. 密度算子的演化

把 (1) 中的每支纯态按 [D10](D10-hamiltonian.md) §1 演化，记 $\lvert\psi_i(t)\rangle=\hat U(t)\lvert\psi_i(0)\rangle$，则

$$
\begin{align}
\hat\rho(t)
&=\sum_i p_i\lvert\psi_i(t)\rangle\langle\psi_i(t)\rvert\\
&=\hat U(t)\left(\sum_i p_i\lvert\psi_i(0)\rangle\langle\psi_i(0)\rvert\right)\hat U^\dagger(t)\\
&=\hat U(t)\hat\rho(0)\hat U^\dagger(t).
\end{align}\tag{11}
$$

对 $t$ 求导并记 $\hat\rho(0)=\hat\rho_0$，由 $\hat U=e^{-i\hat Ht}$ 得

$$
\begin{align}
i\partial_t\hat\rho
&=i\Bigl[(\partial_t\hat U)\hat\rho_0\hat U^\dagger
+\hat U\hat\rho_0(\partial_t\hat U^\dagger)\Bigr]\\
&=i\Bigl[(-i\hat H)\hat U\hat\rho_0\hat U^\dagger
+\hat U\hat\rho_0(i\hat U^\dagger\hat H)\Bigr]\\
&=\hat H\hat\rho-\hat\rho\hat H
=[\hat H,\hat\rho].
\end{align}\tag{12}
$$

这就是 **von Neumann 方程**；它是 [D10](D10-hamiltonian.md) §2 的薛定谔方程在混合态上的对应式，不是新公设。

酉演化保持纯度：

$$
\begin{align}
\mathrm{Tr}[\hat\rho(t)^2]
&=\mathrm{Tr}\bigl(\hat U\hat\rho_0\hat U^\dagger
\hat U\hat\rho_0\hat U^\dagger\bigr)
=\mathrm{Tr}[\hat\rho_0^2].
\end{align}\tag{13}
$$

由 (4) 的纯度范围 $0\le\mathrm{Tr}[\hat\rho^2]\le1$，孤立系统的酉演化不能把纯态变成混合态，也不能改变混合度。这正说明热平衡的混合性不能由 [D10](D10-hamiltonian.md) 单独产生。由 (12)，$\partial_t\hat\rho=0$ 当且仅当 $[\hat H,\hat\rho]=0$。

---

## 4. 热平衡：吉布斯假设与最大熵路径

### 4.1 路径 A：吉布斯假设

[D11](D11-path-integral.md) §4 给出 $Z(\beta)=\mathrm{Tr}\,e^{-\beta\hat H}$，§7 把 $\beta$ 认作逆温度 $1/T$。把这些量组装成态，需要 (14) 的 **吉布斯假设**：

$$
\hat\rho_\beta=\frac{e^{-\beta\hat H}}{Z(\beta)}.\tag{14}
$$

它不是从 (11) 推出的；在 [D10](D10-hamiltonian.md) 的孤立酉演化下，纯度守恒已由 (13) 给出。$Z$ 的作用是归一化：

$$
\mathrm{Tr}\hat\rho_\beta
=\frac{1}{Z}\mathrm{Tr}\,e^{-\beta\hat H}=1,
$$

并由正性与自伴性得 $\hat\rho_\beta\ge0$、$\hat\rho_\beta^\dagger=\hat\rho_\beta$。由 [D05](D05-functional-calculus-and-kernel.md) §2.1 的 (9)，$\hat H$ 与 $e^{-\beta\hat H}$ 对易，故 $[\hat H,\hat\rho_\beta]=0$，再由 (12) 得 $\partial_t\hat\rho_\beta=0$。这些是相容性检验，不是由平稳性反推出吉布斯态。

若 $\hat H$ 有离散谱，取 [D11](D11-path-integral.md) §4 的能量基 $\lvert n,a\rangle$（$a$ 标记简并），则

$$
\begin{align}
\hat\rho_\beta
&=\frac{1}{Z}e^{-\beta\hat H}
=\frac{1}{Z}\sum_{n,a}e^{-\beta E_n}\lvert n,a\rangle\langle n,a\rvert.
\end{align}\tag{15}
$$

这是“未归一的玻尔兹曼权重 $e^{-\beta E_n}$ 除以 $Z$”的密度矩阵形式；若多个能级以非零权重出现，它就是混合态。其纯度为

$$
\mathrm{Tr}[\hat\rho_\beta^2]
=\frac{\mathrm{Tr}\,e^{-2\beta\hat H}}{Z(\beta)^2}
=\frac{Z(2\beta)}{Z(\beta)^2},\tag{16}
$$

其中 $Z(2\beta)=\mathrm{Tr}\,e^{-2\beta\hat H}$。在有限温度且热量分布在不止一个能级时，此值小于 $1$。

吉布斯态的物理位置必须说清楚：它是“系统与热库接触、只看系统”时的正则统计假设；热库、粗粒化以及 $e^{-\beta\hat H}$ 为什么是平衡权重，主文不以之为 D00–D11 的定理。正文推导只用 (14) 作为统计输入；下面补充的最大熵变分，只在额外采用最大熵原理时给出一个可选的刻画。

### 4.2 路径 B：最大熵变分（可选）

若在 (14) 之外再采用最大熵原理：在固定平均能量 $E=\mathrm{Tr}(\hat\rho\hat H)$ 与归一化 $\mathrm{Tr}\hat\rho=1$ 的密度算子中，**熵** $S_{\mathrm{vN}}(\hat\rho)$ 就是 **von Neumann 熵**：

$$
S_{\mathrm{vN}}(\hat\rho):=-\mathrm{Tr}\bigl(\hat\rho\ln\hat\rho\bigr).\tag{17}
$$

这里约定零本征值对熵的贡献为零，即 $0\ln0=0$。由谱分解 (3) 与函数演算（[D05](D05-functional-calculus-and-kernel.md) §1），

$$
\begin{align}
S_{\mathrm{vN}}(\hat\rho)
&=-\mathrm{Tr}\bigl(\hat\rho\ln\hat\rho\bigr)\\
&=-\mathrm{Tr}\left(\sum_a\lambda_a\ln\lambda_a\;\lvert a\rangle\langle a\rvert\right)\\
&=-\sum_a\lambda_a\ln\lambda_a\,\mathrm{Tr}(\lvert a\rangle\langle a\rvert)
=-\sum_a\lambda_a\ln\lambda_a.
\end{align}\tag{18}
$$

式 (18) 是 von Neumann 熵的谱展开形式，也就是本征值概率分布的香农熵；它不是新的独立物理量。

平衡态使其取驻值，于是对与 (17) 相关的拉格朗日泛函

$$
J[\hat\rho]
=S_{\mathrm{vN}}(\hat\rho)
-\lambda_0\bigl(\mathrm{Tr}\hat\rho-1\bigr)
-\beta\bigl(\mathrm{Tr}(\hat\rho\hat H)-E\bigr)
$$

作一阶变分：

$$
0=\delta J[\hat\rho]
=\mathrm{Tr}\Bigl[-\bigl(\ln\hat\rho+1+\lambda_0 1\!\!1+\beta\hat H\bigr)\,\delta\hat\rho\Bigr].
$$

由 $\delta\hat\rho$ 的任意性，

$$
\ln\hat\rho+(1+\lambda_0)1\!\!1+\beta\hat H=0
\quad\Longrightarrow\quad
\hat\rho=e^{-(1+\lambda_0)}e^{-\beta\hat H}.
$$

归一化条件与 $Z=\mathrm{Tr}\,e^{-\beta\hat H}$ 给出

$$
1=e^{-(1+\lambda_0)}Z
\quad\Longrightarrow\quad
e^{-(1+\lambda_0)}=\frac1Z,
$$

故 $\hat\rho=e^{-\beta\hat H}/Z$，与 (14) 一致。这里 $\beta$ 是拉格朗日乘子；在正则统计解释中它与 [D11](D11-path-integral.md) §7 的逆温度对应。必须强调：最大熵原理是额外的统计假设，不是基于 D00–D11 的定理，也不是 (14) 的证明；若去掉它，主文仍然只把 (14) 当作吉布斯假设。

---

## 5. 从配分函数到自由能、内能与熵

全文沿用上游卡片共有的单位约定：$\hbar=1$；涉及温度时 $k_B=1$，故由 [D11](D11-path-integral.md) §7，$\beta=1/T$，温度与能量同量纲；恢复常数时逆温度写成 $\beta=1/(k_BT)$。全文没有其他临时单位调整。

先从配分函数的对数读出亥姆霍兹自由能：

$$
F:=-\frac1\beta\ln Z
\qquad\Longleftrightarrow\qquad
Z=e^{-\beta F}.\tag{19}
$$

在允许对 $\beta$ 求导的范围内，内能是 $\ln Z$ 对 $\beta$ 的负导数：

$$
\begin{align}
E&:=-\partial_\beta\ln Z
=-\frac{\partial_\beta Z}{Z}\\
&=-\frac{1}{Z}\partial_\beta\mathrm{Tr}\,e^{-\beta\hat H}
=-\frac{1}{Z}\mathrm{Tr}\bigl(\partial_\beta e^{-\beta\hat H}\bigr)\\
&=\frac{\mathrm{Tr}\bigl(\hat H e^{-\beta\hat H}\bigr)}{Z}\\
&=\frac{\mathrm{Tr}\bigl(e^{-\beta\hat H}\hat H\bigr)}{Z}
=\mathrm{Tr}\bigl(\hat\rho_\beta\hat H\bigr)
=\langle\hat H\rangle_{\hat\rho_\beta}.
\end{align}\tag{20}
$$

这正是吉布斯态中的平均能量。

熵由 $\ln Z$ 的值与同一个一阶导数组合得到：

$$
S:=\beta(E-F)
=\ln Z-\beta\partial_\beta\ln Z
=(1-\beta\partial_\beta)\ln Z.\tag{21}
$$

此外，由 (14) 写开 $\ln\hat\rho_\beta$：

$$
\begin{align}
\ln\hat\rho_\beta
&=\ln\frac{e^{-\beta\hat H}}{Z}
=-\beta\hat H-\ln Z\,1\!\!1
=-\beta\hat H+\beta F\,1\!\!1,\\
-\mathrm{Tr}\bigl(\hat\rho_\beta\ln\hat\rho_\beta\bigr)
&=-\mathrm{Tr}\bigl(\hat\rho_\beta(-\beta\hat H+\beta F\,1\!\!1)\bigr)\\
&=\beta\mathrm{Tr}(\hat\rho_\beta\hat H)-\beta F\,\mathrm{Tr}\hat\rho_\beta
=\beta(E-F)=S.
\end{align}\tag{22}
$$

所以吉布斯态的热力学熵同时等于 $-\mathrm{Tr}(\hat\rho_\beta\ln\hat\rho_\beta)$，也就是 (17) 的 von Neumann 熵在吉布斯态上的取值。

最后核对热力学一致性。由 (19)–(22)，

$$
\begin{align}
\partial_\beta F
&=\partial_\beta\left(-\frac{\ln Z}{\beta}\right)
=\frac{\ln Z}{\beta^2}+\frac{-\partial_\beta\ln Z}{\beta}\\
&=\frac{-\beta F+\beta E}{\beta^2}
=\frac{S}{\beta^2}.
\end{align}
$$

又 $\partial_T=-\beta^2\partial_\beta$，故

$$
-\partial_T F=S,\qquad E=F+TS.\tag{23}
$$

至此，$F,E,S$ 都由同一个 $\ln Z$ 的值与一阶 $\beta$-导数给出；$Z$ 本身仍在 (14) 中负责归一化吉布斯态。因此 $Z$ 是热力学母函数：自由能、内能与熵都能由 $\ln Z$ 及其导数给出。

---

## 6. 精确检验：谐振子

[D11](D11-path-integral.md) §6 已从路径积分得到

$$
Z_{\mathrm{osc}}(\beta)=\frac{1}{2\sinh x}
=\frac{e^{-\beta\omega/2}}{1-e^{-\beta\omega}},\qquad
x\equiv\frac{\beta\omega}{2}.
$$

不重算路径积分，只把 $Z_{\mathrm{osc}}$ 代入 (19)–(21)：

$$
\begin{align}
F&=-\frac1\beta\ln Z_{\mathrm{osc}}
=\frac1\beta\ln(2\sinh x),\\
E&=-\partial_\beta\ln Z_{\mathrm{osc}}
=\frac{\omega}{2}\coth x,\\
S&=\ln Z_{\mathrm{osc}}-\beta\partial_\beta\ln Z_{\mathrm{osc}}
=\beta(E-F)
=x\coth x-\ln(2\sinh x).
\end{align}\tag{24}
$$

由 (15) 与 [D11](D11-path-integral.md) §6 的 $E_n=\omega(n+\frac12)$，能量基中归一化后的玻尔兹曼权重是

$$
p_n=\frac{e^{-\beta E_n}}{Z_{\mathrm{osc}}}
=\frac{1-e^{-\beta\omega}}{e^{n\beta\omega}},
\qquad n=0,1,2,\dots\tag{25}
$$

它给出密度矩阵的全部对角元。由混合态纯度 (16)，

$$
\sum_{n\ge0}p_n^2
=\mathrm{Tr}[\hat\rho_\beta^2]
=\frac{Z_{\mathrm{osc}}(2\beta)}{Z_{\mathrm{osc}}(\beta)^2}
=\frac{1-e^{-\beta\omega}}{1+e^{-\beta\omega}}
=\tanh x<1.\tag{26}
$$

因此有限温度下谐振子的吉布斯态是混合态；$\beta\to\infty$ 时 $\tanh x\to1$，$\hat\rho_\beta$ 趋于基态投影 $\lvert0\rangle\langle0\rvert$。

由 (24) 的两个极限也与 [D11](D11-path-integral.md) §7 的 $Z_{\mathrm{osc}}$ 低温、高温极限经 (19)–(22) 相容：

$$
\beta\to\infty:\quad E\to\frac{\omega}{2},\qquad S\to0;
$$

$$
\beta\to0:\quad E\to T,\qquad
S\to1+\ln\frac{T}{\omega}+O(\beta^2\omega^2).
$$

谐振子有无穷多个能级：$\beta\to0$ 时 $Z(\beta)=1/(2\sinh(\beta\omega/2))\propto1/(\beta\omega)$ 发散，$\hat\rho_\beta$ 没有可归一化的 $\beta\to0$ 极限，这一点仍按 [D11](D11-path-integral.md) §7 理解。

---

## 7. 位置表象：热密度核

由 [D05](D05-functional-calculus-and-kernel.md) §3 的积分核定义，热密度核是

$$
\rho(q,q';\beta)
\equiv\langle q\vert\hat\rho_\beta\vert q'\rangle
=\frac1{Z(\beta)}\langle q\vert e^{-\beta\hat H}\vert q'\rangle.
$$

代入 [D11](D11-path-integral.md) §3 (4) 的欧氏热核定义，得到

$$
\rho(q,q';\beta)=\frac{1}{Z(\beta)}K_E(q,q';\beta).\tag{27}
$$

对自由粒子，取 [D11](D11-path-integral.md) §3 (5) 的自由欧氏热核与 §5 的 $Z=L/\lambda_T$：

$$
\rho_{\mathrm{free}}(q,q';\beta)
=\frac{\lambda_T}{L}\sqrt{\frac{m}{2\pi\beta}}\,
\exp\left[-\frac{\pi(q-q')^2}{\lambda_T^2}\right],
\qquad
\lambda_T=\sqrt{\frac{2\pi\beta}{m}}.\tag{28}
$$

对角元为 $\rho_{\mathrm{free}}(q,q;\beta)\simeq1/L$；非对角元在 $\lvert q-q'\rvert\gtrsim\lambda_T$ 时被指数压低。这是热混合在位置基下对相干性的抑制，常称热退相干。它是吉布斯态本身的性质，不是开放系统主方程中环境诱导退相干的替代推导。自由粒子公式只在 $L\gg\lambda_T$ 时使用；此时已忽略有限体积的边界项（[D11](D11-path-integral.md) §5）。

---

## 8. 边界

1. **吉布斯假设是统计输入。** [D10](D10-hamiltonian.md) 的酉演化保持纯度；吉布斯态的混合性来自热平衡假设、热库，或在多体情形来自对子系统的约化，而不是孤立单粒子的动力学。
2. **密度算子不等于一列确定的纯态。** (10) 已给出同一 $\hat\rho$ 的不同分解；$\hat\rho$ 固定的是全部测量统计，不是“实际是哪一列纯态”。
3. **只处理单个、可区分的粒子。** 全同粒子的对称/反对称化与巨正则分布不在本卡；它们属于后续二次量子化。
4. **无限体积极限要另行正规化。** $Z$ 可能按体积发散；自由粒子按 [D11](D11-path-integral.md) §5 的有限体积正规化，连续谱按 [D11](D11-path-integral.md) §4 的 $dN(E)$ 处理。
5. **不做非平衡热化。** (12) 只是封闭系统密度算子的可逆演化；趋于吉布斯态的弛豫、主方程与热化不在本卡。
6. **无界算子的期望值需要可积条件。** (7) 的迹与谱积分交换对有界 $\hat A$ 成立；无界情形按 [D03](D03-born-rule.md) §3 的可积条件定义。对密度算子本身，记 $0\ln0=0$；有限温度下的 $Z$ 必须有限。

---

## 9. 自检

- [ ] 由系综定义证明 $\hat\rho$ 是迹为 $1$ 的正算子，并说明迹范数收敛
- [ ] 证明非零谱离散，并由谱分解推出纯态判据 $\mathrm{Tr}[\hat\rho^2]=1$
- [ ] 说明密度矩阵的对角元与非对角元分别记录什么
- [ ] 由纯态 Born 规则和 [D03](D03-born-rule.md) 推出 (6)–(7)，并指出无界算子的边界
- [ ] 用二维例子说明同一个 $\hat\rho$ 可有不同系综分解
- [ ] 从 [D10](D10-hamiltonian.md) 的酉演化推出 (11)–(13) 与平稳判据
- [ ] 区分吉布斯假设与最大熵原理，并写出 (17)–(18)
- [ ] 由同一个 $\ln Z$ 推导 $F,E,S$，证明 (22) 并核对 (23)
- [ ] 用谐振子检验 $F,E,S$、能级权重与纯度
- [ ] 由欧氏热核写出 (27)–(28)，说明热退相干及其边界
