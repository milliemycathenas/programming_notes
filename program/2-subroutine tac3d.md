## 计算方法输入参数读取
### 23 ➡️ subroutine tac3d(nsort,fname) 开始
- nsort：计算类型选项
- fname：输入文件名
### 24-67 输入文件变量含义注释
### 68-176 tac3d子程序变量声明
### 177-205 定义各输入文件单元号unit
- 4：.in文件
- 8：.log文件
- 11：.spa文件
- 12：.lis文件
- 14：.out文件
- 110：.origin(.spa)文件
> 质子/中子/总通过nsort变量区分。
### 206-208 从输入文件中读取各参数值
### 209-218 IWO输入选项
- IWO=0：根据输入文件取定费米能
- IWO=2：程序自洽计算费米能（推荐）
### 219-228 双层循环控制
- NPOUT：外循环次数（输入参数）
- ICYOUT：外层循环变量编号
- ICY：内层循环变量编号
> 要求内循环与外循环变量不同。
> 循环变量编号：1-$\varepsilon_2$, 2-$\varepsilon_4$, 3-$\gamma$, 4-$\Delta$, 5-$\lambda$, 6-$\omega$, 7-$\theta$, 8-$\varphi$ 
###  229-243 hybrid球形单粒子能级读取
> 若IP=$\pm$ 5, 则读取Woods-Saxon球形势场计算出的单粒子能级。
- PSPES.INP：质子单粒子能级
- NSPES.INP：中子单粒子能级
### 244-247 变量初始化
- pi：$\pi$
- iwave：
### 248-249 质量取正
- LUN=(A.lt.0.)：逻辑变量，判断单位取 MeV 还是 $\hbar\omega_0$
> 输入文件中输入-A代表以MeV为单位，输入+A代表以$\hbar\omega_0$ 为单位，此处在判断完所取单位后，将负值变回计算所需的正值。
### 250-251 打印输入参数
### 252-262 注释
### 263-264 赋值最高N壳和最低N壳的上一壳（+1）
### 265-266 打印质量数和质子/中子数
> 质子/中子取决于输入文件中IP为负/正。
### 267-341 选定单粒子能级计算方法并计算Nilsson壳修正参数$\kappa, \mu$

$$
\begin{align}
&AA(p) = \mu_n = 0.624 - 1.234\frac{A}{1000} \\
&SO0(p) = \kappa_n = 0.0641-0.0026\frac{A}{1000} \\
&AA(n) = \mu_p = 0.493 + 0.649\frac{A}{1000} \\
&SO0(n) = \kappa_p = 0.0766 - 0.0779\frac{A}{1000} \\
\end{align}
$$
### 342-365 根据递推公式计算 $\Gamma$ 函数，存入GM(I)数组
- GM(52) = $\Gamma(1)$ = 0! = 1
- GM(51) = $\Gamma (\frac{1}{2})$ = $\sqrt{\pi}$ = 1.7724
### 366-376 循环变量初始化
### 377-3278 [[2-subroutine tac3d#第一外循环 | 第一外循环]]
### 3279-3292 关闭输出文件
### 3293-3344 输出格式控制
### 3345-3346 推转单粒子能级计算结束 [[ObiBooks/ObiFiles/ObiWork_bk/theoretical model/TAC/program/1-program#1-21 选择计算类型（质子/中子/总/质子+中子+总）| return to main program]]

## 第一外循环
### 377-379 ➡️ 第一外循环开始
### 380-385 波函数输出控制
- IWW=0：不输出波函数
- IWW=10：nout2=3（否则nout2=1）
- IWW=20：输出波函数overlap
- IWW=30：输出RPA计算出的波函数
> 波函数输出只在准粒子计算下进行，要求$\Delta > 0$ ，$\Delta=0$ 且IWW=20/30时报错。
### 386-391 从输入文件中读取8个循环变量值
### 392-421 绝热/非绝热控制（组态相关）
- IDIA=0：adiabatic regime, demand the energetically lowest configuration of all states
- IDIA=1：diabatical regime in the inner loop
- IDIA=2：attempting additionally interaction removal at level crossing
- IDIA=3：first point in the outer loops is followed diabatically in 2D
- IDIA=4：2D diabatic tracing with interaction removal in both inner and outer loops
> 步长选取需要谨慎，格点不可太密
### 422-438 准粒子与波函数输出报错控制
### 439-459 循环变量赋值
- ICY=13：$\varepsilon_2$ 和 $\gamma$ 同时在外循环中根据输入值变化
- ICY=14：$\varepsilon_2$ 和 $\varepsilon_4$ 同时在外循环中根据输入值变化
### 460-470 内循环次数赋值
### 472-477 从输入文件中读取组态
- INOCC数组：存储10个激发粒子情况（INOCC(i)=0即为不激发）
### 478-483 注释
### 484-502 非准粒子计算报错控制
>  在要求准粒子计算的情况下，组态不为准粒子组态则报错。
### 503-512 读取energy shift E0 和non-zero pairing strength Gpair
### 513-544 若IWW=30 -> 打开RPA波函数输出文件
### 545-550 根据循环控制变量 lshift 为 波函数输出序号 iwfc 赋值
### 551-3276 [[2-subroutine tac3d#第二外循环 | 第二外循环]] （从iout2=1循环到nout2=1或3）
### 3277-3278 第一外循环结束 [[2-subroutine tac3d#计算方法输入参数读取 | return to input&output]]

