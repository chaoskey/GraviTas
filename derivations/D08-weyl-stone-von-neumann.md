# D08 · Weyl 关系与 Stone–von Neumann 定理

> 建档 2026-12-08 · 类型：**定义 + 定理**——Weyl 关系由 [D07](D07-exponential-map-and-bch.md) 的半角闭式直接代入；Stone–von Neumann 是外部数学（von Neumann, 1931），本卡只陈述、不复现证明
> 上游：[D00](D00-commutator-axiom.md)、[D02](D02-gelfand-maurin.md)、[D04](D04-position-eigen-equation.md)、[D05](D05-functional-calculus-and-kernel.md)、[D06](D06-momentum-translation-stone.md)、[D07](D07-exponential-map-and-bch.md)
> 下游：[D09](D09-uncertainty.md)（旁证）、[D10](D10-hamiltonian.md)（旁证）、[D13](D13-symmetry-generators-conservation.md)
> 本卡覆盖文章 D08 的全部内容：Weyl 关系、半角形式、对称 Weyl 算子与乘法律、求导回到公理、Stone–von Neumann 定理及其四条推论。

---

## 0. 命题

取 $\hbar=1$，设 $\hat q,\hat p$ 满足 [D00](D00-commutator-axiom.md) 的公理。由 Stone 定理（[D06](D06-momentum-translation-stone.md) §2），把两个自伴生成元指数化，得两族强连续单参数酉群：

$$
U(a)\equiv e^{ia\hat p},\qquad V(b)\equiv e^{ib\hat q},\qquad a,b\in\mathbb{R}.
$$

**（一）Weyl 关系**：交换次序只差一个相位，

$$
U(a)\,V(b)=e^{iab}\,V(b)\,U(a).\tag{1}
$$

$q$ 在前的版本符号相反：

$$
V(a)\,U(b)=e^{-iab}\,U(b)\,V(a).\tag{2}
$$

**（二）半角形式**：把两个群元并进同一个指数，

$$
U(a)\,V(b)=e^{iab/2}\,e^{i(a\hat p+b\hat q)}.\tag{3}
$$

**（三）对称 Weyl 算子**：记 $W(a,b)\equiv e^{i(a\hat q+b\hat p)}$，则

$$
W(a,b)=e^{-iab/2}\,U(b)\,V(a)=e^{iab/2}\,V(a)\,U(b),\tag{4}
$$

且

$$
W(a,b)\,W(a',b')=e^{-\frac{i}{2}(ab'-ba')}\,W(a+a',b+b').\tag{5}
$$

指数上的 $ab'-ba'$ 是相空间里两个位移张成的**有向面积**（标准辛形式）。它的共轭把相空间平移：

$$
W(a,b)^{\dagger}\,\hat q\,W(a,b)=\hat q-b\mathbb{1},\qquad
W(a,b)^{\dagger}\,\hat p\,W(a,b)=\hat p+a\mathbb{1}.\tag{6}
$$

**（四）群与特例**：由 (5)，$\{W(a,b)\}$ 在**相差相位意义下**构成群：$W(0,0)=\mathbb{1}$、$W(a,b)^{-1}=W(-a,-b)$，乘法封闭；且

$$
W(a,0)=V(a),\qquad W(0,b)=U(b).\tag{7}
$$

**（五）求导回到公理**：把 Weyl 关系对参数求导两次，回到 $[\hat q,\hat p]=i\mathbb{1}$；反过来从群读出生成元：

$$
\hat p\psi=-i\lim_{a\to0}\frac{U(a)\psi-\psi}{a},\qquad
\hat q\psi=-i\lim_{b\to0}\frac{V(b)\psi-\psi}{b}.\tag{8}
$$

**（六）Stone–von Neumann 定理**：有限自由度下，满足 Weyl 关系、强连续、不可约的酉群对，在酉等价意义下**唯一**：存在酉算子 $\mathcal U:\mathcal H\to L^{2}(\mathbb{R})$，使

