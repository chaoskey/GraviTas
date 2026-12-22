# N005 · 单粒子量子力学的算子地基

> 写于 2026-11-08 · 更新 2026-12-22 · 关联：全部 14 张推导卡片（[D00](../derivations/D00-commutator-axiom.md)–[D13](../derivations/D13-symmetry-generators-conservation.md)），网格见 [derivations/README](../derivations/README.md)
> 目标：把网格里的**所有结论**用白话讲一遍。**不证**——证明在卡片里，这里只讲"它在说什么""它用在哪""坑在哪"。
> 用途：读完这一页，应当能独立复述每一条结论，并知道去哪找它的证明。
> 约定：$\hbar=1$、$k_{\mathrm{B}}=1$；$[\hat q,\hat p]=i$；$q$ 既是坐标也是本征值，需要第二个位置标签时用 $q'$。

---

## 0. 全景：一句话与一张图

**一句话**：从一条对易关系出发，造出"能测的量"，把它算成一个"温度"，最后回到连续对称的生成元与守恒量。

**分层结构**：

- **公理**：D00 对易关系（附：谱与自伴的定义、接口约定）；D03 态与 Born 规则。
- **地基**：D01 谱定理 → D02 核空间谱定理 → D04 位置算子与位置表象 → D05 函数演算与积分核（含核、对角判据、乘积核）；另有 D03 Born 规则（用到 D02 的广义本征态密度）、D08 唯一性，以及 D11 中的迹。
- **代数**：D07 指数映射与 BCH 三条闭式 → D08 Weyl 关系与表示唯一性；另有 D09 不确定关系。
- **表象**：D06 动量算子（核、微分形式、平移）→ D06 平面波与动量完备性 → D08 Weyl 关系与表示唯一性。
- **演化**：D10 Hamiltonian 与时间演化（演化公设、薛定谔、海森堡、Ehrenfest、相互作用、自由传播子与波包）。
- **统计**：D10 → D11 路径积分与配分函数 → D12 密度矩阵与热力学。
- **对称**：D00、D01、D03、D06、D07、D08、D10、D12 → D13 量子对称性、生成元与守恒律（射线对称、投影表示、中心荷、卡西米尔与量子诺特）。

**读法**：每一节先给一句白话，再给式子，再给"卡片出处"。**卡片的编号即拓扑序**——任何一张的输入都比它自己小。

---

## 1. 输入：一条公理、一条接口、一条测量规则

### 1.1 对易关系（[D00](../derivations/D00-commutator-axiom.md)）

$$
[\hat q,\hat p]=i
$$

**白话**：位置与动量这两个量，不能同时被确定——这一条不是推出来的，是**输入**。

**它为什么是公理**：既不是定理（推不出来），也不是定义（$\hat q,\hat p$ 已由"可观测量 = 自伴算子"确定了，对易子是**额外**加的一条）。它是量子化的**唯一**输入项。

**顺带把另一条接口点名**：**可观测量对应自伴算子**。这不是推出来的，也不是定义能给的——它是量子力学与数学之间的接口（数学上自伴算子保证谱落在实轴、且有谱分解，物理要求测量读数是实数）。**本笔记把它当定义接受。**

**它有严格版本**，叫 Weyl 关系（见 §4.1）：指数化之后两边都是有界算子，避开无界算子的定义域麻烦。**两个方向不对称**：Weyl 能推出对易子，反过来不行（除非再补"自伴 + 公共不变域 + 强连续"）。

### 1.2 态与测量：Born 规则（[D03](../derivations/D03-born-rule.md)）

**先把态写成一个矢量**：$\lvert\psi\rangle$，取单位长 $\langle\psi\lvert\psi\rangle=1$。**这不是最终答案**——本节末尾会说明，它只是"射线"挑出来的代表元。

**Born 规则【公理】**：谱定理告诉你 $\hat A$ 是一堆投影；Born 规则告诉你，**把投影夹在态中间**，得到的数就是概率：

$$
p(B)=\langle\psi\lvert E(B)\lvert\psi\rangle
$$

三种对象要分清：$E(B)$ 是**算子**（谱定理给），$\langle\psi\lvert E(B)\lvert\psi\rangle$ 是**数**（Born 规则给），$d\langle\psi\lvert E(\lambda)\lvert\psi\rangle$ 是**测度**。

**由 Born 推出态的结构**：

- 乘 $c$：$p(B)\to\lvert c\rvert^{2}p(B)$——**没有测量能察觉**，所以态是**射线**（等价类）；
- $p(\mathbb{R})=\langle\psi\lvert\psi\rangle$——**要概率总和为 $1$，就必须归一**。

**所以**：态是**射线**；单位矢量是它的**代表元**。**这两条都是 Born 的后果，不是前提。**

**三条的地位**：态是**定义**，$p(B)$ 是**公理**，期望值 $\langle\hat A\rangle=\langle\psi\lvert\hat A\lvert\psi\rangle$ 是**定理**（把 Born 代进期望值的定义、再用谱分解即得）。**本卡真正的输入只有一条。**

**别把公理说成“$E(B)$ 的期望值”**：$E(B)$ 的期望由上面的公式算出，是**定理**；Born 规则真正加的是“**这个数就是概率**”。

**两条推论**：

- **概率归一**：$E(\mathbb{R})=\mathbb{1}$，故 $p(\mathbb{R})=1$；
- **本征态必得本征值**：$\hat A\lvert\psi\rangle=a\lvert\psi\rangle$ 时 $\langle\hat A\rangle=a$、$\langle\hat A^{2}\rangle=a^{2}$，方差为零，故 $p(\{a\})=1$（七步推导见 [D03](../derivations/D03-born-rule.md) §4）——**点谱**才成立（连续谱时 $E(\{q\})=0$）。矢量式与数值式等价：$E(\{a\})\lvert\psi\rangle=\lvert\psi\rangle \iff \langle\psi\lvert E(\{a\})\lvert\psi\rangle=1$。

**它与 D02 的接头（本卡的第三个角色）**：把 Born 规则代进 D02 §4 的（9）式 $E(B)=\int_B\sum_k\lvert\lambda,k\rangle\langle\lambda,k\rvert\,d\mu$，得

$$
p(B)=\int_B\sum_k\bigl\lvert\langle\lambda,k\lvert\psi\rangle\bigr\rvert^{2}\,d\mu(\lambda)
$$

即 $dp=\sum_k\lvert\langle\lambda,k\lvert\psi\rangle\rvert^{2}d\mu$——**"波函数模方等于概率密度"就在这里落地**。无简并、取 $d\mu=dq$ 时退成 $dp=\lvert\psi(q)\rvert^{2}dq$；连续谱单点测度为零，所以 $p(\{q\})=0$ 而密度 $\lvert\psi(q)\rvert^{2}$ 可以不零。**它继承 D02 的相容性条件（8），不是无条件的。**

**它不管什么**：不管"为什么是概率"、不管坍缩。坍缩（测量后态变成 $E(B)\lvert\psi\rangle/\sqrt{p}$）是**额外**假设，不用它也能算期望值。

---

## 2. 地基：让算子"可算"

### 2.1 谱定理（[D01](../derivations/D01-spectral-theorem.md)）

**白话**：任何一个自伴算子，都能拆成一族**互相垂直的投影**，权重是它的谱。

