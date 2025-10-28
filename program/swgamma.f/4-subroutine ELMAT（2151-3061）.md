### 2151 2154 ELMAT子程序开始
### 2152-2255 变量声明与常数赋值
### 2256-2257 ELMAT子程序注释
> ELMAT calculates the Woods-Saxon potential matrix elements in the <mark style="background: #FF5582A6;">goodman basis</mark>.
### 2258-2260 设置变量 IDIMEN 控制计算的单粒子能级数
### 2261-2265 设置形变原子核表面参数DHOMPR、DHOMZ、HOMPRR、HOMZZ
### 2266-2273 为字符型数组 IZNAK 赋值
- IZNAK(1)= '+'
- IZNAK(2)= ' '
- IZNAK(3)= '-'
- IZNAK(4)= 'E'
- IZNAK(5)= 'E'
- IZNAK(6)= 'E'
### 2274-2275 计算势场
$$
\begin{align}
&V_{so}^1 = \kappa \frac{\mu}{\hbar^2} \sqrt{HOMZ*HOMPR} \\
&V_{so}^2 = \kappa \frac{\mu}{\hbar^2} HOMZ
\end{align}
$$
### 2276-2296 设置数值积分最大格点数（边界）
- CSTRET = CSTR = CMALE $\cdot r_{0c}$
### 2297-2306 计算基矢维数
### 2307-2316 能量数组初始化
### 2317-2329 🔄高斯-厄米积分
- XH存储厄米采样点，WH存储厄米权重
- 🔁 调用子程序DHEP计算采样点对应的厄米多项式数值及其导数数值
### 2330-2341 常数初始化
### 2342-2351 常数递归计算
### 2352-2366 高斯-拉盖尔积分数组初始化
- XL存储拉盖尔采样点，XH存储拉盖尔权重
### 2367-2384 按格点数值计算 $\cos (\lambda*\phi)$ 并存入一维数组 WCOS(IFI,ILAM)
### 2385-2444 对Woods-Saxon势函数进行GAUSS-TCHEBYSHEV积分
- 2406 🔁 调用子程序POTF计算Woods-Saxon中心势
$$
V_{central} = \frac{V_0}{1+e^{(r/a_{0c}) \cdot l(\xi, \eta)}}
$$
	- 🔁 调用子程序 [[5-subroutine DISTAN（1578-1715）| DISTAN(V,U,FI,DIST)]] 计算核形变函数
- 2407 🔁 调用子程序SORF计算Woods-Saxon自旋轨道耦合势
$$
V_{so} = \frac{V_{0so}}{1+e^{(r_{so}/a_{so}) \cdot l(\xi, \eta)}}
$$
	- 🔁 调用子程序 [[5-subroutine DISTAN（1578-1715）| DISTAN(VV,UU,FI,DIST)]] 计算核形变函数
- 2409 🔁 调用子程序COULOM计算Woods-Saxon库仑势
	- 🔁 调用子程序 YLM(X,Y,YL) 计算球谐函数
- 2413-2423 
$$
\begin{align}
ABO(\lambda) = ABO(\lambda) + V_{cen} \cdot \cos(\lambda \varphi) \\ \\
BBO(\lambda) = BBO(\lambda) + V_{so} \cdot \cos(\lambda \varphi) \\ \\
\end{align}
$$
- 2424-2444
$$
\begin{align}
&PF(IL,IH,ILAM) = \frac{ABO(ILAM)}{FNFI} \\ \\
&SF(IL,IH,ILAM) = \frac{BBO(ILAM)}{FNFI} \quad (FNFI = NFI = 32 \rightarrow 格点数)
\end{align}
$$
### 2445-2509 利用厄米多项式递推关系计算 $a_{so}$，$a_{central}$
$$
\begin{align}
&X = \sum PF(IL,IH,ILAM) \cdot 2w_k f^2(x_k) = ZHSO(ILAM,IL,NR) \rightarrow spin-orbit \ term \\ \\
&Y = \sum SF(IL,IH,ILAM) \cdot 2w_k f^2(x_k) = ZHC(ILAM,IL,NR) \rightarrow central \ term
\end{align}
$$
- 2476-2507 
$$
\begin{align}
&a_{so} = \sum H_{so}(i_1) - 2K \cdot H_{so}(i_2) + 2M \cdot H_{so}(i_3) \\ \\
&a_{central} = \sum H_c(i_1) - 2K \cdot H_c(i_2) + 2M \cdot H_c(i_3)
\end{align}
$$
> 作为第 NR=N1N2(N,N) 组 $a_{so}, a_{central}$ 值存入 ZHSO(ILAM,IL,NR) 和 ZHC (ILAM,IL,NR) 数组中
### 2510-2518 $f_p(x_i)$ 函数赋值
$$
f_p(x_i) = w_if^p(x_i)
$$
### 2519-2535 🔄 计算拉盖尔函数 (FL) 及其导数 (DFL)
- 2527 🔁 调用子程序 DLAP(XX,FL,DFL,NROM,ILAMM,IDIML) 计算拉盖尔多项式及其导数
### 2536-3006

