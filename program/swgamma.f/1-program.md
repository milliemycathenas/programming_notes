### 1-91 变量声明
### 92-422 获取输入参数并检查是否符合物理
- 290 🔁 调用子程序NAME(FILE_NAME)处理输入文件名
- 357 🔁 调用子程序REALDP(IZ,IN)检查质子数、中子数、x和y方向的格点数是否符合液滴模型
	- ILX：X-DIRECTION
	- ILY：Y-DIRECTION
	- IZZ：AVERAGE PROTON NUMBER FOR THE LDM MESH
	- INN：AVERAGE NEUTRON NUMBER FOR THE LDM MESH
- 359 🔁 若选择计算形变参数则调用子程序DEFDEF(LICZ,NET,BETA2,BETA4,GAMM)为每一个格点赋值形变参数
	- NET：标记形变参数来源（=0 -> 从输入文件中读取; =1/2 -> 格点计算）
- 363 🔁 若选择计算形变参数则调用子程序FINDEF(BETA2,GAMM,BB2,GG2)为二维格点计算形变参数
- 439 🔁 调用子程序 [[2-subroutine PARAM（621-657）| PARAM]] 计算相关参数
### 443 🔁 调用子程序[[4-subroutine ELMAT（2151-3061）| ELMAT]]计算Woods-Saxon势单粒子矩阵元
### 453 🔁 调用子程序SHAPE计算空间中不同 (x,y,z) 点的形变势场
### 457-467 打印截断能量和基矢维数信息
### 472-474 三轴形变单粒子能级计算结束