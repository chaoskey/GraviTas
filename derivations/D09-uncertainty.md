# D09 · 不确定关系：Robertson、薛定谔与等号态

> 建档 2026-11-07 · 上游：[D00](D00-commutator-axiom.md)、[D01](D01-spectral-theorem.md)、[D02](D02-gelfand-maurin.md)、[D03](D03-born-rule.md)、[D04](D04-position-eigen-equation.md)、[D06](D06-momentum-translation-stone.md)（旁证）、[D08](D08-weyl-stone-von-neumann.md)（旁证）
> 下游：[D10](D10-hamiltonian.md)
> 原为 [N003 §5.1](../notes/N003-basis-and-operator-relations.md) 的一句话，2026-11-07 补全证明并移入网格。

---

## 0. 命题

设 $\hat A,\hat B$ 自伴，$\psi$ 是归一化态，落在二者的公共定义域内且两个二阶矩有限；取 $\hbar=1$ 推导（位置–动量公式因此写成 $\Delta q\,\Delta p\ge1/2$）；§6 的 Mandelstam–Tamm 一段为与文章对照恢复 $\hbar$，最终为 $\hbar/2$。记

$$
\langle\hat A\rangle=\langle\psi\lvert\hat A\lvert\psi\rangle,
\qquad
(\Delta A)^{2}\equiv\bigl\langle(\hat A-\langle\hat A\rangle)^{2}\bigr\rangle\tag{1}
$$

四条：

$$
\Delta A\,\Delta B\ \ge\ \frac12\bigl\lvert\langle[\hat A,\hat B]\rangle\bigr\rvert\tag{2}
$$

$$
\Delta q\,\Delta p\ \ge\ \frac12\tag{3}
$$

$$
(\Delta A)^{2}(\Delta B)^{2}\ \ge\ \operatorname{Cov}^{2}+\frac14\bigl\lvert\langle[\hat A,\hat B]\rangle\bigr\rvert^{2},
\qquad
\operatorname{Cov}\equiv\frac12\bigl\langle\{\delta\hat A,\delta\hat B\}\bigr\rangle\tag{4}
$$

$$
(\Delta A\,\Delta B)^{2}=\bigl\lvert\langle\delta\hat A\,\delta\hat B\rangle\bigr\rvert^{2}
\iff
\exists\,\mu\in\mathbb{C}:\ \delta\hat B\psi=\mu\,\delta\hat A\psi\tag{5}
$$

（(5) 只在 $\Delta A,\Delta B>0$ 时陈述；退化情形见 §5 末段。）

**它在讲什么**：不是"测量会扰动系统"，而是**同一条波函数上，两个量的弥散不能同时很小**。证明只用对易关系、Cauchy–Schwarz 与自伴性，(2) 的下界只由 $\langle[\hat A,\hat B]\rangle$ 控制。结论不依赖具体表象——换表象只是同一个 Weyl 系统的不同写法（[D08](D08-weyl-stone-von-neumann.md)）。

---

## 1. 宽度就是方差

**为什么用方差**：因为自伴算子允许把平方拆到两边，让方差变成**矢量长度的平方**：

$$
(\Delta A)^{2}
=\bigl\langle(\hat A-\langle\hat A\rangle)^{2}\bigr\rangle
=\bigl\langle(\hat A-\langle\hat A\rangle)\psi,\ (\hat A-\langle\hat A\rangle)\psi\bigr\rangle
=\bigl\lVert\delta\hat A\,\psi\bigr\rVert^{2}\tag{6}
$$

记 $\delta\hat A\equiv\hat A-\langle\hat A\rangle\mathbb{1}$、$\delta\hat B\equiv\hat B-\langle\hat B\rangle\mathbb{1}$。于是"不确定" = "偏移矢量有多长"，下一步的 Cauchy–Schwarz 就有了落脚点。

**宽度可以有很多定义**（半高宽、平均绝对偏差），但只有方差能写成内积的范数，所以只有它能让内积空间的不等式原封不动地搬上来。

**方差为零当且仅当本征态。** 由 (6)，$\Delta A=0\iff\delta\hat A\psi=0\iff\hat A\psi=\langle\hat A\rangle\psi$，即 $\psi$ 是 $\hat A$ 的本征态（[D01](D01-spectral-theorem.md) 谱定理）。所以"$\hat A$ 不确定"的精确意思是：$\psi$ 不是 $\hat A$ 的本征态。

