# D19 · 相互作用绘景：$i\partial_t\lvert\psi_I\rangle=\hat V_I\lvert\psi_I\rangle$

> 建档 2026-12-14 · 上游：[D10](D10-hamiltonian.md)、[D05](D05-functional-calculus-and-kernel.md)（默认）、[D17](D17-heisenberg-equation.md)（旁证）
> 下游：无
> 本卡给出第三种绘景：把可解的 $\hat H_0$ 挂到算子上，态只受微扰驱动。

---

## 0. 命题

设 $\hat H=\hat H_0+\hat V$，$\hat H_0$ 可解、$\hat V$ 是微扰。取 $\hat W(t)=e^{i\hat H_0t}$，定义

$$
\lvert\psi_I(t)\rangle\equiv\hat W(t)\lvert\psi(t)\rangle,\qquad
\hat A_I(t)\equiv\hat W(t)\hat A\,\hat W(t)^{\dagger},\qquad
\hat V_I(t)\equiv\hat W(t)\hat V\,\hat W(t)^{\dagger}
$$

则

$$
i\partial_t\lvert\psi_I(t)\rangle=\hat V_I(t)\lvert\psi_I(t)\rangle\tag{1}
$$

且期望值不变：

$$
\langle\psi_I\lvert\hat A_I\lvert\psi_I\rangle=\langle\psi\lvert\hat A\lvert\psi\rangle\tag{2}
$$

**它在讲什么**：态被扣掉了 $\hat H_0$ 的演化，算子被 $\hat H_0$ 推着走，剩下的变化只由 $\hat V$ 驱动。

---

## 1. 证明

**期望值不变。** 直接代入：

$$
\langle\psi_I\lvert\hat A_I\lvert\psi_I\rangle
=\langle\psi\lvert\hat W^{\dagger}\hat W\hat A\hat W^{\dagger}\hat W\lvert\psi\rangle
=\langle\psi\lvert\hat A\lvert\psi\rangle
$$

最后一步用 $\hat W^{\dagger}\hat W=1\!\!1$。

**态方程。** 对 $\lvert\psi_I\rangle$ 求导，用乘积法则与 [D10](D10-hamiltonian.md) 的 $i\partial_t\lvert\psi\rangle=\hat H\lvert\psi\rangle$：

$$
\begin{align}
i\partial_t\lvert\psi_I\rangle
&=i\bigl(\partial_t\hat W\bigr)\lvert\psi\rangle+i\hat W\lvert\dot\psi\rangle
\qquad\text{乘积法则}\\
&=i\bigl(i\hat H_0\hat W\bigr)\lvert\psi\rangle+\hat W\hat H\lvert\psi\rangle\\
&=-\hat H_0\lvert\psi_I\rangle+\hat W(\hat H_0+\hat V)\lvert\psi\rangle\\
&=\hat W\hat V\lvert\psi\rangle
\qquad\text{因 }\hat W\hat H_0=\hat H_0\hat W\\
&=\hat V_I\lvert\psi_I\rangle
\qquad\lvert\psi\rangle=\hat W^{\dagger}\lvert\psi_I\rangle
\end{align}
$$

【**证毕**】

---

## 2. 一致性检验

| 检验 | 结果 |
|---|---|
| $\hat V=0$ | $\lvert\psi_I\rangle=e^{i\hat H_0t}\lvert\psi\rangle$ 冻结（只差相位），方程退化为 $\partial_t\lvert\psi_I\rangle=0$ ✅ |
| $\hat H_0=0$ | $\hat W=1\!\!1$，回到薛定谔绘景 ✅ |
| 期望值 | 三种绘景给同一个 $\langle\hat A\rangle$ ✅ |
| 与 [D17](D17-heisenberg-equation.md) 相容 | 取 $\hat H_0=\hat H$、$\hat V=0$，算子的演化就是海森堡方程 ✅ |

---

## 3. 备注与边界

1. **$\hat H_0$ 必须不显含时间且可解**：否则 $\hat W=e^{i\hat H_0t}$ 不再是单参数群，要引入编时指数。
2. **它是微扰论的入口**：$\hat V$ 小，$\lvert\psi_I\rangle$ 变化慢，可以逐级展开；展开本身属下游。
3. **三种绘景是同一个酉变换的三种选法**：$\hat W=1\!\!1$（薛定谔）、$\hat W=\hat U^{\dagger}$（海森堡）、$\hat W=e^{i\hat H_0t}$（相互作用）。
4. **不改变任何物理**：概率、期望值、谱都不随绘景变。

---

## 4. 自检

- [ ] 写出 $\lvert\psi_I\rangle$、$\hat A_I$、$\hat V_I$ 的定义
- [ ] 说明为什么 $\hat W\hat H_0=\hat H_0\hat W$
- [ ] 用乘积法则推出 (1)，并指出哪一步用了薛定谔方程
- [ ] 说明 $\hat V=0$ 与 $\hat H_0=0$ 两个极限各回到哪种绘景
