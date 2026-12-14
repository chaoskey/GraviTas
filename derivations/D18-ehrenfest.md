# D18 · Ehrenfest 定理：$\frac{d}{dt}\langle\hat q\rangle=\frac{\langle\hat p\rangle}{m}$

> 建档 2026-12-14 · 上游：[D17](D17-heisenberg-equation.md)、[D11](D11-commutator-p-fq.md)、[D10](D10-hamiltonian.md)
> 下游：无
> 本卡把海森堡方程代进 $\hat q,\hat p$，得到"期望值走经典方程"。

---

## 0. 命题

$$
\frac{d}{dt}\langle\hat q\rangle=\frac{1}{m}\langle\hat p\rangle,
\qquad
\frac{d}{dt}\langle\hat p\rangle=-\bigl\langle V'(\hat q)\bigr\rangle\tag{1}
$$

**它在讲什么**：把 (1) 的两条方程并起来，就是牛顿方程 $\ddot q=-V'(q)/m$ 的期望值版本。

---

## 1. 证明

**位置。** 用 [D17](D17-heisenberg-equation.md) 的期望值方程，并注意 $V(\hat q)$ 与 $\hat q$ 对易：

$$
\begin{align}
\frac{d}{dt}\langle\hat q\rangle
&=i\bigl\langle[\hat H,\hat q]\bigr\rangle
=i\Bigl\langle\Bigl[\frac{\hat p^{2}}{2m}+V(\hat q),\hat q\Bigr]\Bigr\rangle
=i\Bigl\langle\Bigl[\frac{\hat p^{2}}{2m},\hat q\Bigr]\Bigr\rangle
\qquad[V(\hat q),\hat q]=0\\
&=\frac{i}{2m}\bigl\langle\hat p[\hat p,\hat q]+[\hat p,\hat q]\hat p\bigr\rangle
\qquad\text{Leibniz}\\
&=\frac{i}{2m}\bigl\langle\hat p(-i)+(-i)\hat p\bigr\rangle
\qquad[\hat p,\hat q]=-i\\
&=\frac{1}{m}\bigl\langle\hat p\bigr\rangle
\end{align}
$$

**动量。** 同理，$\hat p^{2}$ 与 $\hat p$ 对易：

$$
\begin{align}
\frac{d}{dt}\langle\hat p\rangle
&=i\bigl\langle[\hat H,\hat p]\bigr\rangle
=i\bigl\langle[V(\hat q),\hat p]\bigr\rangle
\qquad[\hat p^{2},\hat p]=0\\
&=-i\bigl\langle[\hat p,V(\hat q)]\bigr\rangle
\qquad[V,\hat p]=-[\hat p,V]\\
&=-i\bigl\langle-iV'(\hat q)\bigr\rangle
\qquad\text{[D11](D11-commutator-p-fq.md) 取 }f=V\\
&=-\bigl\langle V'(\hat q)\bigr\rangle
\end{align}
$$

【**证毕**】

---

## 2. 一致性检验

| 检验 | 结果 |
|---|---|
| 自由粒子 $V=0$ | $\langle\hat p\rangle$ 为常数，$\langle\hat q\rangle$ 线性增长 ✅ |
| 谐振子 $V=\frac12m\omega^{2}q^{2}$ | $\frac{d^{2}}{dt^{2}}\langle\hat q\rangle=-\omega^{2}\langle\hat q\rangle$，与经典同频 ✅ |
| 经典极限 | 波包窄到可忽略涨落时，$\langle V'(\hat q)\rangle\to V'(\langle\hat q\rangle)$ ✅ |

---

## 3. 备注与边界

1. **只是期望值的方程，不是经典力学成立。** 一般情形 $\langle V'(\hat q)\rangle\neq V'(\langle\hat q\rangle)$，差的是 $V$ 的曲率乘方差——量子修正在这里。
2. **窄波包极限**：只有波包宽度可以忽略时，期望值才真正"走经典轨道"。
3. **定义域**：要求 $\psi$ 落在 $\hat H$、$\hat q$、$\hat p$ 的公共定义域内。
4. **它是海森堡方程的特例**：取 $\hat A=\hat q,\hat p$ 而已。

---

## 4. 自检

- [ ] 用 $[\hat p^{2},\hat q]=-2i\hat p$ 推出位置方程
- [ ] 说明 $[V(\hat q),\hat p]=iV'(\hat q)$ 从哪里来
- [ ] 用谐振子验证两条方程合起来是经典方程
- [ ] 指出"期望值走经典方程"与"经典力学成立"的差别