---

## 2. Robertson 不等式

对两个偏移矢量用 Cauchy–Schwarz：

$$
(\Delta A)^{2}(\Delta B)^{2}
=\bigl\lVert\delta\hat A\,\psi\bigr\rVert^{2}\bigl\lVert\delta\hat B\,\psi\bigr\rVert^{2}
\ \ge\ \bigl\lvert\bigl\langle\delta\hat A\,\psi,\ \delta\hat B\,\psi\bigr\rangle\bigr\rvert^{2}
=\bigl\lvert\langle\delta\hat A\,\delta\hat B\rangle\bigr\rvert^{2}\tag{7}
$$

**把期望拆成实部与虚部。** 任何算子都能拆成自伴与反自伴两部分：

$$
\delta\hat A\,\delta\hat B
=\frac12\{\delta\hat A,\delta\hat B\}+\frac12[\delta\hat A,\delta\hat B]
=\frac12\{\delta\hat A,\delta\hat B\}+\frac12[\hat A,\hat B]\tag{8}
$$

第一项自伴，期望是**实数**；第二项反自伴，期望是**纯虚数**（$\langle[\hat A,\hat B]\rangle^{*}=-\langle[\hat A,\hat B]\rangle$）。两者正是 $\langle\delta\hat A\delta\hat B\rangle$ 的实部与虚部，所以

$$
\bigl\lvert\langle\delta\hat A\,\delta\hat B\rangle\bigr\rvert^{2}
=\bigl(\operatorname{Re}\bigr)^{2}+\bigl(\operatorname{Im}\bigr)^{2}
\ \ge\ \bigl(\operatorname{Im}\bigr)^{2}
=\frac14\bigl\lvert\langle[\hat A,\hat B]\rangle\bigr\rvert^{2}\tag{9}
$$

联合 (7) 即得 (2)。**这一步不需要两部分对易**，所以界对任意自伴算子对都成立。

---

## 3. 位置与动量

取 $\hat A=\hat q$、$\hat B=\hat p$，由 [D00](D00-commutator-axiom.md) §2 的公理 $[\hat q,\hat p]=i\mathbb{1}$，有 $\lvert\langle[\hat q,\hat p]\rangle\rvert=1$，代入 (2) 即得 (3)。

**高斯态取等号。** 取位置表象（[D04](D04-position-eigen-equation.md) §5）中的归一化高斯

$$
\psi_\sigma(q)=\frac{1}{(2\pi\sigma^{2})^{1/4}}\exp\Bigl(-\frac{(q-q_0)^{2}}{4\sigma^{2}}\Bigr),
$$

由 $\int e^{-x^{2}/(2\sigma^{2})}dx=\sqrt{2\pi}\,\sigma$ 归一化。由定义 $\Delta q=\sigma$。态实且关于 $q_0$ 对称，故 $\langle\hat p\rangle=0$、$(\Delta p)^{2}=\langle\hat p^{2}\rangle$。用 $\hat p=-i\partial_q$（[D06](D06-momentum-translation-stone.md) §1）与 $\psi_\sigma'=-(q-q_0)\psi_\sigma/(2\sigma^{2})$：

$$
(\Delta p)^{2}
=\int_{\mathbb{R}}\lvert\psi_\sigma'(q)\rvert^{2}\,dq
=\frac{1}{4\sigma^{4}}\int_{\mathbb{R}}(q-q_0)^{2}\lvert\psi_\sigma(q)\rvert^{2}\,dq
=\frac{1}{4\sigma^{2}}
$$

（第一步的 $\langle p^{2}\rangle=\int\lvert\psi'\rvert^{2}$ 由分部积分与边界项消失得到）。故 $\Delta p=1/(2\sigma)$、$\Delta q\,\Delta p=1/2$。乘线性相位 $e^{ip_0q}$ 只把 $\langle\hat p\rangle$ 平移到 $p_0$，不改变 $\Delta p$。等号条件 $\delta\hat p\psi=-i\psi'=\frac{i}{2\sigma^{2}}\delta\hat q\psi$，即 $\mu=i/(2\sigma^{2})$，正是 (5)。

