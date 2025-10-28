### 3531 SYSTEM(X0,Y0,FF,GG,FN,IFG,EPSX,EPSY,EPSF,EPSG,ITER,IER)子程序开始，牛顿迭代法计算非线性方程
### 3532-3564 变量声明及注释
### 3565-3578 🔄 调用外部函数计算导数
-  🔁 X0，Y0从初始值开始以1.0001倍逐次循环增大，调用外部函数FN(X0,Y0,DFDX,DFDY,DGDX,DGDY,F,G) <- 原型为子程序MINIM(T,F,DFTDT,DFTDF,DFFDT,DFFDF,FT,FF) 计算
$$
DET = \frac{df}{dx}\frac{dg}{dy} - \frac{df}{dy}\frac{dg}{dx}
$$
### 3579-3590
- 当 DET 绝对值小于0.01时，
$$
\begin{align}
\Delta x = \frac{A \cdot \frac{dg}{dy} - B \cdot \frac{df}{dy}}{DET} \\ \\
\Delta y = \frac{b \cdot \frac{df}{dx} - A \cdot \frac{dg}{dx}}{DET}
\end{align}
$$
### 3591-3613 迭代精度选项控制
### 3614-3615 SYSTEM子程序计算完成 [[5-subroutine DISTAN（1578-1715）| return to DISTAN]]