$$
\hat A=\int_{\sigma(\hat A)}\lambda\,dE(\lambda),
\qquad
\int dE(\lambda)=E(\mathbb{R})=\mathbb{1}
$$

其中 $E$ 是**投影值测度**：把每个 Borel 集 $B$ 映成一个投影 $E(B)$，满足 $E(\mathbb{R})=\mathbb{1}$、可数可加（和按**强收敛**理解：部分和是递增投影、被 $\mathbb{1}$ 压住）；给定 $\hat A$，它是唯一的。

**两条性质就是定理的全部内容**：投影拼回整个空间；算子按权重把投影加起来。

**"拼回空间"有两个式子，别混**：$E(\mathbb{R})=\mathbb{1}$ 是**定义**（测度归一）；$E(\sigma(\hat A))=\mathbb{1}$ 是**定理**（谱即支撑，谱外没有分量）。两者由 $E(\mathbb{R}\setminus\sigma(\hat A))=0$ 连起来。

**为什么值必须是投影**：$E(B)$ 是 $\mathbf{1}_B$ 在"$f\mapsto f(\hat A)$"下的像。$\mathbf{1}_B^2=\mathbf{1}_B$ 逼出幂等，实值逼出自伴——**幂等 + 自伴 = 正交投影**；正交才有勾股，才有 $p(B)+p(B^c)=1$。

**它还给四样东西**（下游天天用）：

- **函数演算**：$f(\hat A)=\int f(\lambda)\,dE(\lambda)$——把谱上的 $\lambda$ 换成 $f(\lambda)$；$f$ 无界时按定义域 $\int\lvert f\rvert^{2}d\langle\psi\lvert E\lvert\psi\rangle<\infty$ 理解；
- **谱的位置**：$\sigma(\hat A)$ 是 $E$ 的**支撑**（每个邻域里 $E\neq0$，这里的 $0$ 是**零算子**）；$E(\{\lambda\})\neq0$ 的点是**点谱**。两条都能证，证明见 [D01](../derivations/D01-spectral-theorem.md) §2、§3；
- **乘法律**：$E(B)E(B')=E(B\cap B')$。**它不是假设**——定义只要"可数可加 + 值是投影"，不交时两投影之和仍是投影，逼出正交，再由拆分得到交集律。**由它还得范数形式** $\lVert g(\hat A)\psi\rVert^{2}=\int\lvert g\rvert^{2}d\mu_\psi$（有界四步、无界截断），[D01](../derivations/D01-spectral-theorem.md) §2 与 §3 的证明都靠它；
- **对角化模型**：谱简单时 $\hat A$ 酉等价于"乘以 $\lambda$"——换一组基之后它**只做乘法**，各点互不混合；$f(\hat A)$ 就是乘以 $f(\lambda)$，$E(B)$ 就是乘以指示函数 $\mathbf{1}_B$。**"让 $\hat q$ 对角"的严格含义就是这个。** 构造与验证（构造 $U_0$、等距、连续延拓、验证乘法）见 [D01](../derivations/D01-spectral-theorem.md) §5，结论就是 $(U\hat A\psi)(\lambda)=\lambda(U\psi)(\lambda)$；**它是推论，但需要"存在循环矢量"这个前提**——没有它，结论退成直和形式。

**它不给什么**（很重要）：

| 不给 | 后果 |
|---|---|
| 连续谱时不给本征矢 | $E(\{q\})=0$，所以不存在平方可积的 $\psi$ 满足 $\hat q\psi=q\psi$ |
| 不告诉你谱是什么 | 谱由你选的算子与边界条件决定 |
| 不固定归一化 | 系数是约定 |

**顺手一句**：定义域那串条件不是物理，只是"权重太大会发散，定义域要挑"——**收敛性的记账**。

### 2.2 核空间谱定理（[D02](../derivations/D02-gelfand-maurin.md)）

**问题**：谱定理给"一族**投影**"，我们要"一族**矢**"——**这不是换记号能得到的**：抽象 $E$ 不保证有密度 $\lvert F_\lambda\rangle\langle F_\lambda\rvert$，更不保证有本征矢，必须换空间并引用另一条定理。**矢不在 $\mathcal{H}$ 里**——连续谱时 $E(\{q\})=0$，得给 $\lvert q\rangle$ 另找一个住处。

**三层空间**：

$$
\Phi\;\subset\;\mathcal{H}\;\subset\;\Phi^{\times}
$$

| 层 | 是什么 | 角色 |
|---|---|---|
| $\Phi$ | 好函数（Schwartz 函数） | **测试探针**：好到"取值"有意义 |
| $\mathcal{H}$ | 平方可积函数 | **态** |
| $\Phi^{\times}$ | 连续线性泛函 | **广义对象**：$\lvert q\rangle$ 住这 |

**三层各管一件事**：$\Phi$ 让"取值"**连续**（对 $L^{2}$ 函数，改一个点值不变，取值无意义）；$\Phi^{\times}$ 给"取值"一个**住处**（取值只是 $\Phi$ 上的连续泛函，不是 $\Phi$ 的元素）；$\mathcal{H}$ 让"**概率、自伴、谱**"有定义（$\Phi$ 按 $L^{2}$ 范数不完备，$\Phi^{\times}$ 没有内积；$\mathcal{H}\subset\Phi^{\times}$ 的嵌入靠 Riesz 表示）。

**条件**（五条，实则三句）：$\mathcal{H}$ 可分；$\Phi$ 是核空间、连续稠密地嵌进 $\mathcal{H}$；$\hat A$ 自伴，且**连续地**把 $\Phi$ 映回 $\Phi$（不只是 $\subset$——要连续，$\hat A F_{\lambda,k}$ 才有意义）。

**定理两条**：

- **本征方程**：存在 $F_{\lambda,k}\in\Phi^{\times}$（$k$ 跑重数），使 $\hat A F_{\lambda,k}=\lambda F_{\lambda,k}$——**这是对偶空间里的等式**，等价写法是 $\Phi$ 上的数 $F_{\lambda,k}(\hat A\phi)=\lambda\,F_{\lambda,k}(\phi)$；
- **完备性（内积表示）**：$\langle\phi\lvert\psi\rangle=\int_{\sigma(\hat A)}\sum_k F_{\lambda,k}(\phi)\,\overline{F_{\lambda,k}(\psi)}\,d\mu(\lambda)$——**只对 $\phi,\psi\in\Phi$ 成立**。

**Dirac 翻译**：$F_{\lambda,k}\equiv\lvert\lambda,k\rangle$，$F_{\lambda,k}(\phi)\equiv\langle\phi\lvert\lambda,k\rangle$。**$\lvert\lambda,k\rangle$ 与 $\langle\lambda,k\rvert$ 是同一个元素的两副身份**（$\Phi^{\times}$ 本就是"泛函"空间，元素既是矢量又是泛函），唯一的翻译公式是 $\langle\lambda,k\lvert\psi\rangle=\overline{\langle\psi\lvert\lambda,k\rangle}$——**（4）里那个共轭就是它**。而 $\langle\lambda,k\lvert\lambda',k'\rangle$ 严格说没有定义，只是 $\delta_{kk'}\delta(\lambda-\lambda')$ 的简写。

**与 D01 的接头（全卡的重点）**，分三步：