**经典极限。** $\hbar\to0$ 时 (3) 的下界趋零，"同时有确定的位置与动量"才成为好近似；但 $\hbar$ 小不等于态一定经典——只要高斯宽度 $\sigma$ 足够大，乘积仍贴着 $\hbar/2$，只是这个数在宏观尺度下可以忽略。**数量级**：$\Delta q\sim10^{-9}$ m 时 $\Delta p\ge\hbar/(2\Delta q)\approx5\times10^{-26}$ kg·m/s；电子束缚在 $10^{-10}$ m 时 $\Delta p\sim5\times10^{-25}$ kg·m/s、对应速度 $\sim5\times10^{5}$ m/s，与原子特征速度同量级。**这意味着下界不是估计，而是被一类态精确达到。**

**同一件事的傅里叶面孔。** 由 [D06](D06-momentum-translation-stone.md) §4，位置基与动量基由平面波连接，所以"位置宽度"与"动量宽度"就是一对傅里叶变换的带宽；纯分析的带宽定理给的正是同一个下界，(3) 只是它在 $\hbar=1$ 下的数值。

**极端情形。** 把 $\sigma\to0$，高斯趋近 $\delta(q-q_0)$：$\Delta q\to0$、$\Delta p\to\infty$。它不在 $\mathcal{H}$ 里（[D02](D02-gelfand-maurin.md) 的广义本征态），所以"$\Delta q=0$"没有对应的正规态，与 (3) 不矛盾。

---

## 4. 协方差与薛定谔不等式

**§2 丢掉的实部需要一个名字。** 概率论里协方差是"偏离均值后相乘的期望"；量子版本照抄这个结构，但 $\delta\hat A\delta\hat B$ 未必自伴，只有实部才是关联：

$$
\operatorname{Cov}\equiv\frac12\bigl\langle\{\delta\hat A,\delta\hat B\}\bigr\rangle
=\operatorname{Re}\bigl\langle\delta\hat A\,\delta\hat B\bigr\rangle
=\frac12\bigl\langle\hat A\hat B+\hat B\hat A\bigr\rangle-\langle\hat A\rangle\langle\hat B\rangle\tag{10}
$$

（第二条等号是 $\operatorname{Re}z=\frac12(z+\bar z)$，第三条把 $\delta\hat A=\hat A-\langle\hat A\rangle$ 代进去展开。）

**为什么不取虚部**：虚部是 $\frac{1}{2i}\langle[\hat A,\hat B]\rangle$，对 $\hat q,\hat p$ 它恒等于 $\frac12$（与态无关），不含任何态的信息，所以不能叫协方差。

**于是 (9) 可以写精确：**

$$
\bigl\lvert\langle\delta\hat A\,\delta\hat B\rangle\bigr\rvert^{2}
=\operatorname{Cov}^{2}+\frac14\bigl\lvert\langle[\hat A,\hat B]\rangle\bigr\rvert^{2}\tag{11}
$$

与 (7) 联合即得薛定谔不等式 (4)。它比 (2) 紧：右端多了 $\operatorname{Cov}^{2}\ge0$；两算子对易时第二项消失，退回经典的相关性约束 $\lvert\operatorname{Cov}\rvert\le\Delta A\,\Delta B$。

---

## 5. 等号态

**(7) 取等号 $\iff$ 两个偏移矢量共线**（ Cauchy–Schwarz 的等号条件），即 (5)。

**要 (2) 取等号，还要求 $\operatorname{Cov}=0$。** 由 (5)，$\langle\delta\hat A\delta\hat B\rangle=\mu\lVert\delta\hat A\psi\rVert^{2}$，范数平方是实数，故 $\operatorname{Cov}=0\iff\operatorname{Re}\mu=0$，即 $\mu=i\lambda$（$\lambda$ 实）。

**反向也成立。** 若 (5) 成立且 $\mu=i\lambda$（$\lambda$ 实），则 (7) 的 Cauchy–Schwarz 取等号，$\Delta A\,\Delta B=\lvert\mu\rvert(\Delta A)^{2}=\lvert\lambda\rvert(\Delta A)^{2}$；同时 $\langle\delta\hat A\delta\hat B\rangle=i\lambda(\Delta A)^{2}$ 给出 $\frac12\langle[\hat A,\hat B]\rangle=i\lambda(\Delta A)^{2}$，故 $\frac12\lvert\langle[\hat A,\hat B]\rangle\rvert=\lvert\lambda\rvert(\Delta A)^{2}=\Delta A\,\Delta B$，即 (2) 取等号。

