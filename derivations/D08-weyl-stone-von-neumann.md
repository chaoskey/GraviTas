# D08 · Weyl 关系与 Stone–von Neumann 定理

> 建档 2026-12-08 · 类型：**定义 + 定理**——Weyl 关系由 [D07](D07-exponential-map-and-bch.md) 的半角闭式直接代入；Stone–von Neumann 是外部数学（von Neumann, 1931），本卡只陈述、不复现证明
> 上游：[D00](D00-commutator-axiom.md)、[D06](D06-momentum-translation-stone.md)、[D07](D07-exponential-map-and-bch.md)
> 下游：无卡片依赖

---

## 0. 命题

取 $\hbar=1$，设 $\hat q,\hat p$ 满足 [D00](D00-commutator-axiom.md) 的公理。由 Stone 定理（[D06](D06-momentum-translation-stone.md) §2），把两个自伴生成元指数化，得两族强连续单参数酉群：

$$
U(a)\equiv e^{ia\hat p},\qquad V(b)\equiv e^{ib\hat q},\qquad a,b\in\mathbb{R}
$$

**（一）Weyl 关系**：交换次序只差一个相位，

$$
U(a)\,V(b)=e^{iab}\,V(b)\,U(a)
$$

$q$ 在前的版本符号相反：

$$
V(a)\,U(b)=e^{-iab}\,U(b)\,V(a)
$$

**（二）半角形式**：把两个群元并进同一个指数，

$$
U(a)\,V(b)=e^{iab/2}\,e^{i(a\hat p+b\hat q)}
$$

**（三）对称 Weyl 算子**：记 $W(a,b)\equiv e^{i(a\hat q+b\hat p)}$，则

$$
W(a,b)=e^{-iab/2}\,U(b)\,V(a)=e^{iab/2}\,V(a)\,U(b)
$$

且

$$
W(a,b)\,W(a',b')=e^{-\frac{i}{2}(ab'-ba')}\,W(a+a',b+b')
$$

指数上的 $ab'-ba'$ 是相空间里两个位移张成的**有向面积**。

**（四）求导回到公理**：把 Weyl 关系对参数求导两次，回到 $[\hat q,\hat p]=i$。

**（五）Stone–von Neumann 定理**：有限自由度下，满足 Weyl 关系、强连续、不可约的酉群对，在酉等价意义下**唯一**：存在酉算子 $\Omega$，使

$$
\Omega\,U(a)\,\Omega^{\dagger}=e^{ia\hat p_{\mathrm{Sch}}},\qquad
\Omega\,V(b)\,\Omega^{\dagger}=e^{ib\hat q_{\mathrm{Sch}}},
$$

其中 $\hat q_{\mathrm{Sch}}$ 是乘 $q$、$\hat p_{\mathrm{Sch}}=-i\partial_q$，作用在 $L^{2}(\mathbb{R})$ 上（薛定谔表示）。其中 $\hat q_{\mathrm{Sch}}$ 是乘 $q$、$\hat p_{\mathrm{Sch}}=-i\partial_q$，作用在 $L^{2}(\mathbb{R})$ 上（薛定谔表示）。可约时结论变成直和（带重数）；无穷自由度时 $U,V$ 不再是两族单参数酉群，定理无从陈述。

---

## 1. Weyl 关系从 BCH 来

由 [D07](D07-exponential-map-and-bch.md) §5 的半角闭式：若 $[\hat A,\hat B]=c$ 是数与单位算子的倍数，则

$$
e^{\hat A}e^{\hat B}=e^{c/2}e^{\hat A+\hat B}
$$

取 $\hat A=ia\hat p$、$\hat B=ib\hat q$，先算对易子：

$$
[\hat A,\hat B]=(ia)(ib)\,[\hat p,\hat q]=-ab\cdot(-i)=iab
$$

于是 $c=iab$，半角式给出

$$
e^{ia\hat p}e^{ib\hat q}=e^{iab/2}e^{i(a\hat p+b\hat q)}
$$

即（二）。再把（二）与 $V(b)U(a)=e^{-iab/2}e^{i(a\hat p+b\hat q)}$ 相除，得（一）。

**符号链上有两处负号**：$(ia)(ib)=-ab$ 一处，$[\hat p,\hat q]=-i$ 一处，相乘得 $+iab$。写错任一处，结论都差一个复共轭。

