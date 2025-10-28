### 3869-3872 计算CG系数function CLEBI(I1,I2,I3,N1,N2,N3)
### 3873-3936 CG系数计算公式
$$
\begin{align}
C_{j_1m_1j_2m_2}^{j_3m_3} = &\delta_{m_3,m_1+m_2} \big[ (2j_3+2)\frac{(j_1+j_2-j_3)!(j_2+j_3-j_1)!(j_3+j_1-j_2)!}{(j_1+j_2+j_3+1)!} \\
&\times (j_1-m_1)!(j_1+m_1)!(j_2-m_2)!(j_2+m_2)!(j_3-m_3)!(j_3+m_3)!\big]^{1/2} \\
&\times \sum_{\nu=0} (-1)^{\nu} \big[ \nu!(j_1+j_2-j_3-\nu)!(j_1-m_1-\nu)!(j_2+m_2-\nu)! \\
&\times (j_3-j_2+m_1+\nu)!(j_3-j_1-m_2+\nu)! \big]^{-1}
\end{align}
$$
### 3937-3939 返回CG系数计算结果CLEBI