$$
\bigl(\mathcal U\,U(a)\,\mathcal U^{\dagger}\psi\bigr)(q)=\psi(q+a),\qquad
\bigl(\mathcal U\,V(b)\,\mathcal U^{\dagger}\psi\bigr)(q)=e^{ibq}\psi(q),\tag{9}
$$

其中 $\hat q_{\mathrm{Sch}}$ 是乘 $q$、$\hat p_{\mathrm{Sch}}=-i\partial_q$，作用在 $L^{2}(\mathbb{R})$ 上（薛定谔表示）。等价地，任意 Weyl 系统酉等价于若干份薛定谔表示的直和：

$$
\mathcal H\cong\bigoplus_{\alpha\in\mathcal I}L^{2}(\mathbb{R}),\tag{10}
$$

$\mathcal I$ 是重数，至多可数。可约时结论变成带重数的直和；无穷自由度时 $U,V$ 不再是两族单参数酉群，定理无从陈述。

**适用条件**：$a,b$ 为实数；$U,V$ 强连续；唯一性要求不可约；本卡只处理有限自由度。

---

## 1. Weyl 关系从 BCH 来

由 [D07](D07-exponential-map-and-bch.md) §5 的半角闭式：若 $[\hat A,\hat B]=c$ 是数与单位算子的倍数，则

$$
e^{\hat A}e^{\hat B}=e^{c/2}e^{\hat A+\hat B}.
$$

取 $\hat A=ia\hat p$、$\hat B=ib\hat q$，先算对易子：

$$
[\hat A,\hat B]=(ia)(ib)\,[\hat p,\hat q]=-ab\cdot(-i)=iab.
$$

于是 $c=iab$，半角式给出

$$
e^{ia\hat p}e^{ib\hat q}=e^{iab/2}e^{i(a\hat p+b\hat q)},
$$

即 (3)。再把 (3) 与 $V(b)U(a)=e^{-iab/2}e^{i(a\hat p+b\hat q)}$ 相除，得 (1)。

**符号链上有两处负号**：$(ia)(ib)=-ab$ 一处，$[\hat p,\hat q]=-i$ 一处，相乘得 $+iab$。写错任一处，结论都差一个复共轭。

**反例与边界**：$a,b$ 若不实，$U,V$ 失去酉性，(1) 不再是相位关系；无界生成元时 (1) 的求导按强收敛理解（见 §5）。

---

## 2. 相位、对称算子与相空间乘法律

### 2.1 相位为什么是一半

（1）的相位是 $e^{iab}$，（3）里是 $e^{iab/2}$。不是笔误：把半角形式与它的"反序"版本相比，

$$
\frac{U(a)V(b)}{V(b)U(a)}=e^{iab}.
$$

半角形式只是把整相位**平分给两边**——$U$ 与 $V$ 各带一半。所以（1）说"交换一次付整份"，半角形式说"每一侧先付半份"。两者是同一件事的两种记账方式。

**对称算子的乘法律**里出现 $1/2$，也是同一来源：$W$ 是正反两个次序的**对称中点**（[D07](D07-exponential-map-and-bch.md) §5 的第三条闭式），所以相位取半面积 $ab'-ba'$ 的一半。

把 $W(a,b)$ 展开成级数，交叉项里 $\hat q\hat p$ 与 $\hat p\hat q$ 各占一半，而不是只留一种次序——这就是"对称"二字的另一个读法。

### 2.2 共轭：W 把相空间平移

取 $G=a\hat q+b\hat p$，则 $W=e^{iG}$（$G$ 自伴，故 $W$ 是酉算子；相位 $e^{iab}$ 的模为 $1$，不改任何范数，只在干涉项上显形）。用 $[\hat q,\hat p]=i\mathbb{1}$：

$$
[G,\hat q]=b[\hat p,\hat q]=-ib\,\mathbb{1},\qquad
[G,\hat p]=a[\hat q,\hat p]=ia\,\mathbb{1}.
$$

取 $A=-iG$，则 $[A,\hat q]=-i(-ib)\mathbb{1}=-b\mathbb{1}$、$[A,\hat p]=-i(ia)\mathbb{1}=a\mathbb{1}$，都由中心标量给出。由 [D07](D07-exponential-map-and-bch.md) §3.2 的两项截断，

