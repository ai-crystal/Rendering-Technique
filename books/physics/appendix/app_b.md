# 附录 B　常数与单位换算

## B.1 基本物理常数

下表取自 CODATA 2018 推荐值。2019 年国际单位制改版之后，带"精确"二字的量按定义固定，不再有不确定度。

| 量 | 符号 | 数值 | 单位 |
|---|---|---|---|
| 真空中光速 | $c$ | $299792458$（精确） | $\mathrm{m\thinspace{}s^{-1}}$ |
| 真空介电常数 | $\varepsilon_0$ | $8.8541878128\times10^{-12}$ | $\mathrm{F\thinspace{}m^{-1}}$ |
| 真空磁导率 | $\mu_0$ | $1.25663706212\times10^{-6}$ | $\mathrm{H\thinspace{}m^{-1}}$ |
| 库仑常数 | $k=1/(4\pi\varepsilon_0)$ | $8.9875517923\times10^{9}$ | $\mathrm{N\thinspace{}m^2\thinspace{}C^{-2}}$ |
| 基本电荷 | $e$ | $1.602176634\times10^{-19}$（精确） | $\mathrm{C}$ |
| 普朗克常数 | $h$ | $6.62607015\times10^{-34}$（精确） | $\mathrm{J\thinspace{}s}$ |
| 电子质量 | $m_e$ | $9.1093837015\times10^{-31}$ | $\mathrm{kg}$ |
| 质子质量 | $m_p$ | $1.67262192369\times10^{-27}$ | $\mathrm{kg}$ |
| 阿伏伽德罗常数 | $N_A$ | $6.02214076\times10^{23}$（精确） | $\mathrm{mol^{-1}}$ |
| 玻尔兹曼常数 | $k_B$ | $1.380649\times10^{-23}$（精确） | $\mathrm{J\thinspace{}K^{-1}}$ |
| 万有引力常数 | $G$ | $6.67430\times10^{-11}$ | $\mathrm{N\thinspace{}m^2\thinspace{}kg^{-2}}$ |
| 电子伏特 | $\mathrm{eV}$ | $1.602176634\times10^{-19}$（精确） | $\mathrm{J}$ |
| 原子质量单位 | $\mathrm{u}$ | $1.66053906660\times10^{-27}$ | $\mathrm{kg}$ |

由表里的值可以算出两个常用组合。第一个是

$$\frac{1}{\sqrt{\varepsilon_0\mu_0}}=299792458\ \mathrm{m\thinspace{}s^{-1}} , \tag{B.1}$$

这正是光速，第二十七章会推这个式子。第二个是

$$\frac{\mu_0}{4\pi}=1.00000000055\times10^{-7}\ \mathrm{H\thinspace{}m^{-1}} , \tag{B.2}$$

2019 年以前这个数被定义为精确的 $10^{-7}$，改版之后 $\mu_0$ 变成实验值，与 $10^{-7}$ 的偏差在小数点后第十位，本书的计算一律取 $4\pi\times10^{-7}$。

## B.2 国际单位制

七个基本单位：

| 量 | 单位 | 符号 | 定义依据 |
|---|---|---|---|
| 长度 | 米 | m | 光在 $1/299792458$ 秒内走过的距离 |
| 质量 | 千克 | kg | 普朗克常数取 $6.62607015\times10^{-34}\ \mathrm{J\thinspace{}s}$ |
| 时间 | 秒 | s | 铯 133 原子特定跃迁频率的 $9192631770$ 个周期 |
| 电流 | 安培 | A | 基本电荷取 $1.602176634\times10^{-19}\ \mathrm{C}$ |
| 温度 | 开尔文 | K | 玻尔兹曼常数取 $1.380649\times10^{-23}\ \mathrm{J\thinspace{}K^{-1}}$ |
| 物质的量 | 摩尔 | mol | 阿伏伽德罗常数取 $6.02214076\times10^{23}$ |
| 发光强度 | 坎德拉 | cd | 给定频率的单色光源的光效率 |

电磁学用到的导出单位：

| 量 | 单位 | 符号 | 用基本单位表示 |
|---|---|---|---|
| 力 | 牛顿 | N | $\mathrm{kg\thinspace{}m\thinspace{}s^{-2}}$ |
| 功、能量 | 焦耳 | J | $\mathrm{N\thinspace{}m}=\mathrm{kg\thinspace{}m^2\thinspace{}s^{-2}}$ |
| 功率 | 瓦特 | W | $\mathrm{J\thinspace{}s^{-1}}$ |
| 电荷 | 库仑 | C | $\mathrm{A\thinspace{}s}$ |
| 电势 | 伏特 | V | $\mathrm{J\thinspace{}C^{-1}}=\mathrm{W\thinspace{}A^{-1}}$ |
| 电场强度 | 伏特每米 | $\mathrm{V\thinspace{}m^{-1}}$ | $\mathrm{kg\thinspace{}m\thinspace{}s^{-3}\thinspace{}A^{-1}}$ |
| 电容 | 法拉 | F | $\mathrm{C\thinspace{}V^{-1}}=\mathrm{A^2\thinspace{}s^4\thinspace{}kg^{-1}\thinspace{}m^{-2}}$ |
| 电阻 | 欧姆 | $\Omega$ | $\mathrm{V\thinspace{}A^{-1}}$ |
| 磁感应强度 | 特斯拉 | T | $\mathrm{V\thinspace{}s\thinspace{}m^{-2}}=\mathrm{kg\thinspace{}s^{-2}\thinspace{}A^{-1}}$ |
| 磁通量 | 韦伯 | Wb | $\mathrm{T\thinspace{}m^2}=\mathrm{V\thinspace{}s}$ |
| 电感 | 亨利 | H | $\mathrm{Wb\thinspace{}A^{-1}}=\mathrm{V\thinspace{}s\thinspace{}A^{-1}}$ |

