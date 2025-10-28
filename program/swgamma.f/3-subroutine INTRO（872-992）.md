### 872 声明子程序 INTRO
### 873-892 INTRO子程序变量声明
### 892-898 INTRO子程序注释
> ==INTRO子程序计算Woods-Saxon势场所需的所有辅助参数==
### 899-905 常数物理量赋值
- AMP=AMB=938.2592：质子质量 $\mu_p$
- AMN=AMA=939.5572：中子质量 $\mu_n$
- HBARC=HBA=197.32891：约化普朗克常数 $\hbar$
- EMC2=AMP/AMN：静止质量 $E=mc^2$, IPROT=1->质子 && IPROT=0->中子
### 906-907 🔁 调用子程序 CHOOSE(BETA2,GAMA,BETX2,GAMX,IVARG)通过形变参数数值区分长椭/扁椭及转轴关于坐标系的方向，并将 $\gamma$  转换为弧度制
### 908-909 🔁 调用子程序 PARALF(BETX2,BETA4,GAMX,A20,A22,A40,A42,A44,IZNAK) 进行形变参数数学运算
- SG = $\sin\gamma$
- CG = $\cos\gamma$
- SQ2 = $\sqrt2$
- A20 = $\varepsilon_2 \cos\gamma$
- A22 = $\frac{1}{\sqrt2} \varepsilon_2 \sin\gamma$
- SQ35 = $\frac{\sqrt{35}}{6\sqrt2}$
- SQ15 = $\frac{\sqrt{15}}{6\sqrt2}$
- SG2 = $\sin^2\gamma$
- CG2 = $\cos^2\gamma$
- S2G = $2\sin\gamma\cos\gamma$
- C2G = $2\cos^2\gamma - 1$
- A40, A42, A44 计算公式根据参数 IZNAK（=0/1/2）决定
### 910 🔁 调用子程序 STALE
- /DEF/：AL(1)=A20, AL(2)=A22, AL(3)=A40, AL(4)=A42, AL(5)=A44
- A1 = $\frac{1}{4}\sqrt{\frac{5}{\pi}}\ a_{20}$
- A2 = $\frac{1}{2} \sqrt{\frac{15}{2\pi}}\ a_{22}$
- A3 = $\frac{3}{16\sqrt{\pi}}\ a_{40}$
- A4 = $\frac{3}{4} \sqrt{\frac{5}{2\pi}}\ a_{42}$
- A5 = $\frac{3}{8}\sqrt{\frac{35}{2\pi}}\ a_{44}$
- 逐项为 C、CT、CF、CFT 数组进行数学赋值
	- C(1)：$C_1 = 1 + \frac{9}{16\sqrt{\pi}}a_{40} - \frac{3}{8}\sqrt{\frac{35}{2\pi}}a_{44} - \frac{1}{4}\sqrt{\frac{5}{\pi}}a_{20}$
	- C(2)：$C_2 = \frac{1}{2} \sqrt{\frac{15}{2\pi}}a_{22} - \frac{3}{4}\sqrt{\frac{5}{4\pi}}a_{42}$
	- C(3)：$C_3 = \frac{3}{4}\sqrt{\frac{35}{2\pi}}a_{44}$
	- C(4)：$C_4 = \frac{3}{4} \sqrt{\frac{5}{\pi}}a_{20} - \frac{90}{16\sqrt{\pi}}a_{22} + \frac{3}{4}\sqrt{\frac{35}{2\pi}}a_{44}$ 
	- C(5)：$C_5 = 6\sqrt{\frac{5}{2\pi}}a_{42} - \frac{1}{2}\sqrt{\frac{15}{2\pi}}a_{22}$
	- C(6)：$C_6 = -\frac{3}{2}\sqrt{\frac{35}{2\pi}}a_{44}$
	- C(7)：$C_7 = \frac{3 \times 35}{16\sqrt{\pi}}a_{40} - \frac{3}{8}\sqrt{\frac{35}{2\pi}}a_{44}$
	- C(8)：$C_8 = -\frac{21}{4}\sqrt{\frac{5}{2\pi}}a_{42}$
	- C(9)：$C_9 = \frac{3}{4}\sqrt{\frac{35}{2\pi}}a_{44}$