1. **指示函数**：$\mathbf{1}_B(\hat A)=E(B)$（由 D01 的函数演算 + $E(\sigma)=E(\mathbb R)$ + 乘法规则）；
2. **不能写算子等式**：$E(B)\lvert\lambda,k\rangle=\mathbf{1}_B(\lambda)\lvert\lambda,k\rangle$ 要 $E(B)\Phi\subseteq\Phi$，这不成立（$\hat q$ 时 $E(B)\phi=\mathbf{1}_B\phi$ 在 $\partial B$ 跳变）；"保 $\Phi$"对函数演算不封闭——多项式保，跳变函数不保；
3. **改用一列好函数逼近**：取 $g_n\in C_c^{\infty}$、$g_n\to\mathbf{1}_B$，把 $E(B)\phi$ 换成 $\Phi$ 里的 $g_n(\hat A)\phi$，用（4）再取极限，得

$$
E(B)=\int_B\sum_k\lvert\lambda,k\rangle\langle\lambda,k\rvert\,d\mu(\lambda),
\qquad
dE(\lambda)=\sum_k\lvert\lambda,k\rangle\langle\lambda,k\rvert\,d\mu(\lambda)
$$

**左边是 D01 的投影，右边是 D02 的外积积分**——D01 的抽象 $E$ 在这里有了密度。两式都是**弱等式**：要夹在 $\langle\phi\lvert\,\cdot\,\lvert\psi\rangle$ 里才是数。

**代价要说清**：第 3 步用了一条相容性 $\langle g(\hat A)\psi\lvert\lambda,k\rangle=g(\lambda)\langle\psi\lvert\lambda,k\rangle$（$g\in C_c^{\infty}$）。它**不由（3）推出**——（3）只对多项式归纳成立；对 $\hat q,\hat p$ 与 $\mathcal S$ 可逐点验算。这是 D02 唯一的额外输入。

**无简并时**（$k$ 只剩一项）退成 $dE=\lvert\lambda\rangle\langle\lambda\rvert\,d\mu$，且可取 $\mu=\mu_{\psi_0}$（$\psi_0$ 为循环矢量，[D01](../derivations/D01-spectral-theorem.md) §5）——**这就是 D01 的对角化模型**。

**两点要看清**：

- $F_\lambda$ 住在 $\Phi^{\times}$，**不在 $\mathcal{H}$ 里**——这才是"广义"二字的全部含义；
- $\mu$ 是**谱测度**，不一定是 Lebesgue。把它选成 $dq$ 是后来的约定（[D04](../derivations/D04-position-eigen-equation.md) §2）。

**一句话记住三层**：$\lvert q\rangle$ 是**"取值"这个动作的严格化身**。

### 2.3 位置算子与位置表象（[D04](../derivations/D04-position-eigen-equation.md)）

**白话**：把 2.2 的定理取 $\hat q$，就得到位置基。**位置基的"四件套"里两条是定理特化、一条是选择、一条是代入**：

$$
\hat q\lvert q\rangle=q\lvert q\rangle,
\qquad
\mathbb{1}=\int\lvert q\rangle\langle q\rvert\,dq,
\qquad
\hat q=\int q\,dq\,\lvert q\rangle\langle q\rvert,
\qquad
\langle q\lvert q'\rangle=\delta(q-q')
$$

**五步**：

1. 取 $\hat A=\hat q$、$F_\lambda=\lvert q\rangle$、$\lambda=q$——本征方程与带 $d\mu$ 的完备性立刻落下（D04 §1）；
2. **选择** $d\mu(q)=dq$：用 $\rho(q)$ 的同步缩放说明它等价于固定 $\lvert q\rangle$ 的尺度（D04 §2），其中 $\rho=dq/d\mu$、$\sigma=d\mu/dq$ 互为倒数；
3. 代入谱定理 $\hat q=\int q\,dE(q)$，得算子式与 $f(\hat q)$ 的展开（D04 §3）；
4. 代入 $\int dE=\mathbb{1}$，得 $dq$ 版完备性（D04 §3）；
5. 用 $\delta$ 的核定义读出 $\langle q\lvert q'\rangle=\delta$（D04 §4）。

**归属**：本征方程在 D04 §1；$d\mu$ 版完备性在 §1；尺度选择在 §2；算子式与 $dq$ 版完备性在 §3；**$\delta$ 归一化在 §4**。

**关键在于第 2 步是"选择"**：定理给的只是 $d\mu$，密度形式是我们挑的。

### 2.4 $\delta$ 归一化（[D04](../derivations/D04-position-eigen-equation.md) §4）

$$
\langle q\lvert q'\rangle=\delta(q-q')
$$

**它不是 $\mathcal{H}$ 的内积**——$\lvert q\rangle$ 不在 $\mathcal{H}$ 里，这是对偶配对下的分布：对任意 $\phi\in\Phi$，

$$
\phi(q')=\int\langle q'\lvert q\rangle\,\phi(q)\,dq
$$

而 $\delta$ 的定义式正是 $\phi(q')=\int\phi(q)\delta(q'-q)dq$；两式对所有 $\phi$ 相同，故 $\langle q\lvert q'\rangle=\delta$。

**它不是新公理**：选定 $d\mu(q)=dq$（D04 §2）之后，它就是完备性 $\mathbb{1}=\int\lvert q\rangle\langle q\rvert dq$ 在对偶意义下的表现。换成一般密度 $\sigma=d\mu/dq$，它变成 $\delta/\sigma$。

**它不需要"再证一遍"**：$\langle q\lvert q'\rangle$ 是**恒等算子的核** $K_{\mathbb{1}}$，而恒等算子的核就是 $\delta$——这是 $\delta$ 的定义本身。核的一般定义与三个例子（$K_{\mathbb{1}}=\delta$、$K_{\hat q}=q\delta$、$K_{E(B)}=\mathbf{1}_B\delta$）见 [D05](../derivations/D05-functional-calculus-and-kernel.md) §3。

**系数与权重必须一起改**（$w\,c=1$）。两套常用方案：

| 方案 | $\langle q\lvert q'\rangle$ | $\langle p\lvert p'\rangle$ | $\langle q\lvert p\rangle$ |
|---|---|---|---|
| 本仓库（对称，与文章一致） | $\delta(q-q')$ | $\delta(p-p')$ | $e^{ipq}/\sqrt{2\pi}$ |
| 另一套（常用） | $\delta(q-q')$ | $2\pi\delta(p-p')$ | $e^{ipq}$ |

**混用必错**，且错得不显眼（只差 $\sqrt{2\pi}$ 的因子）。

### 2.5 函数演算与积分核（[D05](../derivations/D05-functional-calculus-and-kernel.md)）

**白话**：把函数作用在算子上，就是"**把谱上的 $\lambda$ 换成 $f(\lambda)$**"。
$$
f(\hat A)=\int f(\lambda)\,dE(\lambda),
\qquad
f(\hat q)=\int dq\,f(q)\,\lvert q\rangle\langle q\rvert
$$

**两种定义 + 一种特化**——**幂级数与谱分解是并列的两个定义**（前者不需要谱定理），本征基展开只是后者的特化。**谱分解那条的定义域与范数形式在 [D01](../derivations/D01-spectral-theorem.md) §1，这里不再抄**：

1. **幂级数**（**定义**，不需要谱定理）：只对解析函数、收敛半径内有效；
   $$
   f(\hat A)\equiv\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}\,\hat A^{n}
   $$
   
