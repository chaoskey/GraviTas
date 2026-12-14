# D20 · 自由传播子与波包扩散

> 建档 2026-12-14 · 上游：[D06](D06-momentum-translation-stone.md)、[D09](D09-uncertainty.md)、[D10](D10-hamiltonian.md)、[D05](D05-functional-calculus-and-kernel.md)（默认）
> 下游：无
> 本卡把自由粒子的演化解到底：传播子是一个高斯积分，高斯波包只会变宽。

---

## 0. 命题

**传播子**（[D10](D10-hamiltonian.md) 的时刻 $t$ 位置核）：

$$
K(q,q';t)\equiv\bigl\langle q\bigl\lvert e^{-i\hat Ht}\bigr\lvert q'\bigr\rangle
=\Bigl(\frac{m}{2\pi it}\Bigr)^{1/2}\exp\Bigl(\frac{im(q-q')^{2}}{2t}\Bigr)\tag{1}
$$

**波包扩散**：取 [D09](D09-uncertainty.md) §5 的最小不确定高斯，宽度 $\sigma$、$\Delta p=1/(2\sigma)$，则

$$
\Delta q(t)^{2}=\sigma^{2}+\Bigl(\frac{\Delta p\,t}{m}\Bigr)^{2},
\qquad
\Delta q(t)\,\Delta p=\frac12\sqrt{1+\Bigl(\frac{t}{\tau}\Bigr)^{2}},
\qquad
\tau\equiv 2m\sigma^{2}\tag{2}
$$

**它在讲什么**：自由演化把位置的不确定性按"动量弥散乘时间除以质量"放大；乘积在 $t=0$ 取到 $1/2$，此后再也回不去。

---

## 1. 证明

### 1.1 传播子

把动量完备性 $1\!\!1=\int dp\,\lvert p\rangle\langle p\rvert$（[D06](D06-momentum-translation-stone.md) §4）插在中间。$\lvert p\rangle$ 是 $\hat H$ 的本征态，$\hat H\lvert p\rangle=\frac{p^{2}}{2m}\lvert p\rangle$，故 $e^{-i\hat Ht}\lvert p\rangle=e^{-ip^{2}t/2m}\lvert p\rangle$。于是

$$
\begin{align}
K(q,q';t)
&=\int dp\,\langle q\lvert p\rangle\,e^{-ip^{2}t/2m}\,\langle p\lvert q'\rangle
\qquad\text{插入完备性}\\
&=\frac{1}{2\pi}\int dp\,e^{ip(q-q')-ip^{2}t/2m}
\qquad\langle q\lvert p\rangle=\tfrac{1}{\sqrt{2\pi}}e^{ipq}\\
&=\Bigl(\frac{m}{2\pi it}\Bigr)^{1/2}\exp\Bigl(\frac{im(q-q')^{2}}{2t}\Bigr)
\qquad\text{高斯积分}
\end{align}
$$

最后一步用 $\int dp\,e^{-ap^{2}+bp}=\sqrt{\pi/a}\,e^{b^{2}/4a}$，其中 $a=\frac{it}{2m}$、$b=i(q-q')$。

### 1.2 波包扩散

初态取 [D09](D09-uncertainty.md) §5 的高斯，其动量振幅为 $\tilde\psi(p)\propto e^{-\sigma^{2}p^{2}}e^{-ipq_0}$（[D06](D06-momentum-translation-stone.md) §4 的傅里叶变换）。代入一般解

$$
\psi(q,t)=\frac{1}{\sqrt{2\pi}}\int dp\,e^{i(pq-p^{2}t/2m)}\,\tilde\psi(p)
$$

被积函数是 $p$ 的高斯：

$$
\psi(q,t)\propto\int dp\,\exp\!\Bigl(-\Bigl(\sigma^{2}+\frac{it}{2m}\Bigr)p^{2}+i(q-q_0)p\Bigr)
\propto\exp\!\Bigl(-\frac{(q-q_0)^{2}}{4A}\Bigr),
\qquad
A\equiv\sigma^{2}+\frac{it}{2m}
$$

取模平方，宽度由 $\operatorname{Re}\frac{1}{A}$ 决定：

$$
\lvert\psi(q,t)\rvert^{2}\propto\exp\!\Bigl(-\frac{(q-q_0)^{2}}{2\sigma(t)^{2}}\Bigr),
\qquad
\sigma(t)^{2}=\frac{\sigma^{4}+t^{2}/(4m^{2})}{\sigma^{2}}
=\sigma^{2}+\Bigl(\frac{t}{2m\sigma}\Bigr)^{2}
$$

代入 $\Delta p=\frac{1}{2\sigma}$ 即得 (2)。

【**证毕**】

---

## 2. 一致性检验

| 检验 | 结果 |
|---|---|
| $t\to0$ | $K\to\delta(q-q')$（[D05](D05-functional-calculus-and-kernel.md) 的核语言）✅ |
| 归一化 | $\int dq\,\lvert\psi(q,t)\rvert^{2}=1$ ✅ |
| 最小不确定 | $t=0$ 时 $\Delta q\,\Delta p=\frac12$，与 [D09](D09-uncertainty.md) 的等号态一致 ✅ |
| 量纲 | $m/(2\pi it)$ 的量纲是长度的倒数，$K$ 的量纲是 $1/\text{长度}$ ✅ |

---

## 3. 备注与边界

1. **自由粒子专用。** 有势时 $K$ 一般不能闭式写出；谐振子等少数情形例外。
2. **平方根取支。** $t>0$ 时 $\sqrt{1/i}=e^{-i\pi/4}$；$t<0$ 要取相反的支。
3. **扩散不是"粒子变大"。** 是不同动量分量以不同速度 $p/m$ 跑散了——$\Delta p$ 越大，散得越快。
4. **乘积变大。** $\Delta q\,\Delta p$ 随时间增长，只有 $t=0$ 时是最小不确定态；演化后不再是等号态。

---

## 4. 自检

- [ ] 用动量完备性推出传播子，并说出高斯积分里的 $a,b$
- [ ] 说明 $t\to0$ 时 $K$ 为什么趋于 $\delta$
- [ ] 从复宽度 $A$ 的实部读出 $\sigma(t)^{2}$
- [ ] 解释"波包扩散"的物理来源，以及为什么 $\Delta q\,\Delta p$ 会变大