### 911-913 UAVG变量初始化 -> UAVG=0.
### 914 🔁 调用子程序 CVOLUM(A20,A22,A40,A42,A44,CMALE)结合CG系数具体数值计算体积守恒系数 
$$
\begin{align}
C_{volume} &= (\frac{4\pi}{XI})^{1/3} \\
XI &= 4\pi + 3\sqrt5 \big( \frac{a_{20}^2 + 2a_{22}^2}{\sqrt5} \big) + 9\big( \frac{a_{40}^2 + 2a_{42}^2 + 2a_{44}^2}{3} \big) + \\
&+ \frac{1}{\sqrt{4\pi}} \big[ 5C222 \cdot AL222 + 15C224 \cdot AL224 + 27c442 \cdot AL442 + 9C444 \cdot AL444  \big]
\end{align}
$$
### 915-917 将CVOLUM子程序计算结果CMALE由双精度转换为单精度实型
### 918-919 若变量ILPUNH为偶数则ILPUNH=ILPUNH+1
- ILPUNH=28（line 106）
### 920 🔁 调用子程序 ZER(U1,U2) 计算 U1、U2数值
$$
\begin{align}
U1 &= -(1 + \sqrt{\frac{5\pi}{4}}a_{20} + 3\sqrt{\frac{\pi}{4}}a_{40}) \\
U2 &= (1 + \sqrt{\frac{5\pi}{4}}a_{20} + 3\sqrt{\frac{\pi}{4}}a_{40}) 
\end{align}
$$
### 921-924 将U1、U2单精度实型化赋值给UA、UB
### 925 🔁 调用子程序 LAT 计算 $\theta = 0\degree \sim 90\degree$ 每一个 $\theta$  对应的三角函数值存入数组
- COTA(I) = $\cos\theta$
- SITA(I) = $\sin\theta$
- COTA2(I) = $\cos^2\theta$
- COT2A(I) = $2\cos\theta -1$
### 926-934 能量单位参数赋值
- GAMM：弧度制 $\gamma$
- FACC：能量单位系数
- HOM0：$\hbar\omega_o = 41A^{-1/3}$ -> $FACC \cdot 41A^{-1/3}$
- C：$FACC \cdot 41A^{-1/3}$
- HOM00：双精度实型的HOM0
### 935 🔁 调用子程序 HMZ(HOM00,HOMZZ,HOMPRR) 对RSUR函数高斯-拉盖尔格点积分，计算HOMZZ和HOMPRR
- XFI、XTE为采样点，WFI、WTE为权重
- RSUR函数 ($R_{surface}$)
$$
\begin{align}
&f(x) = \frac{1}{4}(x+1)^2 \\ \\
&g(y) = \cos\big[ (1+y_i)\frac{\pi}{2} \big] \\ \\
&R = RSUR(x,y) = C_1 + C_2y + C_3y^2 + C_4x + C_5xy + C_6xy^2 + C_7x^2 + C_8x^2y + C_9x^2y^2 \\ \\
&R02 = \sum_j\sum_i w_iw_j R^5 \rightarrow \int_0^{\infty}\int_0^{\infty}e^{-x} F(x)\\
&Z2 = \sum_j\sum_i w_iw_j xR^5 \rightarrow \int_0^{\infty}\int_0^{\infty}e^{-x} xF(x) \\ \\
&HOMPR  = \big( \sqrt{\frac{R02-Z2}{2Z2}} \big)^{-1/3} \hbar\omega_0 \\ \\
&HOMZ  = \big( \sqrt{\frac{R02-Z2}{2Z2}} \big)^{2/3} \hbar\omega_0 \\
\end{align}
$$
### 936-943 将HOMZZ和HOMPRR转为双精度赋值给HOMZZ和HOMPRR
- 若 (HOMPRR-HOMZZ) 的绝对值小于0.1，则HOMPRR=1.025\*HOMPRR
### 944 🔁 若计算质子则调用子程序 BEGIN(RMIN,RMAX,ALM,BLM,CMALE) 进行球谐函数二重数值积分
- 🔁 调用球谐函数 YLM(X,Y,YL)
### 945-952 计算Woods-Saxon势参数
- VEF：$V_{eff} = \kappa V_{so}$
- R：电荷半径$r_{0c}$
- CSTR：$CMALE \cdot r_{0c}$
- R0CCCC：双精度电荷半径
- AZCCCC：双精度质子数
### 953-990 打印所有参数
### 991-992 辅助参数INTRO计算结束 [[2-subroutine PARAM（621-657）#648 🔁 调用子程序 7-subroutine INTRO（872-992） INTRO| return to INTRO]] 