$$
W^{\dagger}\hat q\,W=e^{A}\hat q\,e^{-A}=\hat q-b\mathbb{1},\qquad
W^{\dagger}\hat p\,W=e^{A}\hat p\,e^{-A}=\hat p+a\mathbb{1},
$$

即 (6)。这正是 $W(a,b)$ 作为相空间位移 $(-b,a)$ 的含义。

### 2.3 两个 W 相乘

取 $\hat X=i(a\hat q+b\hat p)$、$\hat Y=i(a'\hat q+b'\hat p)$，先算对易子：

$$
[\hat X,\hat Y]=-i(ab'-ba')\mathbb{1}
$$

（用 $[\hat q,\hat p]=i\mathbb{1}$ 展开；这里再出现两处负号：$i^{2}=-1$ 与 $[\hat q,\hat p]=i\mathbb{1}$）。代入 [D07](D07-exponential-map-and-bch.md) §5 的半角公式 $e^{\hat X}e^{\hat Y}=e^{c/2}e^{\hat X+\hat Y}$，即得 (5)。

**群与特例。** 由 (5)：$W(0,0)=\mathbb{1}$；$W(a,b)W(-a,-b)=\mathbb{1}=W(-a,-b)W(a,b)$，故逆元为 $W(-a,-b)$；乘法封闭。相位 $e^{-\frac{i}{2}(ab'-ba')}$ 消不掉，正是非对易性的全部内容。取特例：

$$
W(a,0)=V(a),\quad W(0,b)=U(b),\qquad
W(a,0)W(0,b)=e^{-iab/2}W(a,b)
\Longleftrightarrow
V(a)U(b)=e^{-iab/2}W(a,b),
$$

与 (4) 的第二个等号一致。

