### 4864-4892
chebyshev谱方法，类似有限差分方法，但采样点不是均匀的网格点而是[[16-subroutine CHEV#^ChebyshevPoint| chebyshev点]]， 结合拉格朗日插值等插值方法求解矩阵的导数。
- 4881 🔁 调用子程序 [[21-subroutine HTRIDI| HTRID(N,N,AR,EW,WRK,TAU)]]
- 4882 🔁 调用子程序 [[18-subroutine TQL2 | TQL2(N,N,EW,WRK,EVR,IER)]]
- 4883 🔁 调用子程序 [[19-subroutine HTRIB | HTRIB(N,N,AR,TAU,N,EVR,EVI)]]
-> 矩阵对角化
- ==chebyshev点==：将圆心在原点的圆周分为N等分，切分点在x轴上的投影即为chebyshev采样点 $x_j = \cos(j\pi / N)$ #chebyshev ^ChebyshevPoint
### [[15-添加推转项#1448-1515 🔄 将 $H_c$ 矩阵对角化，在形变单粒子能级上减去 $ sigma_z$ 或 $ sigma_x$ 项| return to rotation matrix calculation]]
