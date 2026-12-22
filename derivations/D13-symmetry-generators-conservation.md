# D13 · 量子对称性、生成元与守恒律

> 建档 2026-12-22 · 上游：[D00](D00-commutator-axiom.md)、[D01](D01-spectral-theorem.md)、[D03](D03-born-rule.md)、[D06](D06-momentum-translation-stone.md)、[D07](D07-exponential-map-and-bch.md)、[D08](D08-weyl-stone-von-neumann.md)、[D10](D10-hamiltonian.md)、[D12](D12-density-matrix.md)
> 下游：无卡片依赖
> 本卡覆盖文章 D13 的全部内容：射线空间上的对称变换与 Wigner 定理、连续单参数对称的投影相位与 Stone 生成元、多参数李代数与中心荷、二次卡西米尔算子、量子诺特定理、生成元对算符的一阶变分。
> 外部输入：Wigner 定理、单参数投影表示的 Bargmann 线性化、对易自伴算子的联合谱定理、Schur 引理及标准李代数事实；§3 假定对称变换构成 $n$ 维连通李群并具有局部酉提升。
> 本卡不重推 [D07](D07-exponential-map-and-bch.md) 的 BCH 与 Hadamard 公式、[D10](D10-hamiltonian.md) 的时间平移与 Ehrenfest 定理。

---

## 0. 命题

设 $\mathcal H$ 为复希尔伯特空间（$\dim\mathcal H\ge2$）。对非零矢量 $\lvert\psi\rangle$，记 $[\psi]$ 为其射线；两射线的跃迁概率为

$$
w([\psi],[\phi])
\equiv\bigl|\langle\psi|\phi\rangle\bigr|^2 .
\tag{1}
$$

**量子对称变换**是保持 $w$ 的射线双射：
$$
w(T[\psi],T[\phi])=w([\psi],[\phi])\qquad(\text{对所有 }[\psi],[\phi]).
\tag{2}
$$

本卡登记并推导以下结论：

1. **Wigner 定理（外部）**：每个满足 (2) 的 $T$ 都由一个酉或反酉算子 $\hat W$ 实现，$\hat W$ 在整体相位下唯一；连续单参数对称族只落在酉分支。混合态在酉分支按 $\hat\rho\mapsto\hat U\hat\rho\hat U^\dagger$ 延拓。
2. **单参数连续对称**：提升的群律带投影相位 $\omega$；结合律给出二上闭链，重选提升按 $\omega'=\omega+\chi(s)+\chi(t)-\chi(s+t)$ 改变相位。参数群为 $\mathbb R$ 的一维连续投影表示可经 Bargmann 线性化消去 $\omega$，再由 Stone 定理得到自伴生成元 $\hat Q$。生成元在差常数倍单位算子下唯一。
3. **多参数情形**：生成元满足
   $$
   [\hat Q_a,\hat Q_b]
   =i\sum_{c=1}^n C_{ab}^{\,c}\hat Q_c+i c_{ab}\mathbb{1}.
   $$
   中心项 $c_{ab}$ 在重选局部相位下按 $c'_{ab}=c_{ab}+C_{ab}^{\,c}\partial_c\chi(0)$ 变换；可消去者不是中心荷，不可消去者是中心荷，此时需把 $\mathbb{1}$ 方向并入中心扩张。群的整体拓扑还可产生另一类投影表示，例如 $SO(3)$ 的双值表示需提升到 $SU(2)$。
4. **二次卡西米尔算子**：取实对称 $k^{ab}$，令 $\hat C=\sum_{a,b}k^{ab}\hat Q_a\hat Q_b$。$\hat C$ 与全部生成元对易、并为自伴算子的充要条件是
   $$
   \sum_{d=1}^n\bigl(k^{db}C_{cd}^{\,a}+k^{ad}C_{cd}^{\,b}\bigr)=0,\qquad
   \sum_{a=1}^n k^{ab}c_{ca}=0.
   $$
   第一式是 $k^{ab}$ 的伴随不变性，第二式是中心项条件。若 $k^{ab}$ 是非退化不变双线性型的逆，则第二式迫使 $c=0$；此时 $\hat C$ 是纯二次卡西米尔算子。对不可约表示，Schur 引理使 $\hat C$ 为常数。
5. **量子诺特定理**：在 $\hat H,\hat Q$ 不显含时间的条件下，
   $$
   \hat U(\theta)\hat H\hat U(\theta)^{-1}=\hat H
   \ \Longleftrightarrow\ [\hat Q,\hat H]=0
   \ \Longleftrightarrow\ \hat Q\ \text{守恒}.
   $$
   其中 $\hat U(\theta)=e^{-i\theta\hat Q}$ 是连续酉对称；守恒不仅指期望值，还包括 $\hat Q$ 的整个测量分布。
