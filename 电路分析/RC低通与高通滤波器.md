---
date: 2026-12-28 19:47
aliases: [RC低通滤波器, RC高通滤波器, 一阶RC滤波器, 低通滤波器, 高通滤波器, 截止频率, 截止频率公式, 转折频率, 伯德图, Bode图, 频率三角形, RC filter, low-pass, high-pass]
tags: [电路分析, 滤波, 频率响应]
---

# RC 低通与高通滤波器

> 一个电阻、一个电容串联，输出取 C 两端是低通，取 R 两端是高通；两者的截止频率是同一个数 $f_c=\dfrac{1}{2\pi RC}$。

**是什么**：一阶 RC 分压网络。电容的容抗 $X_C=\dfrac{1}{2\pi fC}$ 随频率下降，电压在 R 和 C 之间的分配就随频率变化——把高频分到地上就是低通，把低频挡在电容上就是高通。
**什么时候用**：按键消抖、ADC 抗混叠前端、PWM 平滑、隔直耦合、去掉传感器直流偏置、判断一个 RC 网络的通带和相移。
**关键数字**：$f_c=\dfrac{1}{2\pi RC}$；$f=f_c$ 时输出 $0.707$（$-3\ \mathrm{dB}$）、相移 $\pm45^\circ$；一阶每 $\times10$ 频率衰减 $\mp20\ \mathrm{dB}$。

## 一、电路：低通和高通只差输出取在哪

![[01-低通与高通.svg|720]]

| 类型 | 结构 | 输出去哪取 | 低频 $f\to0$（C 近似开路） | 高频 $f\to\infty$（C 近似短路） | 输出相移 |
| --- | --- | --- | --- | --- | --- |
| 低通 | R 串、C 并到地 | **C 两端** | $v_o\approx v_i$（通） | $v_o\to0$（阻） | $0\to-90^\circ$，$f_c$ 处 $-45^\circ$ |
| 高通 | C 串、R 并到地 | **R 两端** | $v_o\to0$（阻） | $v_o\approx v_i$（通） | $+90^\circ\to0^\circ$，$f_c$ 处 $+45^\circ$ |

记法：**谁并到地，输出取谁——C 并到地就是低通，R 并到地就是高通**；另一个元件的两端不取。

- 低通：高频时 $X_C$ 小，电容把高频旁路到地；低频时 $X_C$ 大，信号几乎原样到达输出。
- 高通：低频时 $X_C$ 大，几乎全部电压落在电容上、R 上分不到；高频时电容近似短路，输入直接加在 R 上。

## 二、最短的答案：令 $X_C=R$

已知容抗 $X_C=\dfrac{1}{2\pi f C}$。所谓截止频率（$-3\ \mathrm{dB}$ 点）恰好是**容抗大小等于电阻**的那个频率，直接令两者相等：

$$X_C=R\quad\Longrightarrow\quad \frac{1}{2\pi f_c C}=R\quad\Longrightarrow\quad \boxed{\,f_c=\frac{1}{2\pi RC}\,}$$

所以 $f_c$ 不是另一个独立公式：它就是 $X_C$ 的式子在 $X_C=R$ 时的解。两个电路都在这个频率到 $-3\ \mathrm{dB}$：

| 电路 | 分压比（取模） | 代入 $X_C=R$ |
| --- | --- | --- |
| 低通（取 C） | $\dfrac{V_o}{V_i}=\dfrac{X_C}{\sqrt{R^2+X_C^2}}$ | $\dfrac{R}{\sqrt{R^2+R^2}}=\dfrac{1}{\sqrt2}\approx0.707$ |
| 高通（取 R） | $\dfrac{V_o}{V_i}=\dfrac{R}{\sqrt{R^2+X_C^2}}$ | 同样是 $\dfrac{1}{\sqrt2}$ |

## 三、为什么是 $-3\ \mathrm{dB}$，不是 $-6\ \mathrm{dB}$

看电压三角形最直观。串联回路里电流 $I$ 相同：

- 电阻压降 $V_R=IR$，**与电流同相**；
- 电容压降 $V_C=IX_C$，**滞后电流 $90^\circ$**；
- 两者正交，不能直接相加，总电压是矢量合成：$V_i=\sqrt{V_R^2+V_C^2}$。

当 $X_C=R$ 时 $V_R=V_C$，电压三角形是**等腰直角三角形**，斜边 $V_i=\sqrt2\,V_C$，于是输出（取 $V_C$）

$$\frac{V_o}{V_i}=\frac{V_C}{V_i}=\frac{1}{\sqrt2}\approx0.707$$

换算分贝：$A_{\mathrm{dB}}=20\log_{10}\dfrac{1}{\sqrt2}=-10\log_{10}2\approx-3.01\ \mathrm{dB}$。功率与电压平方成正比，$(1/\sqrt2)^2=\dfrac12$，所以也叫**半功率点**（用功率算：$10\log_{10}\dfrac12=-3.01\ \mathrm{dB}$）。

