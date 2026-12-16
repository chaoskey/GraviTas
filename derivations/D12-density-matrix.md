# D12 · 密度矩阵与热力学

> 建档 2026-11-08 · 上游：[D03](D03-born-rule.md)、[D10](D10-hamiltonian.md)、[D11](D11-path-integral.md)
> 下游：[D13](D13-energy-basis.md)
> 本卡只讲 [D11](D11-path-integral.md) 没有讲过的东西：纯态之外的密度算子，以及由配分函数 $Z$ 导出的热力学量。$Z=\mathrm{Tr}\,e^{-\beta\hat H}$ 与闭合路径写法见 [D11](D11-path-integral.md) §4。

---

## 0. 命题

设 $\beta>0$，$Z$ 为 [D11](D11-path-integral.md) §4 的配分函数。热平衡态由密度算子描述：

$$
\rho=\frac{e^{-\beta\hat H}}{Z},
\qquad
F=-\frac{1}{\beta}\ln Z,
\qquad
E=-\partial_\beta\ln Z,
\qquad
S=\beta(E-F),
$$

且对任意可观测量

$$
\langle\hat A\rangle=\mathrm{Tr}\bigl(\rho\hat A\bigr).
$$

**它在讲什么**：纯态用一个矢 $\lvert\psi\rangle$ 描述；**混合态用一个算子 $\rho$ 描述**。热平衡就是"$\rho$ 正比于 $e^{-\beta\hat H}$"；$Z$ 的路径积分写法在 [D11](D11-path-integral.md)，本卡只做热平衡态与热力学量。

---

## 1. 为什么纯态不够

| 情形 | 为什么矢不够 |
|---|---|
| 热平衡 | 系统与热库纠缠，自身没有确定的波函数 |
| 统计混合 | 制备过程有经典不确定性（不知道是哪个态） |
| 子系统 | 整体是纯态，局部一般不是 |

$\rho$ 是这三件事的共同语言：**"以概率 $p_i$ 处于 $\lvert\psi_i\rangle$"** 写成

$$
\rho=\sum_i p_i\lvert\psi_i\rangle\langle\psi_i\rvert,
\qquad p_i\ge0,\quad\sum_i p_i=1.
$$

**纯态是特例**：$\rho=\lvert\psi\rangle\langle\psi\rvert$。

---

## 2. 四条性质

| 性质 | 内容 |
|---|---|
| 正定 | $\rho\ge0$、$\mathrm{Tr}\rho=1$ |
| 纯态判据 | 纯 $\iff$ $\mathrm{Tr}\rho^{2}=1$；混合则 $<1$ |
| 期望值 | $\langle\hat A\rangle=\mathrm{Tr}(\rho\hat A)$——与 [D03](D03-born-rule.md) §3 的公式在纯态时一致 |
| 演化 | $\rho(t)=\hat U(t)\rho(0)\hat U(t)^{\dagger}$，$\hat U(t)=e^{-i\hat Ht}$（[D10](D10-hamiltonian.md) §1） |

**第三条是关键**：[D03](D03-born-rule.md) §3 的期望值定理取纯态 $\rho=\lvert\psi\rangle\langle\psi\rvert$ 就是 $\mathrm{Tr}(\rho\hat A)$——同一个量换了写法，本卡不再推。

---

## 3. 热力学量

$Z$ 是所有热力学量的母函数（$Z$ 由 [D11](D11-path-integral.md) §4 给出）：

| 量 | 表达式 |
|---|---|
| 自由能 | $F=-\frac{1}{\beta}\ln Z$ |
| 内能 | $E=-\partial_\beta\ln Z=\langle\hat H\rangle$ |
| 熵 | $S=\beta(E-F)=-\mathrm{Tr}(\rho\ln\rho)$ |

**内能公式的证明。** 由 $Z=\mathrm{Tr}\,e^{-\beta\hat H}$ 对 $\beta$ 求导，并在迹内求导（$\hat H$ 与 $e^{-\beta\hat H}$ 对易）：

$$
\partial_\beta Z
=\mathrm{Tr}\bigl(\partial_\beta e^{-\beta\hat H}\bigr)
=-\mathrm{Tr}\bigl(\hat H e^{-\beta\hat H}\bigr),
$$

故

$$
E=-\partial_\beta\ln Z
=-\frac{\partial_\beta Z}{Z}
=\frac{\mathrm{Tr}\bigl(\hat H e^{-\beta\hat H}\bigr)}{\mathrm{Tr}\,e^{-\beta\hat H}}
=\mathrm{Tr}(\rho\hat H)=\langle\hat H\rangle.
$$

**这意味着什么**：只要算出 $Z$，热力学全有了。**所以下一步是把 $Z$ 写成一个几何对象**（已在 [D11](D11-path-integral.md) §4 完成）。

---

## 4. 边界

1. **只对可区分粒子直接成立。** 全同粒子要加对称化，玻色/费米要用巨配分函数（带化学势）。
2. **$\beta\to0$ 时 $Z\to\mathrm{Tr}\,1\!\!1$ 发散**——这是紫外发散的雏形，场论里要重整化（见 [D11](D11-path-integral.md) §9）。
3. **热平衡假设本身是输入的**。$\rho\propto e^{-\beta\hat H}$ 描述平衡态；非平衡要解量子主方程，不在本卡范围。
4. **它不解释"为什么平衡态长这样"**。这属于统计力学基础（各态历经、最大熵原理），不在本网格内。

---

## 5. 自检

- [ ] 写出 $\rho$、$F$、$E$、$S$ 的定义，并说明为什么纯态不够
- [ ] 用 $\mathrm{Tr}\rho^{2}$ 判断纯态/混合态
- [ ] 说明 $\mathrm{Tr}(\rho\hat A)$ 与 Born 规则的关系
- [ ] 由 $Z$ 对 $\beta$ 求导推出 $E=\langle\hat H\rangle$，并指出哪一步用了 $\hat H$ 与 $e^{-\beta\hat H}$ 对易
- [ ] 指出本卡哪些量在 [D11](D11-path-integral.md) 已给出、本卡只补充什么