6. **生成元对算符的作用**：
   $$
   \hat U(\theta)^{-1}\hat A\hat U(\theta)
   =\hat A+i\theta[\hat Q,\hat A]+\mathcal O(\theta^2),
   \qquad
   \delta\hat A=i\theta[\hat Q,\hat A].
   $$
   取 $\hat Q=\hat p$、$\hat A=\hat q$，得到 $\delta\hat q=a\mathbb{1}$；这与 [D06](D06-momentum-translation-stone.md) 的空间平移一致。

本卡的全部推导都在下面；Wigner 定理、Bargmann 线性化、联合谱定理、Schur 引理与标准李代数事实均作为外部输入引用。

---

## 1. 射线空间中的对称变换

### 1.1 射线与跃迁概率

由 [D03](D03-born-rule.md) §2.1，物理纯态是非零矢量按非零复数倍归并后的等价类；$[\psi]$ 记射线，$\lvert\psi\rangle$ 是单位代表元。跃迁概率 (1) 对代表元的相位不变：$\psi\mapsto e^{i\alpha}\psi$、$\phi\mapsto e^{i\beta}\phi$ 只让内积多出 $e^{i(\beta-\alpha)}$。

**对称的定义只约束运动学。** (2) 要求 $T$ 保持所有跃迁概率；它尚未要求 $T$ 与哈密顿量相容。把运动学对称与动力学对称区分开，是 §5 的接口。

### 1.2 Wigner 定理与两条实现分支

**Wigner 定理。** 在 $\dim\mathcal H\ge2$ 时，若 $T$ 满足 (2)，则存在算子 $\hat W$，使
$$
T[\psi]=[\hat W\psi],
$$
且 $\hat W$ 只能属于以下两支之一：
$$
\begin{cases}
\langle\hat W\psi|\hat W\phi\rangle=\langle\psi|\phi\rangle, & \hat W\ \text{酉（unitary）},\\[2pt]
\langle\hat W\psi|\hat W\phi\rangle=\langle\phi|\psi\rangle, & \hat W\ \text{反酉（antiunitary）}.
\end{cases}
\tag{3}
$$
$\hat W$ 在整体相位下唯一：若 $\hat W$ 与 $\hat W'$ 给出同一个 $T$，则 $\hat W'=e^{i\theta}\hat W$。酉支保持内积，反酉支反线性并把内积共轭。这里把实现 $T$ 的算子称为 $T$ 的**提升**（lift）；若 $\hat W$ 是酉/反酉算子，就称为**酉/反酉提升**。对一族射线变换 $\{T_g\}$，若算子族 $\{\hat U(g)\}$ 对每个 $g$ 满足 $T_g[\psi]=[\hat U(g)\psi]$，就称它是这族变换的一个提升；若每个 $\hat U(g)$ 都是酉算子，就称为**酉提升**。各点的整体相位仍可重选，故一族提升不必满足原群律，这正是 §2 的投影相位来源。

**充分性直接验算。** 由 (1)、(3)：
$$
w(T[\psi],T[\phi])
=\bigl|\langle\hat W\psi|\hat W\phi\rangle\bigr|^2
=\bigl|\langle\psi|\phi\rangle\bigr|^2
=w([\psi],[\phi]).
$$
必要性是 Wigner 定理的内容，本卡不证。

### 1.3 连续对称只走酉分支

若 $t\mapsto T_t$ 是连续单参数对称族且 $T_0=1$，则其提升只能落在恒等元所在的连通分支。酉算子与反酉算子属于两个不同的连通分支：反酉集合在强算子拓扑下闭且不含恒等元，所以从 $T_0=1$ 出发的连续路径不能进入反酉分支。因此，本卡只处理酉提升：
$$
\hat U(t)\ \text{为酉算子},\qquad
\hat U(0)=\mathbb{1},\qquad
t\mapsto\hat U(t)\ \text{强连续}.
\tag{4}
$$
反酉变换对应离散对称，例如时间反演；它把 $i$ 变成 $-i$，不属于 (4) 的连续酉族。

### 1.4 混合态的酉延拓

Wigner 定理只针对纯态射线。对 [D12](D12-density-matrix.md) 的密度算子，在酉分支定义
$$
\hat\rho\longmapsto\hat U\hat\rho\hat U^\dagger .
\tag{5}
$$
混合态沿用 [D12](D12-density-matrix.md) §2–§3 的密度算子与迹形式 Born 规则；本卡不重建立密度算子理论。

---

## 2. 连续对称、投影相位与生成元

### 2.1 投影群律与二上闭链