> 为什么不是 $1/2$（$-6\ \mathrm{dB}$）？因为 R、C 上的电压差 $90^\circ$，相等时合成的是 $\sqrt2$ 倍；只有两个**同相**的压降各占一半才是 $1/2$。$\sqrt2$ 正是「正交」带来的。

$f_c$ 处的相位：低通输出滞后输入 $45^\circ$，高通输出超前输入 $45^\circ$。

## 四、严格推导：用复阻抗写传递函数

电容的复阻抗 $Z_C=\dfrac{1}{j\omega C}$（$\omega=2\pi f$），其模就是 $|Z_C|=\dfrac{1}{\omega C}$。

**低通**（输出取 C 两端）按阻抗分压：

$$H(j\omega)=\frac{\underline V_o}{\underline V_i}=\frac{Z_C}{R+Z_C}=\frac{\dfrac{1}{j\omega C}}{R+\dfrac{1}{j\omega C}}=\frac{1}{1+j\omega RC}$$

取模：

$$\left|\frac{\underline V_o}{\underline V_i}\right|=\frac{1}{\sqrt{1+(\omega RC)^2}}$$

令它等于 $1/\sqrt2$：$1+(\omega_c RC)^2=2\ \Rightarrow\ \omega_c RC=1\ \Rightarrow\ \omega_c=\dfrac{1}{RC}$，再换回频率：

$$f_c=\frac{\omega_c}{2\pi}=\frac{1}{2\pi RC}$$

**高通**（输出取 R 两端）完全对称：

$$H(j\omega)=\frac{R}{R+Z_C}=\frac{j\omega RC}{1+j\omega RC},\qquad \left|\frac{\underline V_o}{\underline V_i}\right|=\frac{\omega RC}{\sqrt{1+(\omega RC)^2}}$$

令它等于 $1/\sqrt2$ 照样得 $\omega_c RC=1$，所以**高低通共用同一个截止频率公式**。

相位也一并得到：

| 电路 | 相移 $\varphi(f)$ | $f\to0$ | $f=f_c$ | $f\to\infty$ |
| --- | --- | --- | --- | --- |
| 低通 | $-\arctan(\omega RC)=-\arctan(f/f_c)$ | $0^\circ$ | $-45^\circ$ | $-90^\circ$ |
| 高通 | $+90^\circ-\arctan(\omega RC)=\arctan(f_c/f)$ | $+90^\circ$ | $+45^\circ$ | $0^\circ$ |

引入时间常数 $\tau=RC$，则 $f_c=\dfrac{1}{2\pi\tau}$，和 [[基本元件/电容器|电容器]] 里充放电的 $\tau$ 是同一个。

**LaTeX 推导链一览**（可直接复制）：

$$\begin{aligned}
i(t) &= C\frac{\mathrm{d}v}{\mathrm{d}t},\qquad v(t)=V_m\sin(\omega t)\ \Longrightarrow\ X_C=\frac{1}{\omega C}=\frac{1}{2\pi fC},\quad Z_C=\frac{1}{j\omega C}\\[4pt]
H_{\mathrm{LP}}(j\omega) &= \frac{Z_C}{R+Z_C}=\frac{1}{1+j\omega RC}
\ \Longrightarrow\ \left|H_{\mathrm{LP}}\right|=\frac{1}{\sqrt{1+(\omega RC)^2}}\\[4pt]
H_{\mathrm{HP}}(j\omega) &= \frac{R}{R+Z_C}=\frac{j\omega RC}{1+j\omega RC}
\ \Longrightarrow\ \left|H_{\mathrm{HP}}\right|=\frac{\omega RC}{\sqrt{1+(\omega RC)^2}}\\[4pt]
X_C=R &\Longleftrightarrow \frac{1}{2\pi f_c C}=R\Longleftrightarrow \omega_c RC=1\Longleftrightarrow \boxed{\,f_c=\frac{1}{2\pi RC}\,}\\[4pt]
\left|H\right|_{f=f_c} &= \frac{1}{\sqrt2}\approx0.707,\qquad A_{\mathrm{dB}}=20\log_{10}\frac{1}{\sqrt2}\approx-3.01\ \mathrm{dB}
\end{aligned}$$

## 五、再往上一层的来源：容抗 $1/(2\pi fC)$ 怎么来

电容的伏安关系是 $i=C\,\dfrac{\mathrm{d}v}{\mathrm{d}t}$。加正弦电压 $v=V_m\sin(\omega t)$，求导带出一个 $\omega$：

$$i=\omega C V_m\cos(\omega t)=\omega C V_m\sin(\omega t+90^\circ)\quad\Longrightarrow\quad I_m=\omega C V_m\quad\Longrightarrow\quad X_C=\frac{V_m}{I_m}=\frac{1}{\omega C}=\frac{1}{2\pi fC}$$

