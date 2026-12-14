# D17 · 海森堡方程：$i\frac{d}{dt}\hat A_H=[\hat A_H,\hat H]$

> 建档 2026-12-14 · 上游：[D10](D10-hamiltonian.md)、[D05](D05-functional-calculus-and-kernel.md)（默认）
> 下游：[D18](D18-ehrenfest.md)、[D19](D19-interaction-picture.md)
> 本卡补的是"算子也会随时间变"：[D10](D10-hamiltonian.md) 只写了态在动，这里把时间依赖搬到算子上。

---

## 0. 命题

设 $\hat A$ 不显含时间，$\hat U(t)=e^{-i\hat Ht}$，定义海森堡算子

$$
\hat A_H(t)\equiv\hat U(t)^{\dagger}\hat A\,\hat U(t)
$$

则

$$
i\frac{d}{dt}\hat A_H(t)=\bigl[\hat A_H(t),\hat H\bigr]\tag{1}
$$

取期望值，得

$$
\frac{d}{dt}\bigl\langle\hat A\bigr\rangle=i\bigl\langle[\hat H,\hat A]\bigr\rangle\tag{2}
$$

**它在讲什么**：(1) 是算子版本，(2) 是期望值版本；两者只差"两边夹 $\langle\psi_0\rvert$ 与 $\lvert\psi_0\rangle$"。

---

## 1. 证明

**第一步：求导。** 用 [D10](D10-hamiltonian.md) 的 $\frac{d}{dt}\hat U=-i\hat H\hat U$ 及其共轭 $\frac{d}{dt}\hat U^{\dagger}=i\hat U^{\dagger}\hat H$：

$$
\begin{align}
i\frac{d}{dt}\hat A_H
&=i\Bigl(\frac{d}{dt}\hat U^{\dagger}\Bigr)\hat A\hat U+i\hat U^{\dagger}\hat A\Bigl(\frac{d}{dt}\hat U\Bigr)
\qquad\text{乘积法则}\\
&=i\bigl(i\hat U^{\dagger}\hat H\bigr)\hat A\hat U+i\hat U^{\dagger}\hat A\bigl(-i\hat H\hat U\bigr)\\
&=\hat U^{\dagger}\hat A\hat H\hat U-\hat U^{\dagger}\hat H\hat A\hat U\\
&=\hat U^{\dagger}\bigl[\hat A,\hat H\bigr]\hat U
\qquad\text{提出 }\hat U^{\dagger},\hat U
\end{align}
$$

**第二步：把共轭搬进对易子。** 用共轭保乘法

$$
\hat U^{\dagger}\hat X\hat Y\hat U=(\hat U^{\dagger}\hat X\hat U)(\hat U^{\dagger}\hat Y\hat U)
$$

（在 $\hat X$ 与 $\hat Y$ 中间插 $1\!\!1=\hat U\hat U^{\dagger}$），并注意 $\hat U^{\dagger}\hat H\hat U=\hat H$（$\hat H$ 与 $\hat U$ 对易）。于是

$$
\hat U^{\dagger}\bigl[\hat A,\hat H\bigr]\hat U=\bigl[\hat A_H,\hat H\bigr]
$$

**第三步：取期望值。** 两边夹 $\langle\psi_0\rvert\cdot\lvert\psi_0\rangle$，并用

$$
\langle\psi_0\rvert\hat A_H(t)\lvert\psi_0\rangle
=\langle\psi_0\rvert\hat U^{\dagger}\hat A\hat U\lvert\psi_0\rangle
=\langle\psi(t)\lvert\hat A\lvert\psi(t)\rangle
=\bigl\langle\hat A\bigr\rangle
$$

即得 (2)。

【**证毕**】

---

## 2. 一致性检验

| 检验 | 结果 |
|---|---|
| 守恒量 | $[\hat A,\hat H]=0\Rightarrow\hat A_H(t)=\hat A$，$\frac{d}{dt}\langle\hat A\rangle=0$ ✅ |
| 与薛定谔绘景相容 | 期望值在两种绘景下相同（同一个内积的重排）✅ |
| 经典对应 | 把 $\frac{1}{i}[\hat H,\cdot]$ 换成泊松括号，就是经典方程 $\dot F=\{F,H\}$ ✅ |

---

## 3. 备注与边界

1. **$\hat A$ 显含时间时多一项。** 此时
   $$
   i\frac{d}{dt}\hat A_H=\bigl[\hat A_H,\hat H\bigr]+i\bigl(\partial_t\hat A\bigr)_H .
   $$
   本卡默认不显含时间。
2. **定义域。** $\hat A_H(t)$ 的定义域随 $\hat U$ 搬运；写对易子时要求 $\psi$ 落在公共定义域内（[D00](D00-commutator-axiom.md) §0）。
3. **它不是另一个理论。** $\hat A_H$ 与 $\hat A$ 是同一个算子的两种写法，所有概率与期望值完全相同。
4. **相互作用绘景是它的变体**：把 $\hat U$ 换成 $e^{i\hat H_0t}$，就得到第三种绘景（属下游）。

---

## 4. 自检

- [ ] 写出海森堡算子的定义，并说明它与薛定谔算子的关系
- [ ] 用 $\frac{d}{dt}\hat U=-i\hat H\hat U$ 与乘积法则推出 (1)
- [ ] 说明"取期望值"这一步用了什么
- [ ] 写出 $\hat A$ 显含时间时多出的那一项