**对 $\hat q,\hat p$ 解出来。** 先把 $\mu$ 取纯虚，(5) 在位置表象里是

$$
\bigl(-i\partial_q-p_0\bigr)\psi(q)=i\lambda\,(q-q_0)\,\psi(q)\tag{12}
$$

积分得

$$
\psi(q)=C\exp\Bigl(ip_0q-\frac{\lambda}{2}(q-q_0)^{2}\Bigr)\tag{13}
$$

即高斯包络乘线性相位，取到 $\Delta q\,\Delta p=\frac12$。反过来，任何形如 (13) 的态都满足 (5)，因而取到这条下界。

**保留 $\mu$ 的实部**（只求 (4) 等号）：指数上多出一项纯虚的 $\frac{\rho}{2}(q-q_0)^2$（$\rho=\operatorname{Re}\mu$），得到**旋转压缩高斯**。纯虚项模为 $1$，位置包络与 (13) 相同、$\Delta q$ 不变，但相位给动量分布加了展宽，$\operatorname{Cov}=\rho/(2\lambda)\neq0$，于是

$$
\Delta q\,\Delta p=\sqrt{\operatorname{Cov}^{2}+\frac14}>\frac12\tag{14}
$$

这就是量子光学里的压缩态。

**退化情形要单独排掉。** 若 $\Delta A=0$（或 $\Delta B=0$），偏移矢量有一个是零矢量，Cauchy–Schwarz 对任何另一矢量都取等号——这个等号来自零矢量本身，不是来自共线，(5) 也就不必成立。而且 (2) 此时对任何 $\hat B$ 都饱和：$\Delta A=0$ 说明 $\psi$ 是 $\hat A$ 的本征态，$\langle[\hat A,\hat B]\rangle=(a-a)\langle\hat B\rangle=0$，两端都是 $0$。所以 (5) 的完整写法要带前提 $\Delta A,\Delta B>0$；对 $\hat q,\hat p$ 的正规态这个前提自动满足。

---

## 6. 两类常见误解

**① 把 (2) 读成"测量扰动"。** (2) 的左边是**态**的方差、右边是**态**里对易子的期望，两者都只由 $\psi$ 决定，与是否测量、用什么仪器无关。还要分清"一次测量"与"分布"：单次测量只给一个读数，方差描述的是对同一态重复测量所得读数的宽度。测量误差与扰动是另一条不等式（Ozawa 2003）：

$$
\epsilon(q)\,\eta(p)+\epsilon(q)\,\Delta p+\eta(p)\,\Delta q\ \ge\ \frac12\tag{15}
$$

注意：单看 $\epsilon(q)\eta(p)\ge1/2$ 可以被高精度测量突破；上式中的交叉项不可省（更紧形式见 Branciard 2013）。

**② 把它照搬到能量–时间。** 时间是**参数**，不是自伴算子，写不出 $[\hat t,\hat H]=i\hbar$，(2) 不能照搬。替代品是 Mandelstam–Tamm 不等式（Mandelstam & Tamm 1945）。取 $\hat A$ 不显含时间、$\hat B=\hat H$。由 [D06](D06-momentum-translation-stone.md) §2 的 Stone 定理，$\hat U(t)=e^{-i\hat Ht/\hbar}$（本段恢复 $\hbar$ 与文章对照）是强连续单参数酉群，其 Stone 生成元是 $\hat H/\hbar$（在自然单位 $\hbar=1$ 时即 $\hat H$）；对 $\psi_0\in D(\hat H)$，

$$
\frac{d}{dt}\langle\hat A\rangle
=\frac{d}{dt}\left\langle\psi_0\left\lvert e^{i\hat Ht/\hbar}\hat A e^{-i\hat Ht/\hbar}\right\lvert\psi_0\right\rangle
=\frac{i}{\hbar}\langle[\hat H,\hat A]\rangle
$$
（对 $\hat U(t)$ 的求导按强收敛理解，$\psi_0\in D(\hat H)$）。于是 $\lvert\langle[\hat A,\hat H]\rangle\rvert=\hbar\bigl\lvert\frac{d}{dt}\langle\hat A\rangle\bigr\rvert$，代入 (2) 得