- 那个 $2\pi$ 就是角频率 $\omega=2\pi f$ 的换算系数；$\omega_c=\dfrac1{RC}$ 没有 $2\pi$，$f_c=\dfrac1{2\pi RC}$ 才有。
- 顺带读出：**电容电流超前电压 $90^\circ$**，这才有上面电压三角形里的正交。
- 整条链：$i=C\,dv/dt\;\Rightarrow\;X_C=\dfrac{1}{2\pi fC}\;\xrightarrow{X_C=R}\;f_c=\dfrac{1}{2\pi RC}$。

## 六、频率三角形：频率不占边，只改竖边

「有没有频率三角形」分两层看：

- **相量层面：没有独立的频率三角形**，只有电压三角形和与之相似的阻抗三角形（$V=IZ$，三边同乘电流 $I$）。三边是 $V_R$、$V_C$、斜边 $V_i$。频率不占一条边，它决定竖边 $X_C$ 的长度：

$$\frac{X_C}{R}=\frac{1}{\omega RC}=\frac{f_c}{f}$$

所以把输入 $V_i$ 固定（斜边定长），频率越高竖边越短、三角形越扁；$f=f_c$ 时恰好等腰直角。

![[02-频率三角形.svg|720]]

| $f/f_c$ | $X_C/R$ | 三角形夹角 $\varphi=\arctan(X_C/R)$ | 低通增益 $\lvert V_o/V_i\rvert$ | 低通相移 | 高通增益 | 高通相移 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.25 | 4 | $76^\circ$ | 0.24 | $-14^\circ$ | 0.97 | $+76^\circ$ |
| 1 | 1 | $45^\circ$ | 0.71 | $-45^\circ$ | 0.71 | $+45^\circ$ |
| 4 | 0.25 | $14^\circ$ | 0.97 | $-76^\circ$ | 0.24 | $+14^\circ$ |

注意区分两个角：三角形里与横边 $V_R$ 的夹角 $\varphi=\arctan(X_C/R)=\arctan(f_c/f)$；低通**输出**的相移是 $-\arctan(f/f_c)=-(90^\circ-\varphi)$，两者互余，别混。

- **伯德图层面：确实有一个「频率三角形」**——下一节折线图里的直角三角形：横边 1 个十倍频程，竖边 20 dB，斜边就是渐近线斜率。

## 七、伯德图：斜率三角形

![[03-伯德图.svg|740]]

| 频段 | 低通 | 高通 |
| --- | --- | --- |
| $f\ll f_c$ | $0\ \mathrm{dB}$，近似直通 | 按 $+20\ \mathrm{dB/dec}$ 上升（衰减） |
| $f=f_c$ | $-3.01\ \mathrm{dB}$（0.707），$-45^\circ$ | $-3.01\ \mathrm{dB}$，$+45^\circ$ |
| $f\gg f_c$ | 按 $-20\ \mathrm{dB/dec}$ 下降 | $0\ \mathrm{dB}$，近似直通 |

精确式：

$$A_{\mathrm{dB,低通}}=-10\log_{10}\!\left[1+\left(\frac{f}{f_c}\right)^2\right],\qquad A_{\mathrm{dB,高通}}=-10\log_{10}\!\left[1+\left(\frac{f_c}{f}\right)^2\right]$$

远离 $f_c$ 时的渐近近似：

- 低通 $f\gg f_c$：$A_{\mathrm{dB}}\approx-20\log_{10}(f/f_c)$，即**频率每 $\times10$ 下降 20 dB**；
- 高通 $f\ll f_c$：$A_{\mathrm{dB}}\approx-20\log_{10}(f_c/f)$，即**频率每 $\times10$ 上升 20 dB**。

**斜率三角形**：横边是 1 个十倍频程（$f\to10f$，对数坐标上长度 1），竖边是 20 dB，斜边即渐近线——斜率 $\mp20\ \mathrm{dB/dec}$。每多一个 RC 极点就多叠一个这样的三角形：二阶 $-40\ \mathrm{dB/dec}$，$n$ 阶 $\mp20n\ \mathrm{dB/dec}$。渐近线在 $f_c$ 处交于 0 dB，真实曲线在拐点处比它低 3 dB。

一阶很平缓：要把幅度压到 10%（$-20\ \mathrm{dB}$）需要 $f=10f_c$；压到 1%（$-40\ \mathrm{dB}$）需要 $f=100f_c$。所以「滤干净」要么把频率拉开，要么多加几阶。

## 八、常用参数与工程要点

由 $\tau=RC$，$f_c=\dfrac{1}{2\pi\tau}$：