两个容易混的单位是特斯拉和韦伯。特斯拉描述磁场的强弱，韦伯描述穿过一个面的磁通量，一韦伯等于一特斯拉乘一平方米。

## B.3 常用词头

| 词头 | 符号 | 因数 | 词头 | 符号 | 因数 |
|---|---|---|---|---|---|
| 太 | T | $10^{12}$ | 毫 | m | $10^{-3}$ |
| 吉 | G | $10^{9}$ | 微 | $\mu$ | $10^{-6}$ |
| 兆 | M | $10^{6}$ | 纳 | n | $10^{-9}$ |
| 千 | k | $10^{3}$ | 皮 | p | $10^{-12}$ |
| 厘 | c | $10^{-2}$ | 飞 | f | $10^{-15}$ |

## B.4 单位换算

| 换算 | 关系 |
|---|---|
| 电子伏特与焦耳 | $1\ \mathrm{eV}=1.602176634\times10^{-19}\ \mathrm{J}$ |
| 埃与米 | $1\ \mathrm{\mathring{A}}=10^{-10}\ \mathrm{m}$ |
| 高斯与特斯拉 | $1\ \mathrm{G}=10^{-4}\ \mathrm{T}$ |
| 奥斯特与安培每米 | $1\ \mathrm{Oe}=1000/(4\pi)\ \mathrm{A\thinspace{}m^{-1}}\approx79.577\ \mathrm{A\thinspace{}m^{-1}}$ |
| 卡与焦耳 | $1\ \mathrm{cal}=4.184\ \mathrm{J}$ |
| 千瓦时与焦耳 | $1\ \mathrm{kW\thinspace{}h}=3.6\times10^{6}\ \mathrm{J}$ |
| 标准大气压 | $1\ \mathrm{atm}=1.01325\times10^{5}\ \mathrm{Pa}$ |

高斯制与 SI 的差别不只是单位倍数。在高斯制里库仑定律写成 $F=q_1q_2/r^2$，不出现 $4\pi\varepsilon_0$，于是电场和磁场的量纲相同，麦克斯韦方程组里 $c$ 出现在旋度方程中。第二十八章给出两套写法之间的逐项对照。

## B.5 数量级

| 对象 | 量 | 数值 |
|---|---|---|
| 质子半径 | 长度 | $0.84\times10^{-15}\ \mathrm{m}$ |
| 氢原子半径 | 长度 | $5.3\times10^{-11}\ \mathrm{m}$ |
| 可见光波长 | 长度 | $4\text{–}7\times10^{-7}\ \mathrm{m}$ |
| 地球半径 | 长度 | $6.37\times10^{6}\ \mathrm{m}$ |
| 日地距离 | 长度 | $1.50\times10^{11}\ \mathrm{m}$ |
| 电子电荷 | 电荷 | $1.6\times10^{-19}\ \mathrm{C}$ |
| 典型静电电荷 | 电荷 | $10^{-9}\text{–}10^{-6}\ \mathrm{C}$ |
| 地磁场 | 磁感应强度 | $5\times10^{-5}\ \mathrm{T}$ |
| 永磁体表面 | 磁感应强度 | $0.1\text{–}1\ \mathrm{T}$ |
| 医用核磁共振 | 磁感应强度 | $1.5\text{–}3\ \mathrm{T}$ |
| 超导磁体 | 磁感应强度 | $10\text{–}20\ \mathrm{T}$ |
| 铜的电阻率 | 电阻率 | $1.68\times10^{-8}\ \Omega\thinspace{}\mathrm{m}$ |
| 铜中电子数密度 | 数密度 | $8.5\times10^{28}\ \mathrm{m^{-3}}$ |
| 家用电压 | 电势差 | $220\ \mathrm{V}$（有效值） |
| 空气击穿场强 | 电场强度 | $3\times10^{6}\ \mathrm{V\thinspace{}m^{-1}}$ |
| 电场强度（原子内部） | 电场强度 | $5\times10^{11}\ \mathrm{V\thinspace{}m^{-1}}$ |

原子内部的场强比空气击穿场强高五个数量级。这个对比说明为什么宏观的"高压"在原子尺度上根本不算大，也说明为什么经典电磁学在原子内部需要修正。