$$
\Delta E\,\Delta t_A\ \ge\ \frac{\hbar}{2},
\qquad
\Delta t_A\equiv\frac{\Delta A}{\bigl\lvert\frac{d}{dt}\langle\hat A\rangle\bigr\rvert}\tag{16}
$$

$\Delta t_A$ 是"$\hat A$ 的期望改变一个标准差所需的时间"，不是某个"时间算子"的方差。**这条不等式在每个时刻对当时态成立**：$\Delta E$ 取当前态的能量方差；若 $\frac{d}{dt}\langle\hat A\rangle=0$，$\Delta t_A$ 无定义、不等式退化；$\Delta t_A$ 还依赖所选的 $\hat A$。

---

## 7. 一致性检验

| 检验 | 结果 |
|---|---|
| 高斯波包 | $\psi\propto e^{-(q-q_0)^2/(4\sigma^2)}e^{ip_0q}$ 使 $\Delta q\,\Delta p=\frac12$，恰好取等 ✅ |
| 恢复 $\hbar$ | $\Delta q\,\Delta p\ge\hbar/2$（$[\hat q,\hat p]=i\hbar\mathbb{1}$）✅ |
| 界与态无关 | $\langle[\hat q,\hat p]\rangle=i$ 是常数，故右边对所有态都是 $1/2$ ✅ |
| 经典极限 | $[\hat A,\hat B]=0$ 时 (2) 的界消失，只剩 (4) 的经典相关性约束 ✅ |
| 方差为零 | $\Delta A=0\iff\psi$ 是 $\hat A$ 的本征态；此时 (2) 对任意 $\hat B$ 饱和 ✅ |
| $\hbar\to0$ | 位置–动量下界 $\hbar/2\to0$；但小 $\hbar$ 不保证态经典（见 §2）✅ |
| 与 [D01](D01-spectral-theorem.md) 的平方 | (6) 的 $\lVert\delta\hat A\psi\rVert^{2}$ 与 $(\Delta A)^2$ 是同一个量，量纲一致 ✅ |
| 压缩态 | $\operatorname{Cov}\neq0$ 时 $\Delta q\,\Delta p=\sqrt{\operatorname{Cov}^2+\frac14}$，取到 (4) 而不是 (2) ✅ |

---

## 8. 边界

1. **它不涉及测量。** "测量扰动"是另一条命题（误差–扰动关系），两者常被混为一谈；本条的推导里没有任何"测量"二字。
2. **要求态归一化且两个量都有有限二阶矩。** $\lvert q\rangle$ 本身不适用（$\Delta p=\infty$）。
3. **要求 $\hat A,\hat B$ 自伴。** 否则 $\Delta A$ 不是实方差，(6) 的拆分也不成立。
4. **能量–时间不在此列**：时间不是自伴算子，不能把 $\hat t$ 当"相应算子"代入，须按 (16) 定义时间宽度。
5. **对非对易但非正则的量**，形式相同，把 $[\hat A,\hat B]$ 换成相应算子即可。
6. **(5) 的写法带前提 $\Delta A,\Delta B>0$**；退化情形见 §5 末段。

---

## 9. 自检

- [ ] 写出 Cauchy–Schwarz 那一步并说明它作用在哪两个向量上
- [ ] 解释为什么只有方差能写成范数平方，而不是别的宽度定义
- [ ] 说明 (8) 的实部/虚部为什么各自是实数与纯虚数
- [ ] 写出协方差的定义并说明它为什么只取实部
- [ ] 说明 (2) 的等号比 (4) 的等号多要求什么
- [ ] 举出取等号的态，并区分 $\mu$ 纯虚与 $\operatorname{Re}\mu\neq0$ 两种情形
- [ ] 说清本条与"测量扰动"、"能量–时间"两条边界的区别
- [ ] 说明方差为零与本征态等价，以及"不确定"的精确含义
- [ ] 把高斯态的两个方差都算出来，并读出 $\mu$
- [ ] 说明 (5) 且 $\mu$ 纯虚时 (2) 取等号（充分性）
- [ ] 用 Stone 定理推出 Mandelstam–Tamm，并说出三个边界情形
