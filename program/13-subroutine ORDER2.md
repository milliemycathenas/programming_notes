### 3409-3411 subroutine ORDER2(E,IA,IDIM) 能量本征值排序 #order 
- E：原始本征能量数组（输入并传回）
- IAQN：原始N壳数排列数组（输入并传回）
- IRGL：本征能量个数（数组维数）
### 3412-3425 对能量数组和N壳数组排序
### 3426-3428 返回按照能量大小排序的能量数组和N壳数组 [[10-IWO=2 费米能级计算#1023-1024 🔁 调用 13-subroutine ORDER2 ORDER2(EN,IAQN,NUM) 子程序进行本征能量伴随N壳排序 | return to Fermi energy calculation]]
==作用是把所有N壳的单粒子能级放在一起排序，分壳对角化得到的本征能量已经是有序的了==