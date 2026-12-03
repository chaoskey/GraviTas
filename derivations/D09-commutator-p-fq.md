# D09 · 对易子 $[\hat p,f(\hat q)]=-i f'(\hat q)$

> 建档 2026-11-06 · 上游：[D00](D00-commutator-axiom.md)、[D05](D05-functional-calculus-and-kernel.md)、[D06](D06-momentum-translation-stone.md)
> 下游：无卡片依赖
> 网格登记见 [derivations/README](README.md)

---

## 0. 命题

$$
[\hat p,f(\hat q)]=-i\,f'(\hat q)
$$

**适用条件**：

1. $f$ 在 $0$ 的邻域内解析（或 $f$ 是多项式），$f(\hat q)$ 按 [D05](D05-functional-calculus-and-kernel.md) §1.1 的幂级数定义；
2. 等式在公共的稠密定义域上成立——$\hat p$ 与 $f(\hat q)$ 都无界；
3. 符号依赖本仓库约定 $[\hat q,\hat p]=i$；换成相反的约定，右边差一个负号（§3 第 4 条）。

**它在讲什么**：$\hat p$ 与任何"只是 $\hat q$ 的函数"都不对易，但结果**不再是微分算子，而是一个乘法算子**——乘以 $-if'$。这个"降格"是后面一切展开能算出数来的原因。

---

## 1. 证明：一行

$\hat p$ 在位置表象下是求导再乘 $-i$（[D06](D06-momentum-translation-stone.md) §1.3）：$(\hat p\psi)(q)=-i\psi'(q)$。取 $\psi$ 在公共定义域内，逐项作用：

$$
\begin{aligned}
\bigl([\hat p,f(\hat q)]\psi\bigr)(q)
&=\hat p\bigl(f(q)\psi(q)\bigr)-f(q)\,\hat p\psi(q)\\
&=-i\bigl(f'\psi+f\psi'\bigr)+i\,f\,\psi'\\
&=-i\,f'(q)\,\psi(q)
\end{aligned}
$$

脱去 $\psi$：

$$
\boxed{[\hat p,f(\hat q)]=-i\,f'(\hat q)}
$$

**证毕。**

**这里只用了两件事**：乘法算子 $f(\hat q)$ 的作用是乘 $f(q)$（[D05](D05-functional-calculus-and-kernel.md) §3 的对角核），以及 $\hat p=-i\partial_q$（[D06](D06-momentum-translation-stone.md) §1）。乘积求导法则给出两项，其中 $f\psi'$ 那一项恰好被 $\hat p$ 自带的前因子抵消，**只剩 $f'$ 这一项**——这就是"降格"的来源。

---

## 2. 一致性检验

| 检验 | 左 | 右 | 结果 |
|---|---|---|---|
| $f=1$ | $[\hat p,\mathbb{1}]=0$ | $-i\cdot0=0$ | ✓ |
| $f=\hat q$ | $[\hat p,\hat q]=-i$ | $-i$ | ✓ |
| $f=\hat q^{2}$ | $[\hat p,\hat q]\hat q+\hat q[\hat p,\hat q]=-2i\hat q$ | $-i(2\hat q)$ | ✓ |
| $f=e^{i\lambda\hat q}$ | $-i(i\lambda)e^{i\lambda\hat q}=\lambda e^{i\lambda\hat q}$ | 与 [D05](D05-functional-calculus-and-kernel.md) §2.1 的同源函数对易律一致 | ✓ |
| 镜像命题 | $[\hat q,g(\hat p)]=ig'(\hat p)$ | 交换 $\hat q\leftrightarrow\hat p$，符号相反 | ✓ |

**镜像那一行值得记住**：交换位置与动量，正负号跟着换。写错符号是这条公式最常见的错误。

**Jacobi 恒等式**在所有用对易子计算的地方都默认成立：

$$
\bigl[A,[B,C]\bigr]+\bigl[B,[C,A]\bigr]+\bigl[C,[A,B]\bigr]=0
$$

它不是额外的定理，而是对易子作为**导子**的必然结果（展开即得）。

---

## 3. 备注与边界

1. **$f$ 的条件不能省。** 右侧出现 $f'$，所以 $f$ 至少要可微。对不可微的 $f$（例如阶跃 $\theta(q)$），$f'=\delta$，等式要在分布意义下读，且 $f(\hat q)$ 需改用谱分解定义（[D05](D05-functional-calculus-and-kernel.md) §1.2）。
2. **乘积求导法则要求 $\psi$ 可微。** 这一步不是形式操作：$f\psi$ 必须落在 $\hat p$ 的定义域里。对多项式 $f$，公共定义域就是 $D(\hat p)$；对解析 $f$，要取解析向量域。
3. **符号约定的影响。** 本页用 $[\hat q,\hat p]=i$，对应 $\hat p=-i\partial_q$。若某文献取 $[\hat q,\hat p]=-i$（等价于 $\hat p=+i\partial_q$），同一命题写成 $[\hat p,f]=+if'$。**判据**：看平移算符把波包挪向哪一边（[D06](D06-momentum-translation-stone.md) §3.1）。
4. **无界算子。** $\hat p$ 与 $f(\hat q)$ 都无界，等式不是"处处成立"，而是"在共同的稠密定义域上成立"。物理推导里通常默认这一点；写严格论证时要交代。

---

## 4. 自检

- [ ] 不看正文，用乘积求导法则一行写出 $[\hat p,f(\hat q)]$，并指出哪一项被抵消
- [ ] 说明 $f=\hat q^{2}$ 与 $f=e^{i\lambda\hat q}$ 两个特例的具体结果
- [ ] 说清为什么右边只剩 $f'$、没有 $f\psi'$ 残留
- [ ] 解释符号约定如何决定右侧是 $-if'$ 还是 $+if'$
- [ ] 指出这一步对 $\psi$ 的可微性要求，以及在什么定义域上成立