2. **谱分解**（**定义**，需谱定理，最一般）：$f(\hat A)\equiv\int f(\lambda)\,dE(\lambda)$——定义域、范数、$E$ 的来历全见 [D01](../derivations/D01-spectral-theorem.md) §1。
   
3. **本征基展开**（**不是独立定义**，是第 2 条的"简单谱"特化，也就是 [D04](../derivations/D04-position-eigen-equation.md) §3 的（9）写成一般谱）：实际计算用这个。
   $$
   f(\hat A)=\int da\;f(a)\,\lvert a\rangle\langle a\rvert
   $$
   

**两个定义为什么一致（这是定理，不是定义的复述）**：

- **第一步**：矩性质 $\int\lambda^{n}dE=\hat A^{n}$ 给出多项式逐项相等；矩性质靠**函数版乘法律**，分三层（指示函数用 [D01](../derivations/D01-spectral-theorem.md) §4 的乘法律，简单函数用线性，一般函数用逼近 + 保范）；
- **第二步**：有界函数演算**保范** $\lVert\int g\,dE\rVert=\sup_{\sigma}\lvert g\rvert$，故"谱上一致收敛"传到"算子范数收敛"。

**部分和恒等 + 两边都收敛 ⇒ 极限相同。** 缺"保范"传不过去，缺"逐项相等"起点就断。

**六条性质，分量不同**：

| 组 | 内容 |
|---|---|
| 已证（一条） | 同态 $(fg)(\hat A)=f(\hat A)g(\hat A)$——就是函数版乘法律 |
| 定义直接给（一条） | $[f(\hat A),\hat A]=0$ |
| 由谱映射读出（两条） | $f(\hat A)$ 自伴 $\iff$ $f$ 实值；$f(\hat A)$ 酉 $\iff$ $\lvert f\rvert=1$ |
| 本卡要证（一条） | 谱映射 $\sigma(f(\hat A))=\overline{f(\sigma(\hat A))}$（$f$ 连续） |
| 引用 [D01](../derivations/D01-spectral-theorem.md)（一条） | 范数 $\lVert f(\hat A)\rVert=\sup\lvert f\rvert$（$f$ 连续；一般 Borel 函数用本质 sup） |

**前提是 $\hat A$ 自伴**。非自伴没有谱定理，只有 Dunford 演算——**这就是量子力学要求可观测量自伴的数学理由**。

**同一张卡的后半：位置表象的核。** 算子在 $q$ 基下的"矩阵元表格"就是积分核