| R | C | $\tau=RC$ | $f_c$ |
| --- | --- | --- | --- |
| 1 kΩ | 10 nF | 10 µs | 15.9 kHz |
| 1 kΩ | 100 nF | 100 µs | 1.59 kHz |
| 10 kΩ | 100 nF | 1 ms | 159 Hz |
| 10 kΩ | 1 µF | 10 ms | 15.9 Hz |
| 100 kΩ | 1 µF | 100 ms | 1.59 Hz |

- **10 倍规则（电阻）**：后级输入电阻至少取到前级 R 的 10 倍，负载效应才小于约 10%。
- **源内阻**：高通里信号源内阻 $R_s$ 直接串在回路的 R 上，实际 $f_c=\dfrac{1}{2\pi(R+R_s)C}$，$R_s$ 不可忽略时要一起算。
- **负载**：低通输出端接 $R_L$ 后与 C 并联，直流增益变成 $\dfrac{R_L}{R+R_L}$；C 看到的等效电阻是 $R\parallel R_L$，截止频率抬高到 $f_c=\dfrac{1}{2\pi(R\parallel R_L)C}$。输出取 C 时后级最好高阻。
- **典型用途**：低通——按键消抖（时间常数 ≫ 抖动时间）、PWM 平滑成直流、ADC 抗混叠前端、去毛刺；高通——电容隔直耦合（$f_c$ 取到最低信号频率的 1/10 以下）、交流放大器输入去偏置、把方波变成尖脉冲（微分近似）。
- **一阶不够陡**时用二阶（Sallen-Key 或多级 RC），代价是 Q 值、振铃和相位裕度，另开一篇。

## 常见错法

1. **以为到了 $f_c$ 就完全截止**：$f_c$ 只是 $-3\ \mathrm{dB}$ 点；一阶之后只按 20 dB/dec 慢慢掉，压到 $-40\ \mathrm{dB}$ 要 100 倍频率。
2. **把 $-3\ \mathrm{dB}$ 写成 $-6\ \mathrm{dB}$ 或 $0.5$**：R、C 电压正交，等比是 $1/\sqrt2$ 不是 $1/2$；$1/2$ 是两个同相压降的等分。
3. **$f_c$ 和 $\omega_c$ 混用**：$\omega_c=1/RC$（无 $2\pi$），$f_c=1/(2\pi RC)$（有 $2\pi$）。
4. **低通/高通取错输出**：低通取 C（C 并到地），高通取 R；取错就把通带和阻带对调了。
5. **相移符号搞反**：低通输出**滞后**（负），高通输出**超前**（正）；$f_c$ 处 $\pm45^\circ$，极限 $\pm90^\circ$。
6. **把 $X_C=R$ 说成「压降各一半」**：幅值相等但差 $90^\circ$，合成电压是 $\sqrt2$ 倍，所以输出只有 0.707。
7. **忘了源内阻和负载**：高通串入 $R_s$ 抬高 $f_c$；低通接负载既降增益又改 $f_c$。
8. **20log 与 10log 混用**：电压/电流比用 $20\log_{10}$，功率比用 $10\log_{10}$，本质相同（$20\log|H|=10\log|H|^2$）。
9. **拿一阶 RC 当抗混叠滤波器却不算衰减量**：$f_c$ 处才 3 dB，混叠源的衰减要按 20 dB/dec 现算，不够就加阶数或提高采样率。

## 小结

- 一阶 RC：低通取 C、高通取 R；$f_c=\dfrac{1}{2\pi RC}=\dfrac{\omega_c}{2\pi}$，$\omega_c=\dfrac1{RC}=\dfrac1\tau$。
- 两条推导路等价：几何上令 $X_C=R$，复数上令 $|H|=1/\sqrt2$。
- $f_c$ 处输出 0.707（$-3.01\ \mathrm{dB}$、半功率）、相移 $\pm45^\circ$；$\sqrt2$ 而非 2 来自 $90^\circ$ 正交。
- 频率不占三角形的边，只改竖边 $X_C/R=f_c/f$；伯德图的斜率三角形：1 个十倍频程 ↔ 20 dB，一阶 $\pm20\ \mathrm{dB/dec}$。
- 想更陡就要更高阶，代价是 Q 值和相位。

## 相关

- [[基础电学/阻抗与相量|阻抗与相量]] —— 阻抗三角形、电压三角形与复阻抗 $Z=R+jX$
- [[基本元件/电容器|电容器]] —— 容抗 $i=C\,\mathrm{d}u/\mathrm{d}t$ 的来龙去脉、RC 充放电与时间常数 $\tau$
- [[基础电学/交流电与三相电|交流电与三相电]] —— 正弦量三要素、相位差与有效值
- [[电路分析/差分放大电路|差分放大电路]] —— 输入/输出端的一阶 RC 滤波实例
- [[电路分析/概览|电路分析]] —— 本分区索引
