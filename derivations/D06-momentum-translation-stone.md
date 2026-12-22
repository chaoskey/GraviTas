# D06 · 动量算子、平移算子与 Stone 定理

> 建档 2026-12-03 · 类型：推导卡 + 引用卡（Stone 定理是外部数学，本卡只引用、不证明）
> 上游：[D00](D00-commutator-axiom.md)、[D01](D01-spectral-theorem.md)、[D02](D02-gelfand-maurin.md)、[D04](D04-position-eigen-equation.md)、[D05](D05-functional-calculus-and-kernel.md)
> 下游：[D07](D07-exponential-map-and-bch.md)、[D08](D08-weyl-stone-von-neumann.md)、[D09](D09-uncertainty.md)、[D10](D10-hamiltonian.md)、[D11](D11-path-integral.md)、[D13](D13-symmetry-generators-conservation.md)
> 本卡把"动量算子"从一个记号变成一个完整对象：有核、有微分形式、有本征基、有共轭作用。准则只有一条——**能用上游算出来的就推，推不出来的才引用**。

---

## 0. 命题

四组结论。

**(a) 动量核与微分形式。** 在位置表象下

$$
K_p(q',q'')=-i\delta'(q'-q''),\qquad (\hat p\psi)(q)=-i\frac{d}{dq}\psi(q)
$$

**(b) Stone 定理（外部）。** 强连续单参数酉群 $\{U(a)\}_{a\in\mathbb{R}}$ 与稠密定义的自伴算子 $\hat A$ 一一对应：$U(a)=e^{-ia\hat A}$，且 $\hat A$ 由原点导数唯一确定，

$$
\hat A\psi=i\lim_{a\to0}\frac{U(a)\psi-\psi}{a}
$$

**(c) 平移算子** $T(a)\equiv e^{-ia\hat p}$：

$$
(T(a)\psi)(q)=\psi(q-a),\qquad K_{T(a)}(q',q'')=\delta(q'-a-q'')
$$

$$
T(a)^{\dagger}\,\hat q\,T(a)=\hat q+a\mathbb{1}
$$

**(d) 动量基与傅里叶对偶**（本节约定见 §6 第 4 条）：

$$
\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq},\qquad \int_{\mathbb{R}}dp\,\lvert p\rangle\langle p\rvert=\mathbb{1},\qquad
\langle p\lvert p'\rangle=\delta(p-p')
$$

$$
\tilde\psi(p)=\frac{1}{\sqrt{2\pi}}\int e^{-ipq}\psi(q)\,dq,\qquad \psi(q)=\frac{1}{\sqrt{2\pi}}\int dp\,e^{ipq}\,\tilde\psi(p)
$$

**一句话**：$\hat q$ 是"乘 $q$"，$\hat p$ 是"对 $q$ 求导再乘 $-i$"；两个动作互为傅里叶对偶。

---

## 1. 动量核：把对易子解成一个分布方程

### 1.1 夹置位置基

[D00](D00-commutator-axiom.md) §2 的公理 $[\hat q,\hat p]=i\mathbb{1}$ 是算子等式，夹上 [D04](D04-position-eigen-equation.md) 的位置广义左、右本征矢：

$$
\langle q'\lvert\,(\hat q\hat p-\hat p\hat q)\,\rvert q''\rangle=i\langle q'\lvert\mathbb{1}\rvert q''\rangle
$$

用 $\langle q'\lvert\hat q=q'\langle q'\lvert$、$\hat q\lvert q''\rangle=q''\lvert q''\rangle$ 与恒等核 $\langle q'\lvert\mathbb{1}\rvert q''\rangle=\delta(q'-q'')$（[D04](D04-position-eigen-equation.md) §4），左端化为 $(q'-q'')\langle q'\lvert\hat p\rvert q''\rangle$。引入 [D05](D05-functional-calculus-and-kernel.md) §3 的核记号 $K_p(q',q'')\equiv\langle q'\lvert\hat p\rvert q''\rangle$，得