取强连续酉提升 $\hat U(t)$。提升只在整体相位上有任意性，所以群律写成
$$
\hat U(s)\hat U(t)=e^{i\omega(s,t)}\hat U(s+t),
\qquad \omega(s,t)\in\mathbb R .
\tag{6}
$$
结合律约束 $\omega$。用两种顺序计算 $\hat U(s)\hat U(t)\hat U(r)$：
$$
\begin{aligned}
\hat U(s)\hat U(t)\hat U(r)
&=e^{i\omega(s,t)}\hat U(s+t)\hat U(r)
=e^{i[\omega(s,t)+\omega(s+t,r)]}\hat U(s+t+r),\\
&=\hat U(s)\bigl(e^{i\omega(t,r)}\hat U(t+r)\bigr)
=e^{i[\omega(t,r)+\omega(s,t+r)]}\hat U(s+t+r).
\end{aligned}
$$
比较相位，得到
$$
\omega(s,t)+\omega(s+t,r)
\equiv\omega(t,r)+\omega(s,t+r)\pmod{2\pi}.
\tag{7}
$$
这就是投影相位的二上闭链条件。

### 2.2 重选提升

若重选提升 $\hat U'(t)=e^{i\chi(t)}\hat U(t)$，则
$$
\begin{aligned}
\hat U'(s)\hat U'(t)
&=e^{i\chi(s)}\hat U(s)e^{i\chi(t)}\hat U(t)\\
&=e^{i[\chi(s)+\chi(t)]}e^{i\omega(s,t)}\hat U(s+t)\\
&=e^{i[\chi(s)+\chi(t)+\omega(s,t)-\chi(s+t)]}\hat U'(s+t).
\end{aligned}
$$
因此
$$
\omega'(s,t)
=\omega(s,t)+\chi(s)+\chi(t)-\chi(s+t)\pmod{2\pi}.
\tag{8}
$$
$\chi$ 取成连续函数时，只能通过 (8) 改变 $\omega$ 的相位差；不能被消去的部分才是投影表示真正携带的相位信息。

### 2.3 单参数 Bargmann 线性化与 Stone 生成元