$$
K_A(q,q')\equiv\langle q\lvert\hat A\lvert q'\rangle
$$

它是离散矩阵 $A_{mn}$ 的连续版本，作用在波函数上是积分变换 $(\hat A\psi)(q)=\int K_A(q,q')\psi(q')dq'$。**$\langle q\lvert q'\rangle$ 不是内积，而是恒等算子的核** $K_{\mathbb{1}}=\delta(q-q')$。三个基本例（$\delta$、$q\delta$、$\mathbf{1}_B\delta$）都对角，见 §2.4。

**对角判据**：

$$
\bigl[\hat q,f(\hat q)\bigr]=0
\quad\Longrightarrow\quad
K_{f(\hat q)}(q',q'')=f(q')\,\delta(q'-q'')
$$

**白话**：形如 $f(\hat q)$ 的算子与 $\hat q$ 对易，在 $q$ 基下其核必然对角。**证明就一步**：展开对易子，两侧各用一次本征方程，得 $(q'-q'')T=0$——对角线外为零，对角线上"无限大"，只能是 $\delta$。**为什么不能是 $\delta'$**：乘回 $(q'-q'')$ 验算，$\delta$ 给 $0$（合要求），$\delta'$ 给 $-\delta$（不合）。**用途**：$V(\hat q)$ 在 $q$ 基对角，所以路径积分里位能那块可以直接提出来。反过来，“任意与 $\hat q$ 对易的算子都是某个 $f(\hat q)$”需要交换子定理，本笔记不把它当作已证结论。

**乘积核**：

$$
K_{AB}(q',q'')=\int dq\;K_A(q',q)\,K_B(q,q'')
$$

**白话**：两个算子相乘，等于"中间插一张快照再积分"——就是连续版矩阵乘法。连乘 $N$ 次就有 $N-1$ 个中途位置，取极限就是一条路径：**路径积分的代数引擎就是这一条**。

### 2.6 迹（[D11](../derivations/D11-path-integral.md) §4.1）

**白话**：迹就是"对角元之和"，而且**跟选哪组基无关**。

$$
\mathrm{Tr}\,\hat A=\sum_n\langle n\lvert\hat A\lvert n\rangle
=\int dq\,\langle q\lvert\hat A\lvert q\rangle
=\int dp\,\langle p\lvert\hat A\lvert p\rangle
$$

**基无关是证出来的**：插入两组完备性，用 $\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq}$ 与 $\langle p\lvert p'\rangle=\delta(p-p')$ 让积分塌成 $\delta$。

**四条性质**：线性、循环 $\mathrm{Tr}(AB)=\mathrm{Tr}(BA)$、正定、相似不变。

**循环性是后面"把路径两端焊起来"的前提**——$e^{-\beta H}$ 的迹不依赖切点放在哪。

---

### 2.7 表示唯一性（[D08](../derivations/D08-weyl-stone-von-neumann.md)）

**白话**：给定 $[\hat q,\hat p]=i$，有限自由度下"位置与动量算子"**只有一套**——差一个换基。

三个词要先懂：

- **表示**：把抽象的对易关系落到具体空间与算子上；
- **不可约**：不能拆开（可约 = 几份拷贝堆在一起）；
- **酉等价**：差一个保长度的换基，物理一样。

**它意味着**：$\hat q\to q$、$\hat p\to-i\partial_q$ 不是"挑了个方便的"，是**唯一**的选择（差等价）。所以 D06 的平面波是**定理**不是约定。位置表象、$\sigma(\hat q)=\mathbb R$ 与谱简单性，也不再是 [D04](../derivations/D04-position-eigen-equation.md) 的模型输入，而是由不可约性 + Weyl 关系逼成的结论。可约时是带重数的直和：多一个自由度（$L^2(\mathbb R^n)$）与多一份重数（自旋，如 $L^2(\mathbb R)\otimes\mathbb C^2$）是两回事。装备空间 $\Phi\subset\mathcal H\subset\Phi^\times$ 只是同一个 $\mathcal H$ 的内外两层，不是另一个态空间。

**它何时失效**：无穷自由度（量子场论）——表示不唯一，Fock 只是一个选择，真空/热态/$\theta$ 真空互不等价。

## 3. 算子代数：算子的"四则运算"

### 3.1 指数映射与 BCH 三条闭式（[D07](../derivations/D07-exponential-map-and-bch.md)）

**白话**：把两个指数算子相乘或交换次序，代价是一串**嵌套对易子**；一旦这串对易子退化成一个**数**，代价就塌成一个标量因子，并且可以精确分给两半。

**第一步：共轭能穿进函数里**（§1.2）。

$$
e^{A}f(B)\,e^{-A}=f\bigl(e^{A}Be^{-A}\bigr)
$$

**白话**：算 $e^{A}f(B)e^{-A}$ 不必碰 $f$，只需算**单个算子**的共轭 $e^{A}Be^{-A}$，再套上 $f$。

**第二步：单个算子的共轭 = 嵌套对易子级数**（§2.2，Hadamard 引理）。

$$
e^{A}Be^{-A}=\sum_{n=0}^{\infty}\frac{1}{n!}\,\mathrm{ad}_A^{\,n}B,
\qquad
\mathrm{ad}_A X\equiv[A,X]
$$

**白话**：共轭的无穷小生成元是对易子；这是**恒等式**，不是近似。系数是 $\frac{1}{n!}$，不是组合数。

**第三步：对易子是数时，级数只剩两项**（§3.2）。

$$
[A,B]=c\mathbb{1}
\quad\Longrightarrow\quad
e^{A}Be^{-A}=B+c\mathbb{1}
$$

**白话**：$\mathrm{ad}_A^{2}B=[A,c\mathbb{1}]=\mathbb{0}$，多米诺骨牌全倒。**与 $c$ 大小无关**；$c\neq0$ 在有限维无解（迹）。

**第四步：交换两个指数算子只差一个相位**（§4.1）。

$$
e^{A}e^{B}=e^{c}\,e^{B}e^{A}
$$

**它只定比值**：两式相除恒得 $e^{c}$，对 $\lambda$ 参数族全部成立，**定不出** $c/2$；另外只有 $A,B$ 自伴时 $c$ 才纯虚（取伴随得 $c=-\bar c$），$e^{c}$ 才是相位。

**第五步：加上对 $t$ 求导，才锁死 $c/2$**（§5.2）。

$$
e^{A}e^{B}=e^{c/2}e^{A+B},
\qquad
e^{B}e^{A}=e^{-c/2}e^{A+B},
\qquad
e^{A/2}e^{B}e^{A/2}=e^{A+B}
$$

**白话**：对 $F(t)=e^{tA}e^{tB}$ 求导会得到 $\dot F=(A+B+tc)F$，那个 $tc$ 积分一次就给出 $\frac{1}{2}$。第三条说明 $e^{A+B}$ 是正反两个次序的**对称中点**。

**一句话记住分工**：$c/2$ 是"单一次序相对中点"，$c$ 是"两个次序之间"；前者要连续参数，后者只要代数。

### 3.2 不确定关系（[D09](../derivations/D09-uncertainty.md)）

$$
\Delta q\,\Delta p\ge\frac{1}{2}
$$

**白话**：同一条波函数上，两个量的弥散不能同时很小。**与"测量会扰动"无关**——证明里没有"测量"二字。

**证明骨架**：移到均值处 → Cauchy–Schwarz → 拆成反对易子（实）与对易子（虚）→ 丢掉实部 → 得 $\lvert i/2\rvert^{2}=1/4$。

**其中 $\{A,B\}=AB+BA$ 叫反对易子**，与对易子 $[A,B]=AB-BA$ 相对。

**加强版（薛定谔）**：不丢实部，得 $(\Delta A)^2(\Delta B)^2\ge\operatorname{Cov}^2+\frac14\lvert\langle[\hat A,\hat B]\rangle\rvert^2$，其中 $\operatorname{Cov}=\frac12\langle\{\delta\hat A,\delta\hat B\}\rangle$ 是算子协方差。

**等号态**：Cauchy–Schwarz 取等要求两个偏移矢量共线，$\delta\hat B\psi=\mu\,\delta\hat A\psi$；Robertson 的等号还要 $\operatorname{Re}\mu=0$——对 $\hat q,\hat p$ 给出高斯态，$\operatorname{Re}\mu\neq0$ 则给出乘积更大的压缩高斯。

**两条边界**：它是态的性质，不是测量扰动；能量–时间不能照搬，时间不是自伴算子，要按 Mandelstam–Tamm 定义时间宽度。

**精确含义**：$\Delta A=0\iff\psi$ 是 $\hat A$ 的本征态；对 $\hat q,\hat p$，高斯态取等 $\Delta q\,\Delta p=1/2$，且 $\operatorname{Re}\mu=0$ 的共线条件是充分的。

---

## 4. 表象：同一件事的两种画法

### 4.1 动量算子：核、微分形式与平移（[D06](../derivations/D06-momentum-translation-stone.md)）

**核**：

$$
\langle q'\lvert\hat p\lvert q''\rangle=-i\,\delta'(q'-q'')
$$

**微分形式**：

$$
(\hat p\psi)(q)=-i\psi'(q)
$$

**平移**：

$$
e^{-ia\hat p}\lvert q\rangle=\lvert q+a\rangle,\qquad (T(a)\psi)(q)=\psi(q-a)
$$

**白话**：动量算子在位置表象里就是"求导再乘 $-i$"；它生成空间平移。

**它同样是定理不是定义**：积分核是从 $[\hat q,\hat p]=i$ 夹上位置基解分布方程得到的（[D06](../derivations/D06-momentum-translation-stone.md) §1），微分形式是它作用到波函数上的推论。定义只有 [D00](../derivations/D00-commutator-axiom.md)。

**方向陷阱**：**态标签**随 $e^{-ia\hat p}$ 往 $+a$ 走，**波函数自变量**却往 $-a$ 走（$\psi(q-a)$ 是图像右移）。两者不矛盾，差一个符号；判据是"波包往哪边跑"。

**对偶**：与空间平移对偶的是相位调制群 $e^{ik\hat q}$：$\psi(q)\mapsto e^{ikq}\psi(q)$，积分核为 $e^{ikq'}\delta(q'-q'')$，生成元是 $\hat q$（[D06](../derivations/D06-momentum-translation-stone.md) §5）。

### 4.2 平面波、完备性与傅里叶（[D06](../derivations/D06-momentum-translation-stone.md) §4）

$$
\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq},\qquad \int dp\,\lvert p\rangle\langle p\rvert=\mathbb{1}
$$

**白话**：动量本征态在位置表象里就是平面波；动量本征态也完备，权重是 $dp$。

**为什么常数是 $1/\sqrt{2\pi}$**：它让 $\langle p\lvert p'\rangle=\delta(p-p')$ 与 $\int dp\lvert p\rangle\langle p\rvert=\mathbb{1}$ 同时成立。若改用 $\langle q\lvert p\rangle=e^{ipq}$，完备性就必须配 $\frac{dp}{2\pi}$，$\langle p\lvert p'\rangle$ 也变成 $2\pi\delta$——两套只差 $\sqrt{2\pi}$ 的分配，本仓库统一用对称的那套（[D06](../derivations/D06-momentum-translation-stone.md) §6 第 4 条）。

**它不是新假设**：由位置完备性 + 平面波形式三行推出（算核 → 代重叠 → 用 $\delta$ 的傅里叶表示）。

**顺带**：波函数与其傅里叶变换互为坐标——

$$
\tilde\psi(p)=\frac{1}{\sqrt{2\pi}}\int dq\,e^{-ipq}\psi(q),
\qquad
\psi(q)=\frac{1}{\sqrt{2\pi}}\int dp\,e^{ipq}\tilde\psi(p)
$$

### 4.3 Weyl 关系与表示唯一性（[D08](../derivations/D08-weyl-stone-von-neumann.md)）

$$
e^{ia\hat p}\,e^{ib\hat q}=e^{iab}\,e^{ib\hat q}\,e^{ia\hat p}
$$

**白话**：两个平移群交换一次，代价是一个相位 $e^{iab}$。**这个相位就是中心荷。**

**为什么用指数形式**：$\hat q,\hat p$ 无界，"乘积相减"要交代定义域；指数化后两边都是有界酉算子，处处有定义。而"存在且唯一"的表示结论来自 [D08](../derivations/D08-weyl-stone-von-neumann.md)。

**对称 Weyl 算子与乘法律**：$W(a,b)=e^{i(a\hat q+b\hat p)}$ 满足 $W(a,b)W(a',b')=e^{-\frac i2(ab'-ba')}W(a+a',b+b')$（相位是相空间半面积），$W^{\dagger}$ 的共轭把 $\hat q,\hat p$ 平移到 $(-b,a)$；$W(a,0)=V(a)$、$W(0,b)=U(b)$。薛定谔表示直接满足 Weyl 关系（只用平移与乘相位），且 $W$ 在相差相位意义下构成群。

---

## 5. 统计形式：从算子到温度

### 5.1 Hamiltonian 与演化（[D10](../derivations/D10-hamiltonian.md)）

$$
\hat H=\frac{\hat p^{2}}{2m}+V(\hat q),
\qquad
\lvert\psi(t)\rangle=e^{-i\hat Ht}\lvert\psi(0)\rangle
$$

**白话**：动能 + 位能。**不是推出来的，是三条要求逼出来的**：平移要有生成元（动能）、位置测量要有势（位能）、概率要守恒（$\hat H$ 必须自伴）。

**关键**：只有自伴生成元给出酉演化，酉演化才保住概率。

**欧氏化**：$\beta=it$ 把"振荡" $e^{-iHt}$ 换成"衰减" $e^{-\beta H}$——这是下面全部内容的起点。

**三种写法，一个对象。** 态随 $t$ 走（薛定谔）；把时间依赖搬到算子上（海森堡）：$\hat A_H=\hat U^{\dagger}\hat A\hat U$ 满足 $i\frac{d}{dt}\hat A_H=[\hat A_H,\hat H]$，取期望值就是 $\frac{d}{dt}\langle\hat A\rangle=i\langle[\hat H,\hat A]\rangle$；把可解的 $\hat H_0$ 挂到算子上、只把微扰留给态（相互作用）：$i\partial_t\lvert\psi_I\rangle=\hat V_I\lvert\psi_I\rangle$。三者都在 [D10](../derivations/D10-hamiltonian.md) §2、§4。

**期望值走经典方程。** 取 $\hat A=\hat q,\hat p$（[D10](../derivations/D10-hamiltonian.md) §3）：$\frac{d}{dt}\langle\hat q\rangle=\frac{\langle\hat p\rangle}{m}$、$\frac{d}{dt}\langle\hat p\rangle=-\langle V'(\hat q)\rangle$。注意只是期望值的方程，不等于经典力学成立（$\langle V'\rangle\neq V'(\langle\hat q\rangle)$，除非窄波包）。

**解到底：自由粒子。** 传播子 $K(q,q';t)=\bigl(\frac{m}{2\pi it}\bigr)^{1/2}e^{im(q-q')^{2}/2t}$，由动量完备性与一次高斯积分得到；高斯波包演化后仍是高斯，宽度 $\Delta q(t)^{2}=\sigma^{2}+(\Delta p\,t/m)^{2}$——不确定性不会越等越紧（[D10](../derivations/D10-hamiltonian.md) §6）。

### 5.2 路径积分与配分函数（[D11](../derivations/D11-path-integral.md)）

**时间切片。** 把 $e^{-i\hat Ht}$ 切成 $N$ 片：每片误差 $O(\varepsilon^{2})$、累加 $O(t\varepsilon)\to0$；每两片之间插位置完备性，单片核是高斯：
$$
\langle q_f\lvert e^{-i\hat Ht}\lvert q_i\rangle
=\int_{q(0)=q_i}^{q(t)=q_f}\mathcal{D}q\;e^{iS[q]},
\qquad
S[q]=\int_0^t ds\Bigl[\frac{m}{2}\dot q^{2}-V(q)\Bigr].
$$
**白话**：每条折线贡献一个相位；对所有折线求和就是传播子。**记住**：$\mathcal{D}q$ 自带每片 $(m/2\pi i\varepsilon)^{1/2}$；端点不是零，是 $q_i,q_f$。

**相空间。** 在单段核里再插动量完备性，得 $\int\mathcal{D}q\,\mathcal{D}p\,e^{i\int(p\dot q-H)}$；$\mathcal{D}p$ 每片带一个 $1/2\pi$。对 $p$ 配平方积分回到坐标形式。

**欧氏化。** $t=-i\beta$ 把 $iS$ 变成 $-S_E$，振荡变衰减，得到热核
$$
K_E(q_f,q_i;\beta)=\langle q_f\lvert e^{-\beta\hat H}\lvert q_i\rangle
=\int_{q(0)=q_i}^{q(\beta)=q_f}\mathcal{D}q\;e^{-S_E[q]}.
$$
自由粒子 $K_E=\sqrt{m/2\pi\beta}\,e^{-m(q_f-q_i)^{2}/2\beta}$。

**取迹。** $Z=\mathrm{Tr}\,e^{-\beta\hat H}=\oint_{q(0)=q(\beta)}\mathcal{D}q\,e^{-S_E}$；迹与基无关（§2.6），所以可以在 $q$ 基下取。能量基下 $Z=\sum_n e^{-\beta E_n}$；连续谱用 $dN(E)$。

**两个精确例。** 自由粒子 $Z=L/\lambda_T$，$\lambda_T=\sqrt{2\pi\beta/m}$；谐振子 $Z=1/(2\sinh(\beta\omega/2))$，展开得 $E_n=\omega(n+\frac12)$。

**温度就是这一圈的长度**：$Z$ 里的 $\beta$ 同时是逆温度与虚时间周长（$q(0)=q(\beta)$），所以低温 = 长周期、高温 = 短周期；Hawking 温度 $\beta=2\pi/\kappa$ 是这句话的弯曲时空版本（下游）。

### 5.3 密度矩阵与热力学（[D12](../derivations/D12-density-matrix.md)）

$$
\hat\rho=\sum_i p_i\lvert\psi_i\rangle\langle\psi_i\rvert,
\qquad
p_i\ge0,\quad \sum_i p_i=1,
\qquad
\hat\rho_\beta=\frac{e^{-\beta\hat H}}{Z}.
$$

**白话**：纯态用一个矢描述，混合态（统计系综）用一个算子描述；热平衡还额外需要吉布斯统计假设，它本身不是酉演化推出的定理。

**密度算子与纯度**：由 $p_i$ 加权单位纯态得到迹为 $1$ 的正算子；有限迹保证非零谱是有限重、可数离散的本征值。谱分解为 $\hat\rho=\sum_a\lambda_a\lvert a\rangle\langle a\rvert$，纯态当且仅当 $\mathrm{Tr}[\hat\rho^2]=1$。任意正交基下的矩阵 $(\rho_{mn})$ 是密度矩阵：对角元是基测量概率，非对角元是相干项；同一个 $\hat\rho$ 允许不同的纯态系综分解，固定的是全部测量统计。

**测量**：混合态 Born 规则为 $p(B)=\mathrm{Tr}(\hat\rho E(B))$，期望值为 $\langle\hat A\rangle=\mathrm{Tr}(\hat\rho\hat A)$；这是 [D03](../derivations/D03-born-rule.md) 对系综的线性延拓，不是新公理。无界算子的迹与谱积分交换需要可积条件（[D03](../derivations/D03-born-rule.md) §3）。

**演化**：由 [D10](../derivations/D10-hamiltonian.md) 的酉演化得 $\hat\rho(t)=\hat U(t)\hat\rho(0)\hat U^\dagger(t)$、von Neumann 方程 $i\partial_t\hat\rho=[\hat H,\hat\rho]$；酉演化保持纯度 (13)，所以孤立系统不能自行把纯态变成混合态；$\partial_t\hat\rho=0$ 当且仅当 $[\hat H,\hat\rho]=0$。

**热平衡**：路径 A 把吉布斯态 (14) 当作“系统与热库接触、只看系统”的统计输入，并检验其归一化、正性、自伴性与平稳性；路径 B 若额外假设最大熵原理，才用变分把它导出，那只是可选的统计解释。路径 B 中定义 von Neumann 熵 $S_{\mathrm{vN}}(\hat\rho):=-\mathrm{Tr}(\hat\rho\ln\hat\rho)=-\sum_a\lambda_a\ln\lambda_a$，后者是本征值概率分布的香农熵。

**热力学**：由 [D11](../derivations/D11-path-integral.md) 的 $Z$ 与同一个 $\ln Z$ 读出 $F=-\beta^{-1}\ln Z$、$E=-\partial_\beta\ln Z=\langle\hat H\rangle_{\hat\rho_\beta}$、$S=\beta(E-F)=\ln Z-\beta\partial_\beta\ln Z$，并证明 $S=-\mathrm{Tr}(\hat\rho_\beta\ln\hat\rho_\beta)$ 与 $-\partial_TF=S$、$E=F+TS$。谐振子 $Z_{\mathrm{osc}}$ 给出 $F,E,S$、能级权重与纯度 $\mathrm{Tr}[\hat\rho_\beta^2]=\tanh x<1$ 的检验（[D11](../derivations/D11-path-integral.md) §6）。

**位置表象**：热密度核为 $\rho(q,q';\beta)=K_E(q,q';\beta)/Z(\beta)$；自由粒子核在热波长 $\lambda_T$ 之外压低非对角相干项，这就是吉布斯态本身的热退相干，不等同于开放系统的环境诱导退相干。全同粒子、巨正则、无限体积与非平衡热化均在此卡之外。

## 6. 对称性：生成元与守恒律

**这一节把“对称”从一句口号变成算子语言。** 它回答三个问题：什么变换算量子对称？连续对称为何有自伴生成元？生成元为什么是守恒荷？主卡是 [D13](../derivations/D13-symmetry-generators-conservation.md)。

### 6.1 射线空间与 Wigner 定理（[D13](../derivations/D13-symmetry-generators-conservation.md) §1）

**白话**：纯态是射线，量子对称必须保持所有跃迁概率；Wigner 定理把这种射线双射实现成酉或反酉算子。

跃迁概率为 $w([\psi],[\phi])=|\langle\psi|\phi\rangle|^{2}$。若双射 $T$ 满足 $w(T[\psi],T[\phi])=w([\psi],[\phi])$，Wigner 定理（外部）给出一个提升 $\hat W$：它要么是酉的，要么是反酉的，且在整体相位下唯一。

**连续对称只能取酉分支。** 从恒等元出发的连续路径不能进入反酉分支；因此 D13 只处理强连续单参数酉群 $\hat U(t)$。混合态在酉分支按 $\hat\rho\mapsto\hat U\hat\rho\hat U^\dagger$ 延拓（[D12](../derivations/D12-density-matrix.md)）。

**不要混淆**：Wigner 定理只给出“运动学对称的实现”，不是“任意酉算子都叫对称”；一个酉算子是否对称，还要看它是否保持哈密顿量（见 6.5）。

### 6.2 连续单参数：投影相位与 Stone 生成元（D13 §2）

**白话**：连续对称的乘法可能多出一个整体相位；单参数时这个相位可以消掉，剩下的就是 Stone 生成元。

提升的群律为 $\hat U(s)\hat U(t)=e^{i\omega(s,t)}\hat U(s+t)$；结合律给出
$$
\omega(s,t)+\omega(s+t,r)\equiv\omega(t,r)+\omega(s,t+r)\pmod{2\pi}.
$$
重选提升 $\hat U'=e^{i\chi}\hat U$ 时，
$$
\omega'=\omega+\chi(s)+\chi(t)-\chi(s+t)\pmod{2\pi}.
$$
一维参数群 $\mathbb R$ 上，Bargmann 线性化可消去 $\omega$；得到真正的强连续单参数酉群后，由 Stone 定理（[D06](../derivations/D06-momentum-translation-stone.md)）得自伴生成元 $\hat Q$：
$$
\hat U(t)=e^{-it\hat Q}.
$$
生成元在差一个常数倍单位算子下唯一。

### 6.3 多参数：李代数、中心项与中心荷（D13 §3）

**白话**：多参数时，生成元的对易子可以多出一个“中心项”；可被相位重选消去的不是物理中心荷，消不掉的才是；群的拓扑还会独立产生投影表示。

在 $\hat U(\theta)=\exp(-i\sum_a\theta^a\hat Q_a)$ 下，BCH/Hadamard 展开给出
$$
[\hat Q_a,\hat Q_b]=i\sum_c C_{ab}^{\,c}\hat Q_c+i c_{ab}\mathbb{1},
$$
其中 $C_{ab}^{\,c}$ 是结构常数，$c_{ab}$ 是中心项。重选局部相位使
$$
c'_{ab}=c_{ab}+\sum_c C_{ab}^{\,c}\partial_c\chi(0).
$$
能写成 $C_{ab}^{\,c}\alpha_c$ 的部分可消去；消不去的才是中心荷，此时要把 $\mathbb{1}$ 方向并入中心扩张。另一类相位来自群的整体拓扑：例如 $SO(3)$ 的半整数自旋表示需提升到 $SU(2)$，与李代数中心项不是同一件事。

取 $\hat Q_1=-\hat p$、$\hat Q_2=-\hat q$ 时，$c_{12}=-1$，群形式就是 [D08](../derivations/D08-weyl-stone-von-neumann.md) 的 Weyl 关系；代数形式是 [D00](../derivations/D00-commutator-axiom.md) 的 $[\hat q,\hat p]=i\mathbb{1}$。

### 6.4 二次卡西米尔（D13 §4）

**白话**：由生成元的二次组合构造、并与所有生成元对易的算子，是二次卡西米尔算子；中心项会阻碍纯二次构造。

取实对称 $k^{ab}$，令
$$
\hat C=\sum_{a,b}k^{ab}\hat Q_a\hat Q_b.
$$
要求自伴并与所有生成元对易，等价于
$$
\sum_d\bigl(k^{db}C_{cd}^{\,a}+k^{ad}C_{cd}^{\,b}\bigr)=0,
\qquad
\sum_a k^{ab}c_{ca}=0.
$$
第一行是 $k^{ab}$ 的李代数伴随不变性，第二行是中心项条件。若 $k^{ab}$ 是非退化不变双线性型的逆，第二行迫使 $c_{ab}=0$；此时 $\hat C$ 是纯二次卡西米尔算子。对不可约表示，Schur 引理使 $\hat C$ 为常数；三维转动的 $SO(3)$ 例子给出轨道角动量平方。

### 6.5 量子诺特定理（D13 §5）

**白话**：连续酉对称、生成元与哈密顿量对易、生成元守恒，这三件事等价；而且守恒的不只是期望值，整个测量分布都不变。

在 $\hat H,\hat Q$ 不显含时间、$\hat Q$ 自伴时，$\hat U(\theta)=e^{-i\theta\hat Q}$ 是 $\hat H$ 的连续酉对称等价于 $[\hat Q,\hat H]=0$。由 [D10](../derivations/D10-hamiltonian.md) 的期望值方程得到 $d\langle\hat Q\rangle/dt=0$；再由 [D01](../derivations/D01-spectral-theorem.md) §0 的谱投影与对易自伴算子的联合谱定理，$\hat Q$ 的谱投影与时间演化对易，整个 $p_t(B)$ 也不随时间变化。时间平移是 $\hat Q=\hat H$ 的特例，已在 [D10](../derivations/D10-hamiltonian.md) 处理。

### 6.6 生成元如何改变算符（D13 §6）

**白话**：荷通过算符对易子的一阶变分“生成”对称变换；空间平移的 $\delta\hat q=a\mathbb{1}$ 就是一阶校验。

由共轭展开
$$
\hat U(\theta)^{-1}\hat A\hat U(\theta)
=\hat A+i\theta[\hat Q,\hat A]+\mathcal O(\theta^2),
$$
得一阶变分 $\delta\hat A=i\theta[\hat Q,\hat A]$。取 $\hat Q=\hat p$、$\hat A=\hat q$，利用 $[\hat p,\hat q]=-i\mathbb{1}$ 得 $\delta\hat q=a\mathbb{1}$；高阶对易子为零，故空间平移精确截断。自由粒子满足 $[\hat p,\hat H]=0$，于是 $\hat p$ 是守恒荷，平移是连续酉对称。

**D13 的地位与边界。** 它不引入新的物理公理，依靠外部 Wigner 定理、Bargmann 线性化、联合谱定理、Schur 引理与标准李代数事实；§3 还假定对称变换构成 $n$ 维连通李群并具有局部酉提升。它不重推 [D10](../derivations/D10-hamiltonian.md) 的时间平移与 Ehrenfest、[D07](../derivations/D07-exponential-map-and-bch.md) 的 BCH；它新增的是“对称—生成元—中心荷—卡西米尔—守恒量”的统一接口。它不展开具体群的不可约表示，也不处理无穷维场论对称代数。

## 7. 十二条最容易错的地方

| # | 错法 | 正确 |
|---|---|---|
| 1 | 把 $[\hat q,\hat p]=i$ 当成能推出 Weyl 关系 | 反过来才行；反向要补三条 |
| 2 | 以为 Born 规则能由谱定理推出 | 它是**公理**，不能推 |
| 3 | 连续谱时找"平方可积的本征矢" | 不存在；$\lvert q\rangle$ 在 $\Phi^{\times}$ 里 |
| 4 | 把 $\langle q\lvert q'\rangle=\delta$ 整体当约定 | 形式被迫、系数自选 |
| 5 | 两套归一化混用 | 差 $\sqrt{2\pi}$，量纲上看不出 |
| 6 | 记错 $[\hat q,g(\hat p)]$ 的符号 | 与 $[\hat p,f(\hat q)]$ 相反 |
| 7 | 以为 $e^{A}e^{B}=e^{c}e^{B}e^{A}$ 能给出 $c/2$ 的分配 | 它只给比值；$c/2$ 要靠对 $t$ 求导（[D07](../derivations/D07-exponential-map-and-bch.md) §4.2 → §5.2） |
| 8 | 说"不确定关系是测量扰动" | 推导里没有测量；是同一波函数上的弥散 |
| 9 | 把 $\hat p=-i\partial_q$ 当定义 | 它是**表示**，定义是对易子 |
| 10 | 路径积分里漏掉测度归一化 | 每片带 $(m/2\pi\varepsilon)^{1/2}$ |
| 11 | 把不可消去的中心项和群拓扑投影表示混为一谈 | 中心项是李代数对易子中的常数；$SO(3)$ 半整数自旋即使中心项为零，也需提升到 $SU(2)$ |
| 12 | 把量子诺特定理理解成只保证期望值守恒 | 对称 $\Leftrightarrow[\hat Q,\hat H]=0$，且整个谱投影与测量分布守恒；期望值只是一阶矩 |

---

## 8. 我一开始错在哪

1. **以为 Hadamard 引理是近似公式。** 总想给它找"一阶、二阶修正"。实际上它是**恒等式**，级数停不停取决于 $\mathrm{ad}_A$ 是否幂零。

2. **试图用有限维矩阵数值检验 $[A,B]=cI$。** 怎么都不对，以为是代码错。实际是**原理性不可能**：$\mathrm{tr}[A,B]=0$ 而 $\mathrm{tr}(cI)=cn$。

3. **把 Weyl 相位写成 $e^{-iab}$。** 记的是"$q$ 在前的版本"，套在"$p$ 在前"的写法上。现在知道：不要背符号，现算 $[ia\hat p,ib\hat q]=iab$。

4. **以为本征方程能一步"证明"**。$\hat q\lvert q\rangle=q\lvert q\rangle$ 看着像定义，其实是 Gelfand–Maurin 取 $\hat A=\hat q$ 的一行特化——**存在性**才是那条定理给的。

5. **以为"函数演算"只是一个定义。** 定义之后还要交代"这个对象必须满足什么"：谱映射是**定理**，范数形式来自谱定理本身（[D01](../derivations/D01-spectral-theorem.md) §1），不是定义的复述。

---

## 9. 自检

- [ ] 不看笔记，说出一条公理、一条接口、一条测量规则各是什么，为什么它们不能互相推出
- [ ] 一句话说清谱定理与 Gelfand–Maurin 的分工
- [ ] 说明 $\langle q\lvert q'\rangle=\delta$ 里哪一半是被迫的、哪一半是选的
- [ ] 说出 S–vN 的三个前提，以及它在什么情形失效
- [ ] 默写函数演算的三种定义，并说明哪一种才是真正的定义
- [ ] 写出迹的定义，并说明它为什么与基无关
- [ ] 说出"只定比值"与"定出 $c/2$"各靠什么（穿透+截断 vs 连续参数求导）
- [ ] 解释平移的两个方向为什么不矛盾
- [ ] 说清 $\langle q\lvert p\rangle$ 的 $1/\sqrt{2\pi}$ 从哪来
- [ ] 从 $\hat H$ 出发，一步步走到 $Z=\sum_n e^{-\beta E_n}$，中间经过哪几张卡
- [ ] 说明为什么"温度是一个几何长度"
- [ ] 说出 Wigner 定理的两条实现分支，以及连续对称为何只取酉分支
- [ ] 说明单参数投影相位为何可以线性化，中心项与中心荷的区别是什么
- [ ] 写出二次卡西米尔的条件，并说明非退化不变度规为何迫使 $c=0$
- [ ] 证明量子诺特定理的两个方向，并说明为什么谱投影给出整个测量分布的守恒
- [ ] 指出这张网络在哪里失效（至少两处）
