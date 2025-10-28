### 4150-4151 外部积分函数 function FVCON(X,Y)
### 4152-4154 FVCON积分函数变量声明
### 4155-4161 ANM变量公式数学运算
$$
\begin{aligned}
ANM &= 1-\varepsilon_2 \cos\gamma (3x^2-1) + \frac{\sqrt3}{4} \varepsilon_2 \sin\gamma (1-x^2)\cos(2y) \\
 &+ \frac{1}{4}\varepsilon_4\cdot\frac{1}{6}(5\cos^2\gamma+1)\cdot(35x^4-30x^2+3) \\
 &+ \frac{5}{\sqrt{10}} \varepsilon_4 \cdot (\frac{\sqrt{30}}{12}\sin(2\gamma))\cdot (7x^2-1)(1-x^2)\cos(2y) \\
 &+ \frac{35}{2\sqrt{70}} \varepsilon_4 \cdot (\frac{\sqrt{70}}{12}\sin{\gamma^2})\cdot(1-x^2)^2 \cos(4y) 
 \end{aligned}
 $$
### 4162-4164 FVCON积分函数数学运算
$$
FVCON = \frac{1}{4\pi \sqrt{1+\frac{1}{3}\varepsilon_2\cos\gamma + \frac{\sqrt3}{4}\varepsilon_2\sin\gamma}} (1+\frac{1}{3}\varepsilon_2\cos\gamma -\frac{\sqrt3}{4}\varepsilon_4\sin\gamma) \frac{1-\frac{2}{3}\varepsilon_2\cos\gamma}{(ANM)^{3/2}}
$$
### 4165-4167 返回被积函数FVCON [[4-function BVCON | return to BVCON]] 