参数群是一维的 $\mathbb R$；一维参数群的连续投影表示可以线性化（Bargmann 线性化的单参数情形），即存在连续 $\chi$，使 $\omega'=0$。于是可选提升满足
$$
\hat U'(s)\hat U'(t)=\hat U'(s+t).
$$
以下在本节把重选后的提升仍记作 $\hat U(t)$。乘连续相位不改变酉性与强连续性，且由群律取 $s=t=0$ 得 $\hat U(0)=\mathbb{1}$，故 $\hat U(t)$ 满足 [D06](D06-momentum-translation-stone.md) §2 的三条性质：群同态、酉性、强连续性。由 [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理，存在唯一自伴生成元 $\hat Q$：
$$
\hat U(t)=e^{-it\hat Q},\qquad
\hat Q=i\left.\frac{d}{dt}\hat U(t)\right|_{t=0},\qquad
\hat Q=\hat Q^\dagger .
\tag{9}
$$
这里的“唯一”是对选定的这个提升而言。换另一个满足 $\omega'=0$ 的连续 $\chi$，两解之差的相位在模 $2\pi$ 下只能是 $ct$，对应提升只差线性相位 $e^{ict}$，生成元只差常数倍单位算子；这只改变生成元的常数基准，不改变对易关系与守恒律。

[D06](D06-momentum-translation-stone.md) 用同一座桥把空间平移生成元锁定为 $\hat p$，[D10](D10-hamiltonian.md) 的时间平移特例中的演化公设把生成元给定为 $\hat H$；这里把 Stone 桥用于任意连续对称。

---

## 3. 多参数对称、李代数与中心荷

### 3.1 局部提升与生成元

设连续对称群有局部参数 $\theta^a$（$a=1,\dots,n$），单位元附近
$$
\hat U(\theta)=\exp\!\left(-i\sum_{a=1}^n\theta^a\hat Q_a\right).
\tag{10}
$$
沿第 $a$ 个参数方向的单参数子群由 §2 给出自伴生成元 $\hat Q_a$。

进一步**假设这些对称变换构成 $n$ 维连通李群 $G$，且 $\hat U(\theta)$ 是它的局部酉提升**。沿各坐标方向的单参数子群给出的 $\hat Q_a$ 是 $G$ 的李代数生成元在态空间上的像；在中心扩张情形，再把中心方向 $\mathbb{1}$ 与它们并列。由有限维李代数的闭包性，$[\hat Q_a,\hat Q_b]$ 必可展开为 $\hat Q_c$ 与 $\mathbb{1}$ 的线性组合；把系数记作 $C_{ab}^{\,c}$ 与 $c_{ab}$。

### 3.2 由 BCH 得到生成元对易关系

由 [D07](D07-exponential-map-and-bch.md) §1–§2 的共轭公式与 Hadamard 引理，
$$
e^{\hat X}e^{\hat Y}e^{-\hat X}e^{-\hat Y}
=e^{[\hat X,\hat Y]+\mathcal O(3)}.
$$
取 $\hat X=-i\theta\hat Q_a$、$\hat Y=-i\eta\hat Q_b$，得到
$$
\hat U_a(\theta)\hat U_b(\eta)
\hat U_a(\theta)^{-1}\hat U_b(\eta)^{-1}
=\exp\!\bigl(-\theta\eta[\hat Q_a,\hat Q_b]\bigr)+\mathcal O(3),
$$
其中 $\mathcal O(3)$ 表示关于 $\theta,\eta$ 的三阶项。把闭合展开代入，得
$$
[\hat Q_a,\hat Q_b]
=i\sum_{c=1}^n C_{ab}^{\,c}\hat Q_c+i c_{ab}\mathbb{1},
\qquad
C_{ab}^{\,c}=-C_{ba}^{\,c}\in\mathbb R,
\qquad
c_{ab}=-c_{ba}\in\mathbb R.
\tag{11}
$$
其中 $C_{ab}^{\,c}$ 是**李代数的结构常数**，$c_{ab}$ 是投影相位在生成元层面的**中心项**（central term）。若 $c_{ab}=0$，生成元对易关系中无常数项；但相位仍可能来自群的整体拓扑（见 §3.4）。若 $c_{ab}$ 不可消去，则应把 $\mathbb{1}$ 方向也当作新增的生成元，$\hat U$ 是 $G$ 的中心扩张群的普通表示，$c_{ab}$ 给出**中心荷**（central charge）。

### 3.3 重选局部相位改变中心项

设 $\chi$ 在 $\theta=0$ 附近可微，且 $\chi(0)\equiv0\pmod{2\pi}$（等价地 $\hat U'(0)=\mathbb{1}$）。取 $\hat U'(\theta)=e^{i\chi(\theta)}\hat U(\theta)$，并在 $\theta=0$ 附近展开：
$$
\begin{aligned}
\hat U'(\theta)
&=e^{i\chi(\theta)}
\exp\!\left(-i\sum_a\theta^a\hat Q_a\right)\\
&=\left(1+i\sum_a\theta^a\partial_a\chi(0)+\mathcal O(\theta^2)\right)
\left(\mathbb{1}-i\sum_a\theta^a\hat Q_a+\mathcal O(\theta^2)\right)\\
&=\mathbb{1}-i\sum_a\theta^a\bigl(\hat Q_a-\partial_a\chi(0)\mathbb{1}\bigr)
+\mathcal O(\theta^2).
\end{aligned}
$$
因此
$$
\hat Q'_a
=i\left.\frac{\partial}{\partial\theta^a}\hat U'(\theta)\right|_{\theta=0}
=\hat Q_a-\partial_a\chi(0)\mathbb{1}.
$$
重选局部相位不改变结构常数 $C_{ab}^{\,c}$。把它代入 (11) 并与原式比较，得到
$$
c'_{ab}
=c_{ab}+\sum_{c=1}^n C_{ab}^{\,c}\partial_c\chi(0).
\tag{12}
$$
当 $c_{ab}=\sum_c C_{ab}^{\,c}\alpha_c$ 时，取 $\partial_c\chi(0)=-\alpha_c$ 即可把中心项消去；**不能消去的 $c_{ab}$ 才是真正的中心荷**。在单参数情形只有一个指标，反对称的 $c_{ab}$ 恒为零；这与 §2 中相位总能消去一致。

### 3.4 两类投影相位

中心项 $c_{ab}$ 是李代数层面的：生成元的对易关系本身就带常数项。另一类来自群的整体拓扑：例如 $SO(3)$ 的半整数自旋表示在李代数层面没有中心项，但它不能扩展成 $SO(3)$ 的普通表示，而要提升到双覆盖群 $SU(2)$。本卡只建立一般框架，不展开具体群的不可约表示；具体构造属下游。

### 3.5 与对易公理和 Weyl 关系的衔接

取 $\hat Q_1=-\hat p$、$\hat Q_2=-\hat q$，则 (11) 给出
$$
[\hat Q_1,\hat Q_2]=-i\mathbb{1},
\qquad c_{12}=-1.
$$
令 $\hat U_p(a)=e^{ia\hat p}$、$\hat V_q(b)=e^{ib\hat q}$。取 $\hat A=ia\hat p$、$\hat B=ib\hat q$，则 $[\hat A,\hat B]=iab\mathbb{1}$。由 [D07](D07-exponential-map-and-bch.md) §4 的交换相位公式，
$$
[\hat A,\hat B]=iab\mathbb{1}
\quad\Longrightarrow\quad
\hat U_p(a)\hat V_q(b)
=e^{iab}\hat V_q(b)\hat U_p(a).
$$
这正是 [D08](D08-weyl-stone-von-neumann.md) 的 Weyl 关系。[D00](D00-commutator-axiom.md) 的对易关系与 [D08](D08-weyl-stone-von-neumann.md) 的 Weyl 相位，分别是这个中心项的代数形式与群形式。

---

## 4. 卡西米尔算子

### 4.1 定义与对称性

由生成元的多项式构造、且与所有生成元对易的算子称为**卡西米尔算子**（Casimir operator）。一般卡西米尔算子不一定是二次的；本卡只讨论最简单的二次情形：
$$
\hat C\equiv\sum_{a,b=1}^n k^{ab}\hat Q_a\hat Q_b .
\tag{13}
$$
先用对称/反称分解：
$$
\begin{aligned}
\hat C
&=\sum_{a,b}(S^{ab}+A^{ab})\hat Q_a\hat Q_b\\
&=\sum_{a,b}S^{ab}\hat Q_a\hat Q_b
+\frac12\sum_{a,b}A^{ab}[\hat Q_a,\hat Q_b].
\end{aligned}
$$
反对称部分产生一次项与常数项；若其缩并恰好为零，它本身也不改变 $\hat C$。本题构造纯二次组合，取 $k^{ab}$ 的对称部分，即假定 $k^{ab}=k^{ba}$。再要求 $\hat C$ 自伴：用 $\hat Q_a^\dagger=\hat Q_a$，取伴随即得 $\overline{k^{ab}}=k^{ab}$。因此**待定的 $k^{ab}$ 必须是实对称系数**。

### 4.2 与生成元对易的条件

把 (11) 代入 $[\hat Q_c,\hat C]$。中心项虽然与一切算子对易，但在 $[\hat Q_c,\hat Q_a]\hat Q_b$ 等项中仍留下一次项，不能忽略：
$$
\begin{aligned}
0=[\hat Q_c,\hat C]
&=i\sum_{a,b,d}k^{ab}
\bigl(C_{ca}^{\,d}\hat Q_d\hat Q_b+C_{cb}^{\,d}\hat Q_a\hat Q_d\bigr)
+2i\sum_{a,b}k^{ab}c_{ca}\hat Q_b\\
&=i\sum_{a,b,d}\bigl(k^{db}C_{cd}^{\,a}+k^{ad}C_{cd}^{\,b}\bigr)\hat Q_a\hat Q_b
+2i\sum_{a,b}k^{ab}c_{ca}\hat Q_b.
\end{aligned}
$$
把上式视为生成元的形式二次式，比较二次项与一次项的系数，得
$$
\sum_{d=1}^n\bigl(k^{db}C_{cd}^{\,a}+k^{ad}C_{cd}^{\,b}\bigr)=0,
\qquad
\sum_{a=1}^n k^{ab}c_{ca}=0.
\tag{14}
$$
反之，这两组条件成立时整个对易子为零，所以 $\hat C$ 是二次卡西米尔算子。

### 4.3 第一行是李代数伴随不变性

这里“伴随”指李代数的伴随作用，不是希尔伯特空间算符的厄米伴随。考虑
$$
\hat Q_a(\varepsilon)
\equiv e^{\varepsilon\hat Q_c}\hat Q_a e^{-\varepsilon\hat Q_c}
=\hat Q_a+\varepsilon[\hat Q_c,\hat Q_a]+\mathcal O(\varepsilon^2).
$$
这里 $e^{\varepsilon\hat Q_c}$ 只是形式参数；物理酉参数为 $e^{-i\theta\hat Q_c}$，两者只差 $\varepsilon=-i\theta$，不影响下列条件。
代入 (11)：
$$
\hat Q_a(\varepsilon)
=\sum_{d=1}^n\bigl(\delta^d_a+i\varepsilon C_{ca}^{\,d}\bigr)\hat Q_d
+i\varepsilon c_{ca}\mathbb{1}+\mathcal O(\varepsilon^2).
$$
把同一个 $\hat C$ 用新基底 $\{\hat Q_a(\varepsilon)\}$ 展开，二次系数记作 $k'^{ab}$；比较一阶项，正好得到 (14) 的第一行 $k'^{ab}=k^{ab}$。所以 (14) 的两组条件分别是：

1. $k^{ab}$ 的伴随不变性；
2. 中心项条件。

### 4.4 非退化不变度规迫使中心项为零

若 $k^{ab}$ 是一个非退化对称不变双线性型 $k_{ab}$ 的逆，即
$$
k^{ab}k_{bc}=\delta^c_a ,
\tag{15}
$$
则由 (14) 第一行用 $k_{ae}k_{bf}$ 缩并并重命名指标，可得
$$
\sum_{d=1}^n\bigl(k_{db}C_{ca}^{\,d}+k_{ad}C_{cb}^{\,d}\bigr)=0.
\tag{16}
$$
取 $v_a=c_{ca}$，则 (14) 第二行可写成矩阵形式 $\mathbf K\mathbf v=\mathbf 0$。因为 $k^{ab}$ 可逆，唯一解为 $\mathbf v=\mathbf 0$，即 $c_{ca}=0$。

因此，**采用非退化不变度量时，纯二次卡西米尔算子只能在中心项已经消去的局部提升中构造**；若 $c_{ab}$ 可消去，按 (12) 选择相位；若不可消去，这个纯二次公式不适用（完整中心扩张的构造需要把中心生成元及可能的线性项一并纳入，本卡不展开）。

### 4.5 Schur 引理与例子

在满足 (14) 的局部提升中，$\hat C$ 是二次卡西米尔算子。对不可约表示，由 Schur 引理，$\hat C$ 只能作用为常数；这个常数（$\hat C$ 的本征值）可用来标记表示。

例如三维转动群取 $k_{ab}=\delta_{ab}$（即 $k^{ab}=\delta^{ab}$）时，$\hat C$ 就是轨道角动量平方，其本征值标记角动量表示；具体构造属下游。

---

## 5. 对称性与守恒律：量子诺特定理

### 5.1 从连续酉对称到对易关系

沿用 [D10](D10-hamiltonian.md) §1 的约定：$\hat H$ 不显含时间。设
$$
\hat U(\theta)=e^{-i\theta\hat Q},\qquad \hat Q=\hat Q^\dagger
$$
是 $\hat H$ 的**连续酉对称**，即
$$
\hat U(\theta)\hat H\hat U(\theta)^{-1}=\hat H
\qquad(\text{对所有 }\theta).
\tag{17}
$$
对 $\theta$ 求导并在 $\theta=0$ 取值：
$$
0=\left.\frac{d}{d\theta}
\bigl(\hat U(\theta)\hat H\hat U(\theta)^{-1}\bigr)\right|_{\theta=0}
=-i[\hat Q,\hat H]
\quad\Longrightarrow\quad
[\hat Q,\hat H]=0.
\tag{18}
$$
反过来，若自伴算子 $\hat Q$ 满足 $[\hat Q,\hat H]=0$，则 [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理给出强连续酉群 $\hat U(\theta)=e^{-i\theta\hat Q}$；由 [D07](D07-exponential-map-and-bch.md) 的 Hadamard 展开，
$$
\begin{aligned}
\hat U(\theta)\hat H\hat U(\theta)^{-1}
&=e^{-i\theta\operatorname{ad}_{\hat Q}}\hat H\\
&=\hat H-i\theta[\hat Q,\hat H]
+\frac{(-i\theta)^2}{2!}\bigl[\hat Q,[\hat Q,\hat H]\bigr]+\cdots\\
&=\hat H.
\end{aligned}
$$
所以 (17) 与 $[\hat Q,\hat H]=0$ 等价。多参数时，对每个生成元 $\hat Q_a$ 分别成立。

### 5.2 期望值与测量分布

由 [D10](D10-hamiltonian.md) 的期望值方程，若 $\hat Q$ 不显含时间，则
$$
\frac{d}{dt}\langle\hat Q\rangle
=i\langle[\hat H,\hat Q]\rangle=0.
\tag{19}
$$
这说明**不显含时间的 $\hat Q$ 的期望值守恒**。记时间演化为 $\hat U_{\mathrm{ev}}(t)=e^{-i\hat Ht}$。由 [D01](D01-spectral-theorem.md) §0 的谱定理得到 $\hat Q$ 的谱投影 $E_{\hat Q}(B)$；由 $[\hat Q,\hat H]=0$ 以及对易自伴算子的联合谱定理（外部），$E_{\hat Q}(B)$ 与 $f(\hat H)\equiv\hat U_{\mathrm{ev}}(t)$ 对易。由 [D12](D12-density-matrix.md) §2 的迹形式 Born 规则，
$$
\begin{aligned}
p_t(B)
&=\mathrm{Tr}\bigl(\hat\rho(t)E_{\hat Q}(B)\bigr)\\
&=\mathrm{Tr}\bigl(\hat U_{\mathrm{ev}}(t)\hat\rho(0)
\hat U_{\mathrm{ev}}(t)^\dagger E_{\hat Q}(B)\bigr)\\
&=\mathrm{Tr}\bigl(\hat\rho(0)
\hat U_{\mathrm{ev}}(t)^\dagger E_{\hat Q}(B)
\hat U_{\mathrm{ev}}(t)\bigr)\\
&=\mathrm{Tr}\bigl(\hat\rho(0)E_{\hat Q}(B)\bigr)=p_0(B).
\end{aligned}
\tag{20}
$$
所以 $\hat Q$ 的整个测量分布都不随时间变化；期望值守恒只是它的一阶矩。

### 5.3 完整等价关系

在 $\hat H,\hat Q$ 不显含时间、$\hat Q$ 自伴的条件下，
$$
\boxed{\ 
\text{连续酉对称}
\ \Longleftrightarrow\ 
[\hat Q,\hat H]=0
\ \Longleftrightarrow\ 
\hat Q\ \text{守恒}
\ }.
\tag{21}
$$
这就是单粒子量子力学中的**量子诺特定理**。它把 [D10](D10-hamiltonian.md) §3 的判据补成对称性陈述：D10 已知道“对易则期望值守恒”；这里由 Stone 定理进一步知道，对易的自伴算子是某个连续酉对称的生成元。反过来，每个不显含时间的自伴守恒量都由 Stone 定理生成一个连续酉对称。时间平移是 $\hat Q=\hat H$ 的特例，已在 [D10](D10-hamiltonian.md) §1–§3 处理，本卡不再重推。

---

## 6. 生成元如何作用在算符上

### 6.1 一阶变分

设 $\hat U(\theta)=e^{-i\theta\hat Q}$。由 [D07](D07-exponential-map-and-bch.md) §2 的共轭公式，
$$
\hat U(\theta)^{-1}\hat A\hat U(\theta)
=e^{i\theta\operatorname{ad}_{\hat Q}}\hat A
=\hat A+i\theta[\hat Q,\hat A]+\mathcal O(\theta^2).
\tag{22}
$$
保留到参数 $\theta$ 的一阶项，得无穷小变分
$$
\delta\hat A=i\theta[\hat Q,\hat A].
\tag{23}
$$
多参数时，保留到参数的一阶，$\delta\hat A=i\sum_a\theta^a[\hat Q_a,\hat A]$。这说明“**荷生成对称变换**”的精确含义：荷通过这个对易子改变算符。

### 6.2 空间平移校验

用 [D06](D06-momentum-translation-stone.md) §3 的空间平移校验。平移群为
$$
\hat T(a)=e^{-ia\hat p},\qquad
\hat T(a)^\dagger\hat q\hat T(a)=\hat q+a\mathbb{1}.
\tag{24}
$$
这正是 (22) 取 $\hat Q=\hat p$、$\hat A=\hat q$ 的特例，其中用到 [D00](D00-commutator-axiom.md) 的对易关系 $[\hat q,\hat p]=i\mathbb{1}$。因为 $[\hat p,\hat q]=-i\mathbb{1}$ 是中心常数，高阶对易子全部为零，故 Hadamard 展开精确截断为 (24)。取 $\theta=a$，由 (23) 得
$$
\delta\hat q=i a[\hat p,\hat q]
=i a(-i\mathbb{1})=a\mathbb{1}.
\tag{25}
$$
若 $[\hat p,\hat H]=0$（例如 [D10](D10-hamiltonian.md) §5 的自由粒子 $V=0$），则由 (21) 可知 $\hat p$ 是守恒荷，而空间平移 $\hat T(a)$ 是 $\hat H$ 的连续酉对称。

---

## 7. 一致性检验

### 7.1 退化到单参数

在单参数群中 $c_{ab}$ 只有一个指标，反对称性迫使 $c_{ab}=0$；这与 §2 中一维参数群的投影相位总能消去一致。中心项不承载单参数连续群的物理不变量，真正剩下的相位信息是群的整体拓扑。

### 7.2 Weyl 关系与对易公理

取 $\hat Q_1=-\hat p$、$\hat Q_2=-\hat q$，则 (11) 给出 $[\hat Q_1,\hat Q_2]=-i\mathbb{1}$，中心项 $c_{12}=-1$。由 [D07](D07-exponential-map-and-bch.md) §4 的交换相位公式（与 §3.5 同一计算）得到
$$
e^{ia\hat p}e^{ib\hat q}
=e^{iab}e^{ib\hat q}e^{ia\hat p},
$$
与 [D08](D08-weyl-stone-von-neumann.md) 的 Weyl 关系一致；中心项的代数形式则是 [D00](D00-commutator-axiom.md) 的 $[\hat q,\hat p]=i\mathbb{1}$。两条道路在符号上相容。

### 7.3 整体相位

若 $\hat Q=c\mathbb{1}$，则 $\hat U(\theta)=e^{-ic\theta}\mathbb{1}$ 在射线上是恒等变换，生成元只产生整体相位，不产生非平凡守恒荷。这与 §1 中“对称实现只在整体相位下唯一”的讨论相容。

### 7.4 时间平移

取 $\hat Q=\hat H$、$\hat U(\theta)=e^{-i\theta\hat H}$，则 (21) 退化为时间平移的守恒陈述；[D10](D10-hamiltonian.md) §1–§3 已经建立该特例，本卡只把它纳入对称性框架，不重复推导。

### 7.5 自由粒子

取 $V=0$，则 $[\hat p,\hat H]=0$。由 (21)，$\hat p$ 是守恒荷；由 §6.2，$\hat T(a)$ 是 $\hat H$ 的连续酉对称。这个例子同时检验了“$\hat Q$ 与 $\hat H$ 对易 $\Leftrightarrow$ 连续酉对称”和“$\hat Q$ 的谱分布守恒”。

### 7.6 二次卡西米尔到角动量

取 $SO(3)$ 的 $k_{ab}=\delta_{ab}$，则 (13) 中的 $\hat C$ 是轨道角动量平方；在中心项已消去的提升中它满足 (14)，并与三个角动量生成元对易。具体角动量表示与球谐函数属下游。

---

## 8. 边界

1. **Wigner 定理要求 $\dim\mathcal H\ge2$。** 一维情形的射线空间退化为单点，不能承载非平凡对称；本卡不讨论一维例外。
2. **本卡只处理纯态射线的运动学对称；混合态只通过 (5) 在酉分支延拓。** 反酉变换不进入连续单参数族，本卡不讨论时间反演等离散反酉对称。
3. **单参数线性化只对参数群 $\mathbb R$ 给出。** 多参数情形只说局部提升；一维群 $S^1$ 可有非平凡的绕数相位，不能把这里的单参数消相位结论无条件推广。全局提升是否存在还要看群的整体拓扑与中心扩张；$c_{ab}$ 不是唯一障碍，$SO(3)$ 的半整数自旋就是中心项为零但整体投影表示非平凡的例证。
4. **§3 的 $n$ 维连通李群与局部酉提升是额外假设。** 它不是从运动学对称自动推出的；对非连通群、非李群或量子化群，这一框架不直接适用。
5. **本卡只处理单参数与有限维局部李代数。** 不展开具体群的不可约表示，也不处理场论中的无穷维对称代数。
6. **$C$ 的“二次”限制。** 高阶卡西米尔算子存在，但本卡只由实对称 $k^{ab}$ 构造二次项；中心项不可消去时，纯二次公式不适用，需要把中心生成元与可能的线性项一并纳入。
7. **Schur 引理只用于不可约表示。** 可约表示中 $\hat C$ 只与生成元对易，不一定作用为常数；本卡不展开表示分解。
8. **算符可能无界。** 生成元的存在、自伴性与定义域按 [D06](D06-momentum-translation-stone.md) 与 [D10](D10-hamiltonian.md) 的约定处理；本卡不重证无界算子的定义域细节。
9. **没有引入新的物理公理。** Wigner 定理、Bargmann 线性化、联合谱定理、Schur 引理与标准李代数事实是外部数学输入；本卡新增的是它们与单粒子算子语言的接口。
10. **$SO(3)$ 与 $SU(2)$ 只是示例。** 本卡未建立任意紧李群的完整表示论；三维转动、轨道角动量与半整数自旋的显式构造属下游。

---

## 9. 自检

- [ ] 写出射线与跃迁概率，并说明量子对称的定义
- [ ] 说出 Wigner 定理的两条实现分支、唯一性的含义，以及连续性为什么排除反酉分支
- [ ] 单参数投影相位的群律是什么？结合律给出哪条二上闭链条件？
- [ ] 证明重选提升按 (8) 改变相位；为什么参数群 $\mathbb R$ 的一维情形可以线性化，而 $S^1$ 不行？
- [ ] 由 Stone 定理得到生成元；生成元在什么意义下唯一？
- [ ] 由 BCH 得到 (11)；为什么 $C_{ab}^{\,c}$ 是结构常数，$c_{ab}$ 是中心项？
- [ ] 推导 (12)；什么条件下 $c_{ab}$ 可以消去？中心荷与群拓扑投影表示的区别是什么？
- [ ] 验证 Weyl 关系与 $[\hat q,\hat p]=i\mathbb{1}$ 来自同一中心项
- [ ] 构造二次卡西米尔算子；写出 (14) 两组条件并说明第一行是伴随不变性
- [ ] 非退化不变双线性型为什么迫使中心项 $c=0$？
- [ ] 证明 (21) 的两个方向，并说明为什么谱投影给出整个测量分布的守恒
- [ ] 求 $\delta\hat q$ 并验算 $\hat Q=\hat p$ 的空间平移
- [ ] 指出本卡至少三处失效条件