---

## 2. 相位为什么是一半

（一）的相位是 $e^{iab}$，（二）里是 $e^{iab/2}$。不是笔误：把半角形式与它的"反序"版本相比，

$$
\frac{U(a)V(b)}{V(b)U(a)}=e^{iab}
$$

半角形式只是把整相位**平分给两边**——$U$ 与 $V$ 各带一半。所以（一）说"交换一次付整份"，半角形式说"每一侧先付半份"。两者是同一件事的两种记账方式。

**对称算子的乘法律**里出现 $1/2$，也是同一来源：$W$ 是正反两个次序的**对称中点**（[D07](D07-exponential-map-and-bch.md) §5 的第三条闭式），所以相位取半面积 $ab'-ba'$ 的一半。

---

## 3. 求导回到公理

在（一）两边右乘 $U(a)^{\dagger}=U(-a)$，得共轭形式：

$$
U(a)\,V(b)\,U(a)^{\dagger}=e^{iab}\,V(b)
$$

两边对 $a$ 求导、取 $a=0$（用 $U(0)=\mathbb{1}$、$\dot U(0)=i\hat p$、$\dot U(0)^{\dagger}=-i\hat p$）：

$$
i\bigl[\hat p,V(b)\bigr]=ib\,V(b)
\quad\Longrightarrow\quad
\bigl[\hat p,V(b)\bigr]=b\,V(b)
$$

再对 $b$ 求导、取 $b=0$（用 $V(0)=\mathbb{1}$、$\dot V(0)=i\hat q$）：

$$
i\bigl[\hat p,\hat q\bigr]=\mathbb{1}
\quad\Longrightarrow\quad
\bigl[\hat q,\hat p\bigr]=i
$$

**结论按强收敛理解**：两次求导只需把测试态取在 $D(\hat p)\cap D(\hat q)$ 上，**不需要公共不变域**；$\hat q,\hat p$ 无界，这不是全空间算子等式。

---

## 4. Stone–von Neumann

**前提三条，缺一不可**：

1. **Weyl 关系**——不是裸对易子。指数化后两边都是**有界酉算子**，处处有定义；反过来，只给稠密域上的 $[\hat q,\hat p]=i\mathbb{1}$ 并不保证能指数化成 Weyl 关系（反例见文章 D08 §3），还要公共不变稠密域、在 $D$ 上本质自伴、解析向量上 BCH 级数收敛三条。
2. **强连续性**——生成元存在（[D06](D06-momentum-translation-stone.md) §2 的 Stone 定理），才能从 $U,V$ 拿回 $\hat q,\hat p$。
3. **不可约**——空间不能拆成两块各自封闭的子空间；可约时是若干份拷贝的直和。

**结论三种读法**：

| 说法 | 版本 |
|---|---|
| 所有不可约表示都酉等价 | 数学版 |
| 有限自由度只有一种量子力学 | 物理版 |
| 换基不改变物理 | 操作版 |

**可约情形**：不要求不可约时，任何表示都是若干份标准表示的直和，每份带一个重数。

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

**边界三条**：

1. **$a,b$ 必须实**：有虚部时 $U,V$ 失去酉性，$e^{iab}$ 不再是相位。
2. **两式不能混用**：混用差 $e^{2iab}$，不是"差不多"，而是差一个有限相位。
3. **库中约定**：$[\hat q,\hat p]=i\mathbb{1}$，故 $U(a)=e^{ia\hat p}$ 把 $\psi(q)$ 变成 $\psi(q+a)$，波包向 $-a$ 移；$+a$ 的平移属于 $T(a)=e^{-ia\hat p}$。若某文献取相反约定，所有相位整体复共轭。

---

## 6. 自检

- [ ] 不看正文，写出 Weyl 关系与半角形式，并说明两者相位差多少
- [ ] 用半角闭式（[D07](D07-exponential-map-and-bch.md)）三行推出 Weyl 关系，并指出两处负号
- [ ] 从 Weyl 关系求导两次回到 $[\hat q,\hat p]=i$，并说明定义域
- [ ] 写出 $W(a,b)$ 的乘法律，说明 $ab'-ba'$ 为什么是面积、为什么带 $1/2$
- [ ] 说出 Stone–von Neumann 的三条前提各管什么，以及无穷自由度时哪一条先失效
