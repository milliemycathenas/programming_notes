### 3940-3941 subroutine HORME(NNP,LLP,LAMP,NN,LL,LAM,T,ME) 计算 harmonic oscillator R matrix elements
通过厄米多项式径向积分得到$\langle Nl'j'm' | R_{nl} | Nljm \rangle$矩阵元

### 3942-3944 变量声明
### 3945-3951 传递参数赋值
### 3952-4046 🔁 调用 [[2-subroutine tac3d#342-365 根据递推公式计算 $ Gamma$ 函数，存入GM(I)数组| $\Gamma$函数]] 具体数值计算矩阵元 
### 4047-4048 返回HORME矩阵元数值