**相位的几何。** $ab'-ba'$ 是 $(a,b)$ 与 $(a',b')$ 张成的平行四边形面积，即辛形式 $\omega(z,z')$（$z=(a,b)$、$z'=(a',b')$）。乘法律是 $e^{-\frac{i}{2}\omega}$，即**半个**面积；而 (1) 的交换相位 $e^{iab}$ 是**整个**面积（取 $z=(0,a)$、$z'=(b,0)$，$\omega=-ab$，$e^{-i\omega}=e^{iab}$）。差别来自比较对象：交换相位比的是两个极端次序，乘法律比的是两个对称乘积（[D07](D07-exponential-map-and-bch.md) §5 的对称中点）。

---

## 3. 求导回到公理

在 (1) 两边右乘 $U(a)^{\dagger}=U(-a)$，得共轭形式：

$$
U(a)\,V(b)\,U(a)^{\dagger}=e^{iab}\,V(b).
$$

两边对 $a$ 求导、取 $a=0$（用 $U(0)=\mathbb{1}$、$\dot U(0)=i\hat p$、$\dot U(0)^{\dagger}=-i\hat p$）：

$$
i\bigl[\hat p,V(b)\bigr]=ib\,V(b)
\quad\Longrightarrow\quad
\bigl[\hat p,V(b)\bigr]=b\,V(b).
$$

再对 $b$ 求导、取 $b=0$（用 $V(0)=\mathbb{1}$、$\dot V(0)=i\hat q$）：

$$
i\bigl[\hat p,\hat q\bigr]=\mathbb{1}
\quad\Longrightarrow\quad
\bigl[\hat q,\hat p\bigr]=i\mathbb{1}.
$$

**结论按强收敛理解**：两次求导只需把测试态取在 $D(\hat p)\cap D(\hat q)$ 上，**不需要公共不变域**；$\hat q,\hat p$ 无界，这不是全空间算子等式。

**生成元从群直接读出。** 由 $U(a)=e^{ia\hat p}$、$V(b)=e^{ib\hat q}$ 在强连续意义下求导：

$$
(U(a)-1\!\!1)/a\to i\hat p,\qquad (V(b)-1\!\!1)/b\to i\hat q\quad(a,b\to0),
$$

乘 $-i$ 即得 (8)。这就是 [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理。

**从对易关系回到 Weyl 要小心。** $[\hat q,\hat p]=i\mathbb{1}$ 本身只是形式写法：两边都是无界算子，乘积 $\hat q\hat p$ 得先交代定义域。要把它指数化成 (1)，至少需要三条：

- **(i) 公共不变稠密域**：稠密子空间 $D\subset\mathcal H$，且 $\hat qD\subseteq D$、$\hat pD\subseteq D$；
- **(ii) 在 $D$ 上本质自伴**：$\hat q,\hat p$ 必须都如此，$e^{ia\hat p}$、$e^{ib\hat q}$ 才有 [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理兜底；
- **(iii) 解析向量上 BCH 级数收敛**：这是把 $e^{ia\hat p}e^{ib\hat q}$ 并成单个指数的那一步（Nelson 解析向量定理，外部定理，本卡只引用）。

**这些条件不能省。** 同一个式子 $-i\partial_q$，定义在 $C_c^{\infty}(\mathbb{R})$ 上只是对称（不闭，闭包自伴），定义在 $H^{1}(\mathbb{R})$ 上才自伴——同一个公式配不同定义域就是两个算子。更糟的是，数学上存在反例：一对自伴算子在某稠密域上逐点满足 $[\hat q,\hat p]=i\mathbb{1}$，它们生成的酉群却不满足 Weyl 关系（Nelson 型构造，属外部文献）。所以

$$
[\hat q,\hat p]=i\mathbb{1}\ \not\Longrightarrow\ \text{Weyl 关系}.
$$

反过来，若把 (i)(ii)(iii) 都补上，指数化成立——那是 [D07](D07-exponential-map-and-bch.md) §5 的证明在更宽条件下的重演。

一句话：**Weyl 关系是有界版本，永远有意义；对易关系是形式版本，配了定义域也未必够。** 这就是为什么下一节的定理以 Weyl 关系为输入。

---

## 4. Stone–von Neumann 定理

**前提三条，缺一不可**：

1. **Weyl 关系**——不是裸对易子。指数化后两边都是**有界酉算子**，处处有定义；反过来，只给稠密域上的 $[\hat q,\hat p]=i\mathbb{1}$ 并不保证能指数化成 Weyl 关系（反例见 §3），还要公共不变稠密域、在 $D$ 上本质自伴、解析向量上 BCH 级数收敛三条。
2. **强连续性**——生成元存在（[D06](D06-momentum-translation-stone.md) §2 的 Stone 定理），才能从 $U,V$ 拿回 $\hat q,\hat p$。
3. **不可约**——空间不能拆成两块各自封闭的子空间；可约时是若干份拷贝的直和。

三条不是同一类条件：第一条是代数关系，第二条是拓扑（连续性），第三条是表示论（不可约性）。

**定理陈述**：满足这三条的 Weyl 系统，必存在酉算子 $\mathcal U:\mathcal H\to L^{2}(\mathbb{R})$，使 (9) 成立，即

$$
\hat q_{\mathrm{Sch}}=M_q\ \text{（乘 $q$）},\qquad
\hat p_{\mathrm{Sch}}=-i\partial_q,
$$

且 $U(a)$ 变成平移 $\psi(q)\mapsto\psi(q+a)$、$V(b)$ 变成乘相位 $\psi(q)\mapsto e^{ibq}\psi(q)$。

**三种等价说法**：

1. **唯一性**：任意两个不可约 Weyl 系统酉等价；
2. **直和分解**：任意 Weyl 系统都酉等价于若干份薛定谔表示的直和，即 (10)，重数 $\mathcal I$ 至多可数；
3. **代数不可约表示唯一**：由 $U,V$ 生成的算子代数，其强连续不可约表示在同构意义下只有一个。

"酉等价"有具体含义：存在酉算子把每个算子搬到对应算子，于是所有矩阵元逐字相等。两个实现只差"用哪组基写"，不是两个世界。

**薛定谔表示确实是一个 Weyl 系统。** 在 $L^{2}(\mathbb{R})$ 上取位置表象（[D04](D04-position-eigen-equation.md) §5 与 [D06](D06-momentum-translation-stone.md) §1）：$\hat q$ 是乘 $q$、$\hat p=-i\partial_q$。由 [D06](D06-momentum-translation-stone.md) §3.1 的平移公式与 [D05](D05-functional-calculus-and-kernel.md) §4 的对角核：

$$
\begin{align}
U(a)V(b)\psi(q)
&=U(a)\bigl(e^{ibq}\psi(q)\bigr)
=U(a)\phi(q)\quad(\phi(q)\equiv e^{ibq}\psi(q))\\
&=\phi(q+a)
=e^{ib(q+a)}\psi(q+a)
=e^{iab}e^{ibq}\psi(q+a),
\end{align}
$$

而 $V(b)U(a)\psi(q)=e^{ibq}\psi(q+a)$。两式相差恰好 $e^{iab}$，(1) 成立。**这一步只用到平移与乘相位，没有任何关于谱的假设**；顺带说明它酉表示：平移保范数，乘一个模 $1$ 的函数也保范数。

**由此得到四件事。**

1. **位置表象是必然的。** [D04](D04-position-eigen-equation.md) 里"取"了 $L^{2}(\mathbb{R})$、$\sigma(\hat q)=\mathbb{R}$ 与谱无简并，那都是模型输入。有了 (9)，这些不再是输入：任何不可约实现都酉等价于它，**在 $L^{2}$ 里算出的数就是物理**。
2. **矩阵力学与波动力学是同一个表示。** 海森堡的矩阵力学、薛定谔的波动力学、动量表象，都只是同一个不可约表示在不同正交基下的写法——不是"恰好算出来一样"，而是表示论意义上的同一个对象。
3. **$\hat q$ 的谱成了定理。** 不可约性加上 Weyl 关系，迫使 $\sigma(\hat q)=\mathbb{R}$ 且谱简单：不可约性排除了"谱有洞"的情形，Weyl 关系又保证平移把谱整体搬动，两者合起来只剩整条实轴。后面反复用到的位置基完备性、$\delta$ 归一、傅里叶变换，全都建立在这条之上。
4. **不可约对应"单个自由度、且无内部自由度"。** 若可约，取直和 $\mathcal H=\mathcal H_1\oplus\mathcal H_2$、$U=U_1\oplus U_2$、$V=V_1\oplus V_2$，它仍满足 (1)，却不酉等价于单个薛定谔表示。物理上，可约意味着**多份拷贝**：内部自由度（自旋）给重数 $2s+1$——例如带自旋的粒子 $\mathcal H=L^{2}(\mathbb{R})\otimes\mathbb{C}^{2}$ 重数为 $2$，它不是两个粒子，而是一个粒子的两个内部状态；而"多自由度"是另一回事——那是 $L^2(\mathbb{R}^n)$ 上的 $n$ 维 Weyl 关系（张量积）：$U(\mathbf a)=e^{i\mathbf a\cdot\hat{\mathbf p}}$、$V(\mathbf b)=e^{i\mathbf b\cdot\hat{\mathbf q}}$，对易子按分量算，$[\hat q_i,\hat p_j]=i\delta_{ij}$。**多一个自由度是空间变大，多一份重数是空间变厚**，两者不要混。

**"够了"指的是态空间。** 在不可约前提下，Stone–von Neumann 把 $\mathcal H$ 钉在 $L^{2}(\mathbb{R})$ 的酉等价类里；[D02](D02-gelfand-maurin.md) 的装备空间 $\Phi\subset\mathcal H\subset\Phi^\times$ 只是夹着同一个 $\mathcal H$ 的内外两层（$\Phi$ 装测试函数，$\Phi^\times$ 装 $\lvert q\rangle$ 这类泛函，不是另一个态空间），随 $\mathcal U$ 一起搬运。它钉住的是 $\mathcal H$ 与 $\hat q,\hat p$，不是 $\Phi$。

**失效处**：无穷自由度时定理无从陈述，不等价的不可约表示有无穷多个（von Neumann 1938；场论版本见 Haag 1955 的 Haag 定理——相互作用场的真空不在自由 Fock 空间），这是量子场论与量子力学最实质的分界。弯曲时空里的 Unruh 与 Hawking 效应正是这一失效的物理入口（属下游）。

**本卡不证明什么**：定理本身是外部数学，不属于本网格；本卡只把它**陈述清楚**，并保证它的前提（Weyl 关系）是物理输入的、可追溯的。

---

## 5. 检验与边界

| 检验 | 结果 |
|---|---|
| $a=0$ 或 $b=0$ | 相位为 $1$，两边相等 ✅ |
| 与 [D07](D07-exponential-map-and-bch.md) 一致 | $c=iab$ 直接代回 ✅ |
| 两式相除 | $e^{iab}/e^{-iab}=e^{2iab}$，与"$q$ 在前"版本相差 $e^{2iab}$ ✅ |
| 与 [D06](D06-momentum-translation-stone.md) 的平移方向一致 | $U(a)=e^{ia\hat p}$ 把 $\psi(q)$ 变成 $\psi(q+a)$，$T(a)=e^{-ia\hat p}$ 才是 $\psi(q-a)$；符号由这一条锁定 ✅ |
| 模长 | $\lvert e^{iab}\rvert=1$（$a,b$ 实），两边都是酉算子 ✅ |
| 共轭 (6) | 与 [D07](D07-exponential-map-and-bch.md) 的两项截断一致：$W^{\dagger}\hat q W=\hat q-b\mathbb{1}$、$W^{\dagger}\hat p W=\hat p+a\mathbb{1}$ ✅ |
| 特例 (7) | $W(a,0)=V(a)$、$W(0,b)=U(b)$ 代回 (5) 得 $V(a)U(b)=e^{-iab/2}W(a,b)$，与 (4) 一致 ✅ |
| 薛定谔表示 | $U(a)V(b)\psi(q)=e^{iab}e^{ibq}\psi(q+a)$ 与 $V(b)U(a)\psi(q)=e^{ibq}\psi(q+a)$ 相差 $e^{iab}$ ✅ |

**边界五条**：

1. **$a,b$ 必须实**：有虚部时 $U,V$ 失去酉性，$e^{iab}$ 不再是相位。
2. **两式不能混用**：混用差 $e^{2iab}$，不是"差不多"，而是差一个有限相位。
3. **库中约定**：$[\hat q,\hat p]=i\mathbb{1}$，故 $U(a)=e^{ia\hat p}$ 把 $\psi(q)$ 变成 $\psi(q+a)$，波包向 $-a$ 移；$+a$ 的平移属于 $T(a)=e^{-ia\hat p}$。若某文献取相反约定，所有相位整体复共轭。
4. **Weyl 系统的"群"只在射影意义下**：$W(a,b)W(a',b')$ 多出的相位不能恒等于 $1$；$W$ 本身不是 $a,b$ 的普通表示，而是带中心相位的射影表示。
5. **唯一性只对有限自由度、不可约情形**：可约时要带重数的直和；无穷自由度时定理不成立。

---

## 6. 自检

- [ ] 不看正文，写出 Weyl 关系与半角形式，并说明两者相位差多少
- [ ] 用半角闭式（[D07](D07-exponential-map-and-bch.md)）三行推出 Weyl 关系，并指出两处负号
- [ ] 从 Weyl 关系求导两次回到 $[\hat q,\hat p]=i$，并说明定义域
- [ ] 写出 $W(a,b)$ 的乘法律，说明 $ab'-ba'$ 为什么是面积、为什么带 $1/2$
- [ ] 用两项截断推出 $W^{\dagger}\hat qW=\hat q-b\mathbb{1}$、$W^{\dagger}\hat pW=\hat p+a\mathbb{1}$
- [ ] 说明 $W(a,0)=V(a)$、$W(0,b)=U(b)$，并验证它与乘法律一致
- [ ] 从 $U(a),V(b)$ 的强极限读出 $\hat p,\hat q$
- [ ] 直接验证薛定谔表示满足 Weyl 关系；说明这一步为什么不需要谱假设
- [ ] 说出 Stone–von Neumann 的三条前提各管什么，以及无穷自由度时哪一条先失效
- [ ] 举例说明"多一个自由度"与"多一份重数"的区别