$$
(q'-q'')\,K_p(q',q'')=i\,\delta(q'-q'')
$$

这是 $\mathcal{S}'(\mathbb{R}^{2})$ 上的非齐次分布方程——**未知的不是一个数，是一个分布**。

### 1.2 解分布方程

令 $x=q'-q''$、$T(x)=K_p(x+q'',q'')$，方程变成一维的

$$
x\,T(x)=i\,\delta(x)
$$

对任意测试函数 $f$，

$$
\langle x\delta'(x),f\rangle=\int x\,\delta'(x)f(x)\,dx=-\int\delta(x)\bigl(f(x)+xf'(x)\bigr)dx=-f(0)
$$

即 $x\delta'(x)=-\delta(x)$。于是 $-i\delta'$ 是一个特解：

$$
x\cdot\bigl(-i\delta'(x)\bigr)=i\,\delta(x)
$$

$T$ 的通解是"特解 + 齐次通解"。齐次方程 $x\,G(x)=0$ 在 $\mathcal{S}'$ 中的通解是 $G=c\,\delta$（$c$ 为常数）；回到二元核，系数可以依赖另一个变量 $q''$，所以

$$
K_p(q',q'')=-i\,\delta'(q'-q'')+C(q'')\,\delta(q'-q'')
$$

**$C(q'')$ 由自伴性定。** $\hat p$ 自伴要求核对角共轭对称 $K_p(q',q'')=\overline{K_p(q'',q')}$；$\delta'$ 奇、$\delta$ 偶，这一条只逼出 $C(q'')$ 取**实值**。剩下的实函数自由度有两层含义：**常数部分**是动量零点的平移（$\hat p\to\hat p+c\mathbb{1}$ 不改变 $[\hat q,\hat p]=i$，只让平移算符多一个相位 $e^{-iac}$）；**依赖 $q$ 的部分**等价于一次**局域相位规范变换**——取 $\chi'=-C$，则 $e^{i\chi(\hat q)}\bigl(-i\partial_q\bigr)e^{-i\chi(\hat q)}=-i\partial_q+C$，等价地 $e^{-i\chi(\hat q)}\bigl(-i\partial_q+C\bigr)e^{i\chi(\hat q)}=-i\partial_q$——带 $C$ 的算子与 $-i\partial_q$ 只差一次酉共轭，概率密度与所有测量都不变。规范固定即取 $C\equiv0$（同时约定平移不附赠常数相位）。于是

$$
\boxed{K_p(q',q'')=-i\,\delta'(q'-q'')}
$$

### 1.3 作用到波函数

把核代入 [D05](D05-functional-calculus-and-kernel.md) §3 的积分核定义：

$$
(\hat p\psi)(q)=\int_{\mathbb{R}}K_p(q,q'')\,\psi(q'')\,dq''=-i\int_{\mathbb{R}}\delta'(q-q'')\,\psi(q'')\,dq''
$$

而 $\delta'(q-\cdot)$ 作用在 $\psi$ 上给出 $\psi'(q)$：把 $\int\delta(q-q'')\psi(q'')dq''=\psi(q)$ 两边对 $q$ 求导即得

$$
\int_{\mathbb{R}}\delta'(q-q'')\,\psi(q'')\,dq''=\psi'(q)
$$

所以

$$
\boxed{(\hat p\psi)(q)=-i\,\psi'(q)}
$$

**这一步是本文的枢纽**：动量算子的微分形式不是经验假设，而是公理 $[\hat q,\hat p]=i\mathbb{1}$ 加上位置基的 $\delta$ 归一化，在取定 $C\equiv0$ 的标准规范下把它逼出来。

---

## 2. Stone 定理：一条外部输入

[D01](D01-spectral-theorem.md) §1 给出函数演算的定义，[D05](D05-functional-calculus-and-kernel.md) §2.3 的酉判据给出「自伴 $\Rightarrow$ $e^{ia\hat A}$ 酉」；Stone 定理补的是反方向：**任何**强连续单参数酉群都必能写成这个形式，且生成元唯一。

| 项目 | 内容 |
|---|---|
| 前提 | $\{U(a)\}$ 是 $\mathcal{H}$ 上的单参数酉群，且强连续：$a\to0$ 时 $\lVert(U(a)-\mathbb{1})\psi\rVert\to0$ 对一切 $\psi$ |
| 结论 | 存在唯一的自伴算子 $\hat A$（可能无界），使 $U(a)=e^{-ia\hat A}$ |
| 生成元 | $\hat A\psi=i\lim_{a\to0}\frac{U(a)\psi-\psi}{a}$，定义域为右端极限存在的那些 $\psi$ |
| 地位 | 外部数学，本仓库不证；与 [D01](D01-spectral-theorem.md) 的谱定理、[D02](D02-gelfand-maurin.md) 的 Gelfand–Maurin 同级 |

**表里的"单参数酉群"指三条**：群律 $U(a)U(b)=U(a+b)$ 且 $U(0)=\mathbb{1}$；酉性 $U(a)^{\dagger}=U(-a)$；以及对每个 $\psi$ 的强连续性 $\lVert U(a)\psi-\psi\rVert\to0$（$a\to0$）。**缺了强连续，生成元就不存在**，Stone 定理无从谈起。

**它在做什么**：把"连续对称性"（群）与"可观测量"（自伴算子）焊在一起。以下取生成元为 §1 的 $\hat p$，得到的就是空间平移群。

---

## 3. 平移算子：$T(a)=e^{-ia\hat p}$

### 3.1 作用于位置波函数

先化简指数上的算子（用 §1.3 的 $\hat p=-i\partial_q$）：

$$
-ia\hat p=-ia\Bigl(-i\frac{d}{dq}\Bigr)=-a\frac{d}{dq}
$$

由 [D05](D05-functional-calculus-and-kernel.md) §1.1 的幂级数定义（$\psi$ 须在 $q$ 附近解析、级数收敛；一般 $\psi\in\mathcal{S}(\mathbb{R})$ 时按傅里叶乘子读，结果相同），

$$
(T(a)\psi)(q)=e^{-a\frac{d}{dq}}\psi(q)=\sum_{n=0}^{\infty}\frac{(-a)^{n}}{n!}\,\psi^{(n)}(q)
$$

右端正是 $\psi$ 在点 $q$ 处的泰勒级数，求和回到闭形式：

$$
\boxed{(T(a)\psi)(q)=\psi(q-a)}
$$

即概率波包沿 $q$ 轴无变形地整体右移 $a$——"动量是空间平移的无穷小生成元"这句话的全部数学内容。

### 3.2 非对角积分核

要求 $\int K_{T(a)}(q',q'')\psi(q'')dq''=\psi(q'-a)$。由 $\delta$ 的筛选性质，$\int\delta(q'-a-q'')\psi(q'')dq''=\psi(q'-a)$，与积分核的唯一性对比得

$$
\boxed{K_{T(a)}(q',q'')=\delta(q'-a-q'')}
$$

它的支撑集是**一条平行于对角线、偏移了 $a$ 的直线** $q'-q''=a$；而只含 $\hat q$ 的函数（[D05](D05-functional-calculus-and-kernel.md) §4 的对角判据）其核死死钉在对角线 $q'=q''$ 上。两种核的差别，就是"相位调制"与"空间搬运"的差别。

### 3.3 对位置算子的共轭

对任意测试波函数 $\psi$，逐行代入 §3.1 的结果：

$$
\begin{aligned}
\bigl(T(a)^{\dagger}\hat q\,T(a)\psi\bigr)(q)
&=T(-a)\bigl(\hat q\,(T(a)\psi)\bigr)(q)\\
&=T(-a)\bigl(q\,\psi(q-a)\bigr)\\
&=(q+a)\,\psi\bigl((q-a)+a\bigr)\\
&=(q+a)\,\psi(q)
\end{aligned}
$$

脱去波函数：

$$
\boxed{T(a)^{\dagger}\,\hat q\,T(a)=\hat q+a\mathbb{1}}
$$

**换算子就是平移本征值**：共轭之后，位置算子的整个谱向右挪了 $a$，而谱的形状（实轴）一点没变。这一条是下游一切"用群的共轭改写算子"的模板。

---

## 4. 动量基：平面波与傅里叶对偶

### 4.1 本征方程

$\hat p$ 自伴，谱为实轴（[D00](D00-commutator-axiom.md) §1 的接口约定加 [D04](D04-position-eigen-equation.md) §1 的同款论证）。由 [D02](D02-gelfand-maurin.md) §2，$\Phi^{\times}$ 中存在广义本征矢 $\lvert p\rangle$：

$$
\hat p\lvert p\rangle=p\lvert p\rangle
$$

夹上 $\langle q\rvert$，并用 §1.3 的微分形式：

$$
-i\frac{d}{dq}\langle q\lvert p\rangle=p\,\langle q\lvert p\rangle
$$

一阶常微分方程，解为平面波

$$
\langle q\lvert p\rangle=C\,e^{ipq}
$$

### 4.2 定常数

按 [D04](D04-position-eigen-equation.md) §2 的尺度自由度选定动量谱上的标量谱测度为 $d\mu(p)=dp$（即 $\lvert p\rangle$ 按 $\delta$ 归一），$dE=\lvert p\rangle\langle p\rvert\,d\mu$ 遂给出 $\int dp\,\lvert p\rangle\langle p\rvert=\mathbb{1}$。“动量基正交归一”在此约定下写成

$$
\langle p'\lvert p\rangle=\delta(p'-p)
$$

插入位置基完备性 $\mathbb{1}=\int\lvert q\rangle\langle q\rvert dq$：

$$
\langle p'\lvert p\rangle=\int\overline{C e^{ip'q}}\,C e^{ipq}\,dq=\lvert C\rvert^{2}\int e^{i(p-p')q}\,dq=2\pi\lvert C\rvert^{2}\delta(p-p')
$$

与 $\delta(p-p')$ 对比得 $2\pi\lvert C\rvert^{2}=1$，取实相位 $C=1/\sqrt{2\pi}$：

$$
\boxed{\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq},\qquad \langle p\lvert q\rangle=\frac{1}{\sqrt{2\pi}}e^{-ipq}}
$$

### 4.3 完备性与傅里叶变换

$$
\int dp\,\langle q'\lvert p\rangle\langle p\lvert q''\rangle=\frac{1}{2\pi}\int dp\,e^{ip(q'-q'')}=\delta(q'-q'')=\langle q'\lvert\mathbb{1}\rvert q''\rangle
$$

两边核相等，故

$$
\boxed{\int_{\mathbb{R}}dp\,\lvert p\rangle\langle p\rvert=\mathbb{1}}
$$

于是同一状态矢在两套基下的投影系数互为傅里叶变换对：

$$
\tilde\psi(p)=\langle p\lvert\psi\rangle=\frac{1}{\sqrt{2\pi}}\int e^{-ipq}\psi(q)\,dq,\qquad
\psi(q)=\langle q\lvert\psi\rangle=\frac{1}{\sqrt{2\pi}}\int dp\,e^{ipq}\,\tilde\psi(p)
$$

**这意味着什么**：初等教材里"傅里叶变换与逆变换"这一对公式，在算子地图里只是同一个 $\lvert\psi\rangle$ 在 $\hat q$ 与 $\hat p$ 两套广义正交本征基下的展开系数变换。变换不是技巧，是换基。

---

## 5. 一致性检验

**(a) 恢复 $\hbar$。** 取 $[\hat q,\hat p]=i\hbar\mathbb{1}$，则

$$
(\hat p\psi)(q)=-i\hbar\psi'(q),\qquad T(a)=e^{-ia\hat p/\hbar},\qquad \langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi\hbar}}e^{ipq/\hbar},\qquad \int dp\,\lvert p\rangle\langle p\rvert=\mathbb{1}
$$

指数 $pq/\hbar$ 无量纲 ✓。所有公式在 $\hbar=1$ 下退化为本卡正文 ✓。

**(b) 核的对偶。** 位置核是对角 $\delta$ 型 $q'\delta(q'-q'')$（[D05](D05-functional-calculus-and-kernel.md) §3），动量核是导数 $\delta$ 型 $-i\delta'(q'-q'')$。前者"只看同一点"，后者"看邻点的差别"——这正是"乘"与"求导"的差别。

**(c) 群律与核的卷积。** $T(a)T(b)$ 的核应为 $\int K_{T(a)}(q',q)K_{T(b)}(q,q'')dq$：

$$
\int\delta(q'-a-q)\,\delta(q-b-q'')\,dq=\delta(q'-a-b-q'')
$$

即 $T(a)T(b)=T(a+b)$ ✓，与 [D05](D05-functional-calculus-and-kernel.md) §2.1 的同态律（取 $f(\lambda)=e^{-ia\lambda}$、$g(\lambda)=e^{-ib\lambda}$）一致。

**(d) 极限。** $a\to0$ 时 $T(a)\to\mathbb{1}$、$K_{T(a)}\to\delta(q'-q'')$ ✓；$p\to0$ 时 $\langle q\lvert p\rangle\to1/\sqrt{2\pi}$，平面波退化为常数 ✓。

**(e) 位置侧的对偶：相位调制群。** 与 $T(a)=e^{-ia\hat p}$ 对偶的是 $e^{ik\hat q}$（位置侧的单参数酉群；[D04](D04-position-eigen-equation.md) §3、[D05](D05-functional-calculus-and-kernel.md) §3）：它作用为 $\psi(q)\mapsto e^{ikq}\psi(q)$，积分核为连续版本 $K(q',q'')=e^{ikq'}\delta(q'-q'')$，按本卡的 Stone 约定 $U(\theta)=e^{-i\theta\hat A}$，生成元是 $-\hat q$（参数取 $k$）；正如 $T(a)$ 的非对角核 $\delta(q'-a-q'')$ 对应 $\hat p$ 的平移。

---

## 6. 备注与边界

1. **Stone 是引用，不是证明。** 本卡给出它的陈述与用法，不给证明；与 [D01](D01-spectral-theorem.md)、[D02](D02-gelfand-maurin.md) 一样，属"外部输入"。
2. **$\delta'$ 是分布。** $K_p$ 只能在 $\mathcal{S}'(\mathbb{R}^{2})$ 内理解；把它写成函数、或对 $\psi$ 不加可微要求，这一步就无效。
3. **平移的方向约定。** 取 $T(a)=e^{-ia\hat p}$ 得 $\psi(q-a)$（波包右移）；若改取 $e^{+ia\hat p}$，则左移。“向右”是约定，不是物理。
4. **对称归一化。** 本卡的动量基取文章的对称约定：$\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq}$、$\langle p\lvert p'\rangle=\delta(p-p')$、测度 $dp$。文章 D06 同此。若改用 $\langle p\lvert p'\rangle=2\pi\delta$、测度 $dp/2\pi$ 的写法，每个 $\langle q\lvert p\rangle$ 都要相应乘 $\sqrt{2\pi}$——两套只差 $\sqrt{2\pi}$ 的分配，但**同一张卡里不能混**，否则内积会少一个 $\sqrt{2\pi}$ 而量纲上查不出来。

5. **$C=0$ 是零点约定。** 实**常数** $C$ 等于把动量零点平移 $C$（$\hat p\to\hat p+C\mathbb{1}$），它不改变任何对易关系，只给平移算符添一个常数相位 $e^{-iaC}$。取零等价于要求"平移距离就是 $a$，不附赠相位"。依赖 $q$ 的 $C(q)$ 不是零点平移，而是局域相位规范变换 $e^{i\chi(\hat q)}$（$\chi'=-C$），此时 $[\hat p,C(\hat q)]=-iC'\neq0$，上述图像不适用。

---

## 7. 自检

- [ ] 不查任何公式，从 $[\hat q,\hat p]=i\mathbb{1}$ 夹位置基推出 $(q'-q'')K_p=i\delta$，并说出用了哪两条上游结论
- [ ] 说明 $x\delta'(x)=-\delta(x)$ 是怎么验的，以及为什么通解里会出现 $C\delta$
- [ ] 为什么 $C$ 由自伴性只能定到"实"，去掉它要靠什么
- [ ] 写出 $T(a)$ 的核并指出它的支撑集是哪条直线
- [ ] 用群律检验核的卷积
- [ ] 说明 $\langle q\lvert p\rangle=\frac{1}{\sqrt{2\pi}}e^{ipq}$ 的常数是怎么被「$\langle p\lvert p'\rangle=\delta(p-p')$」定住的
- [ ] 一句话说清"傅里叶变换 = 换基"到底换了什么
