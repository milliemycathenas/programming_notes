### 4049 subroutine OMO2(OMOM, EPS, GAMrad, EPS4)
### 4050-4058 OMO2子程序变量声明
- EPS, GAMrad, EPS4：形变参数输入值
- OMOM：返回值
### 4059-4078 高斯-勒让德积分方法-结点具体取值和权重（11个点）
### 4079-4089 |$\varepsilon_4$| < 1.d-4 时计算OMOM
> OMOM=$(1+\frac{1}{3}\varepsilon_2 \cos\gamma + \frac{\sqrt3}{4}\varepsilon_2 \sin\gamma)(1-\frac{2}{3}\varepsilon_2)^{-1/3}$ 
### 4090-4108 🔄 |$\varepsilon_4$| >= 1.d-4 时调用BVCON函数计算OMOM（收敛迭代计算）
> 🔁 调用积分公式[[4-function BVCON | function BVCON(FVCON,XA,XB,YA,YB,NX,NY,X,WX,Y,WY,IX,IY)]]
### 4109-4112 返回计算结果OMOM [[2-subroutine tac3d#620-627 🔄 调用OMO2子程序计算并返回HOM ==体积守恒== | return to tac3d]]