## 第二外循环
### 556-560 ➡️ 第二外循环开始
### 561-587 打印循环变量取值到 .lis 和 .out 文件中
- NPart：所选三个N壳内的核子数
### 588-3240 ➡️ [[2-subroutine tac3d#形变参数循环 | 形变参数循环]]
### 3241-3274 将推转单粒子能级输出到 .spa 和 .origin.spa 文件中
### 3275-3276 第二外循环结束 [[2-subroutine tac3d#第一外循环 | return to first outer loop]]

## 形变参数内循环
### 588-606 根据形变参数初末值和循环次数计算形变参数输入值
### 607-610 形变参数内循环开始
- IRUNCY：内循环次数（当前是第IRUNCY次内循环）
### 611-619 代入形变参数到新变量（$\varepsilon_1$, $\varepsilon_2$, $\varepsilon_3$, $\varepsilon_4$, $\varepsilon_5$, $\varepsilon_6$, $\gamma$）
### 620-627 🔄 调用OMO2子程序计算并返回HOM ==体积守恒==
- HOM：==返回值(OMOM)==代表是否考虑体积守恒的传递参数，h_omega -> $\hbar \omega$ 
	- IVOL=0：volume NOT conserved and HOM=1 ($\hbar\omega_0=1$)
	- IVOL=1：volume conserved $\omega_x\omega_y\omega_z=\omega_0^3$ and hom(p)=hom(n) 
	- IVOL=2：volume conserved hom(p) NOT equal hom(n)
$$
\hbar\tilde{\omega_0} = 41A^{-1/3} (1\mp \frac{N-Z}{A}) \rm{MeV}
$$
- EPS2：$\varepsilon_2$
- GAR：$\gamma$
- EPS4：$\varepsilon_4$
> 🔁 调用[[3-subroutine OMO2 | subroutine OMO2(HOM,EPS2,GAR,EPS4)]] 返回HOM ($\hbar \omega$)
### 628-637 打印循环次数到屏幕
### 638-652 区分同位旋
- eta：measures isovector (pp,nn)to isoscalar (pn) force strength, eta=+2.d0/3.d0
- bb= $\tau_3 \cdot (eta) \cdot \frac{N-Z}{A} = \frac{2}{3}\tau_3\cdot\frac{N-Z}{A}$
### 653-656 注释-体积守恒IVOL选项和hom(tau)取值的关系
### 657 若 IVOL $\neq$ 2 即质子和中子的 $\hbar \omega_0$ 均为 $41A^{-1/3}$
### 658-673 注释-区分同位旋的谐振子势
### 674-693 计算能量单位 $\hbar\omega_0$ 
- ESCALE：$\hbar\omega_0 = 41A^{-1/3}$
> 并判断质量数是否正确，即 $A = N+Z$，若错误则输出ATTENTION
### 694-698 区分计算不同同位旋对应的 $\hbar\omega_{x,y,z}$
### 699-713 将 $\varepsilon_2$, $\varepsilon_4$, $\gamma$ 和 HOM相关计算结果数值输出到.log文件
### 714-722 🔄调用omxyz_tac子程序计算三轴形变表面形状相关参数
> 🔁 调用计算子程序 [[6-function omxyz_tac | subroutine omxyz_tac(ceps2,gam,omx,omy,omz)]] 返回OMX, OMY, OMZ (即 $\omega_x, \omega_y, \omega_z$)
### 723-732 将OMX, OMY, OMZ($\omega_x, \omega_y, \omega_z$)计算结果及其他相关数值输出到.log文件
### 733-743 计算球谐函数 $Y_{20}, Y_{22}, Y_{40}, Y_{42}, Y_{44}$ 数值
### 744-757 计算 mesh parameter dependent factors
### 758-982  [[7-计算形变单粒子矩阵元| 计算形变单粒子矩阵元]]
### 983-999 循环控制变量lamit判断与赋值
- 992 形变内循环返回点
### 1000-1116 [[10-IWO=2 费米能级计算| 自洽计算准粒子能级]]
### 1117-1118 若输入参数IWW=1,检查矩阵元&波函数等计算结果
- HN(N, I, K)：形变单粒子能级矩阵元
- QM0(N, I, K)：$K=0$ 的四极矩阵元
- QMK(N, I, K)：$\rm K\neq0$ 的四极矩阵元
- HEM(N, I, K)：十六极矩阵元
- RS(N, I, K)：自旋项矩阵元
- RM(N, I)：$\frac{1}{2}m\frac{\omega_y}{\omega_z}$  -> $m = \langle Nljm | j_z | Nljm \rangle$ 
### 1119-1131  若内循环变量选为 $\lambda$ 或 $\Delta$ ，则计算每次循环代入的 $\lambda$ 或 $\Delta$
> 若$\Delta=0$, 则采用单粒子计算（不进行准粒子变换） 
### 1132-1140 关于费米能级取值的注释
### 1141-3239 [[2-subroutine tac3d#推转参数循环 | 推转参数循环]]
### 3240 形变参数循环结束 [[2-subroutine tac3d#第二外循环 | return to second outer loop]] 

