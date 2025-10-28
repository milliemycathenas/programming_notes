### 3481-3482 subroutine omxyz_tac(epsin,gamin,omx,omy,omz)
- eps'in：输入量 $\varepsilon_2$
- gam'in：输入量 $\gamma$
- omx, omy, omz：返回值，
### 3483-3497 计算表面形状
- $\gamma \rightarrow (\gamma + 120\degree) \cdot \frac{\pi}{180\degree} \rightarrow -(\gamma + 120\degree) \cdot \frac{\pi}{180\degree}$ 
- OMX：$\omega_x$ = $1-\frac{2}{3}\varepsilon_2 \cos(\gamma + \frac{2}{3}\pi)$
- OMY：$\omega_y$ = $1-\frac{2}{3}\varepsilon_2 \cos(\gamma - \frac{2}{3}\pi)$
- OMZ：$\omega_z$ = $1-\frac{2}{3}\varepsilon_2 \cos\gamma$
==这里的频率是谐振子势$\frac{1}{2}(m_x\omega_x^2+m_y\omega_y^2+m_z\omega_z^2)$的频率，不是推转频率==
### 3498-3500 返回计算结果OMX，OMY，OMZ [[2-subroutine tac3d#714-722 🔄 调用omxyz_tac子程序计算三轴形变表面形状相关参数| return to tac3d]]