## 推转参数循环
### 1141-1142 推转项计算开始，初始化步长STEP为0
### 1143-1170 根据选定的内循环变量（ $\omega$ 或 $\theta$ 或 $\varphi$ ）计算当前循环代入的变量数值
### 1171-1174 计算 $\omega$ 在球坐标系下的分量
$$
\begin{align}
\omega_1 &= \omega \sin\theta\cos\varphi \\
\omega_2 &= \omega \sin\theta\sin\varphi \\
\omega_3 &= \omega \cos\theta
\end{align}
$$
### 1175-1195 若内循环变量不为形变参数（$\varepsilon_2, \varepsilon_4, \gamma$），则循环次数指标+1并打印分隔线
### 1196 推转内循环返回点
### 1197-1202 赋值费米能级
### 1203-1206 japlot变量赋值
### 1207-1219  根据步长为本次循环的 $\omega_1, \omega_2, \omega_3$ 赋值，并以循环序号为下标存入xom1(iout,iruncy), xom2(iout,iruncy), xom3(iout,iruncy) 数组
### 1220-1222 哈密顿量矩阵数组参数初始化
### 1223-1260 根据波函数输出选项和准粒子计算选项输出相关参数（形变，$\Delta， \lambda$，$\omega$，倾斜角）
### 1261-1263 <mark style="background: #FFB86CA6;">NPARP</mark>与<mark style="background: #FFB86CA6;">NPARM</mark>变量赋值
### 1264-2159  [[14-推转哈密顿量矩阵元| 计算推转哈密顿量矩阵元]]
### 2160-2174 对所有N壳的单粒子能级统一排序
### 2175-2396 组态
### 2397-2403 写入单粒子能级信息
- EGKS数组：以IRGL为序号存储单粒子能级
- EFcurr：当前计算下的费米能级
### 2404-2444 波函数输出注释
### 2445-2455 打印 $N_{low}$， $N_{up}$， 能级序号IRGL， $H_0-\lambda H_0$， 能量单位EUNIT，$\omega_x, \omega_y, \omega_z$  到 .rpa.wfc 文件
### 2456-2513 打印相关参数到 .rpa.wfc 文件
### 2514-2885 Random Phase Approximation
### 2886-2963 矩阵元对多粒子求和
### 2964-2977 打印内禀参数到 .spa 和 .origin.spa 文件中
### 2078-3001 计算并输出建议的/输入的对立强度 $G_{pair}$ 到 .log文件
### 3002-3030 根据输入参数为费米能级赋值
### 3031-3037 检查 $\langle N \rangle$ 与真实粒子数的差值（粒子数守恒约束）
### 3038-3131 $\lambda$ iteration  $\rightarrow$ lamit
- 3038-3069 lamit=0情况，根据 $\langle N \rangle - N_0$ 对 $\lambda$ 迭代赋值
- 3082-3131 lamit=1情况，二分法计算 $\lambda$ 和 $N$ 并输出到屏幕和.log文件
### 3132-3137 根据 $\sigma_z, \sigma_x$ 与 $H$ 的对易关系确定 $\sigma_z$ / $\sigma_x$ = $\pm 1$ 是好量子数
### 3138-3148 根据输入参数 IDIA 确定绝热近似相关计算方法
### 3148-3151 输出自洽计算给出的组态到 .log 文件
### 3152-3191 将计算结果输出到 .log 文件
- Ifrom & Ito：根据输入参数 INTPR 从第 Ifrom 打印到第 Ito 条能级对应的计算结果
### 3192-3226 将计算结果输出到 .lis  和 .out 文件
### 3227-3238 当 IWW=10 时将RJX，RJY，RJZ存入xI1，xI2，xI3数组
### 3239 推转内循环结束 [[2-subroutine tac3d#形变参数内循环| return to deformation cycle]]