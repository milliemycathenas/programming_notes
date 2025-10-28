
## Installation
官方源码下载地址：
https://github.com/openpbs/openpbs/releases
下载后在适当位置解压并进入openpbs文件夹。
严格按照INSTALL文件执行，关键步骤如下：

1. 安装所有依赖项，执行安装命令（已安装的会自动跳过）：
```bash
sudo apt-get install gcc make libtool libhwloc-dev libx11-dev \
libxt-dev libedit-dev libical-dev ncurses-dev perl \
postgresql-server-dev-all postgresql-contrib python3-dev \
tcl-dev tk-dev swig \
libexpat-dev libssl-dev libxext-dev libxft-dev autoconf \
automake g++
sudo apt-get install expat libedit2 postgresql python3 postgresql-contrib sendmail-bin \
sudo apt-get tcl tk libical1a  
#libical1a包的名称在不同Debian版本下有差异，如果安装失败（提示找不到libical1a包）可以尝试改成libical2或libical3（参见INSTALL文件）
```

2. 生成配置文件
```bash
./autogen.sh 
```

如果不是第一次生成，也可以运行：
```bash
autoreconf -fi
```

2. 构建环境配置
```bash
./configure --prefix=/opt/pbs
#/opt/pbs即为安装到/opt/pbs文件夹中，可以修改但不建议修改，可能会出现路径错误问题
```
此时已经根据写好的Makefile.am文件生成所有Makefile文件。

3. 编译
```bash
make
```

4. 安装
```bash
sudo make install
```

5. 生成配置、环境等必要文件（==不可跳过==）
```bash
sudo /opt/pbs/libexec/pbs_postinstall
#如果上一步--prefix=/opt/pbs改位置了，这里和以后所有命令都要相应修改路径
```

6. 修改配置文件
```bash
#首先查看主机名
hostname
#会返回debian等主机名
sudo vi /etc/pbs.conf
#配置信息应写为
PBS_EXEC=/opt/pbs  #注意路径有没有修改
PBS_SERVER=debian  #与前面返回的主机名一致
PBS_HOME=/var/spool/pbs 
PBS_START_SERVER=1
PBS_START_SCHED=1
PBS_START_COMM=1
PBS_START_MOM=1  #第一次配置可能需要从'=0'改成'=1'
PBS_CORE_LIMIT=unlimited
PBS_SCP=/usr/bin/scp
```

7. 为命令赋权限
```bash
sudo chmod 4755 /opt/pbs/sbin/pbs_iff /opt/pbs/sbin/pbs_rcp
```

8. 开启pbs服务
```bash
sudo /etc/init.d/pbs start
```

正常情况下，此时openpbs应该已经在运行，检查是否配置成功：
```bash
#查看任务列表
qstat -B
#应该返回
Server             Max   Tot   Que   Run   Hld   Wat   Trn   Ext Status
---------------- ----- ----- ----- ----- ----- ----- ----- ----- -------
host1                0     0     0     0     0     0     0     0 Active
```

## Troubleshooting
以下操作==不需要按顺序执行==

检查pbs服务运行状态：
```bash
sudo systemctl status pbs
#正常返回
● pbs.service - Portable Batch System
     Loaded: loaded (/opt/pbs/libexec/pbs_init.d; enabled; vendor preset: enabl>
     Active: active (running) since Tue 2025-05-20 19:39:37 CST; 1 day 19h ago
       Docs: man:pbs(8)
      Tasks: 16
     Memory: 10.9M
     CGroup: /system.slice/pbs.service
             ├─685848 /opt/pbs/sbin/pbs_comm
             ├─685863 /opt/pbs/sbin/pbs_mom
             └─685920 /opt/pbs/sbin/pbs_sched
```

### 监听端口错误
如果显示'Active: active (running)'但无法连接pbs server，即无法运行pbsnodes或pstat等命令，例如
```bash
#查看节点数
pbsnodes -a
#返回
Connection refused
pbsnodes: cannot connect to server macaliena, error=15010
```

说明没有在监听正确的端口，首先查看哪些pbs相关程序被启动：
```bash
#查看相关程序
ps aux | grep pbs_
#正常返回
root      685848  0.0  0.0 344356  3696 ?        Ssl  May20   0:02 /opt/pbs/sbin/pbs_comm
root      685863  0.0  0.0 112268  7904 ?        Ssl  May20   0:06 /opt/pbs/sbin/pbs_mom
root      685920  0.0  0.0  79312  7984 ?        Ssl  May20   0:00 /opt/pbs/sbin/pbs_sched
root      689760  0.0  0.0  28996  4160 ?        Ss   May20   0:14 /opt/pbs/sbin/pbs_ds_monitor monitor
postgres  689814  0.0  0.1 223804 19556 ?        Ss   May20   0:00 postgres: postgres pbs_datastore 127.0.0.1(52688) idle
root      689815  0.0  0.0 163368 15604 ?        Ssl  May20   0:06 /opt/pbs/sbin/pbs_server.bin -t create
mainland  829972  0.0  0.0  12124   724 pts/0    S+   14:53   0:00 grep --color=auto pbs_
#pbs_comm, pbs_mom, pbs_sched, pbs_ds_monitor, pbs_datastore, pbs_server.bin都必须已经在进程中
```

如果'pbs_server.bin'不在运行，尝试
```bash
sudo /opt/pbs/sbin/pbs_server -t create #初始化节点信息
```

重启pbs服务
```bash
sudo systemctl restart pbs
```

### 网络配置问题
如果重启超时，即报错
```bash
pbs.service: start operation timed out. Terminating
#或查看pbs运行状态
sudo systemctl status pbs
#返回
...
	Active: activating (start) ...
...
```

则查看报错日志：
```bash
#查看pbs_server启动的报错信息
sudo tail -n 50 /var/spool/pbs/server_logs/$(date +%Y%m%d)
#查看pbs_mom启动的报错信息
sudo tail -n 50 /var/spool/pbs/mom_logs/$(date +%Y%m%d)
#查看其他程序对应的报错信息替换'mom_logs'为'*_log'即可
```

如果在报错日志中看到：
```bash
could not find any usable IP address for host debian.lxl
```
则可能是网络配置问题，需要修改网络配置文件：
```bash
sudo vi /etc/hosts
#确保前两行中有
127.0.0.1 debian #保证IP映射正确
```

如果以上修改方法均无效，则考虑重新安装。

## Reinstall
最新版本是openpbs-23.06.06，在ubuntu20.04上测试通过，如果在Debian上安装时出现问题，可以首先尝试重新安装旧版本。下载地址同样是：
https://github.com/openpbs/openpbs/releases
安装旧版本前要尽量保证pbs相关文件及配置已经清除干净：
```bash
sudo pkill -9 pbs_  #停止所有与pbs相关的进程
cd ~/software/openpbs-master  #进入openpbs源码文件夹
make uninstall  #自动卸载

#清理相关文件
sudo rm -rf /opt/pbs
sudo rm -rf /var/spool/pbs
sudo rm -rf /etc/pbs*
sudo rm -rf /var/log/pbs*
sudo rm -rf /usr/local/pbs*

#清理可能残留的服务
sudo rm -f /etc/systemd/system/pbs*.service
sudo systemctl daemon-reload  #刷新
```
清理过后可重新安装。
注意==PBS Pro和OpenPBS有较大区别，要下载OpenPBS的源码包==。

## pbs运行脚本
在 \*.pbs 脚本文件中需要添加部分命令、链接库的路径，例如'mpirun'命令和'libmkl_intel_lp64.so.2'动态库：
```bash
#首先找到命令或库的正确位置
which mpirun
#例如返回的位置是
/home/mainland/anaconda3/bin/mpirun
#则添加（写法不唯一）
export PATH=/home/mainland/anaconda3/bin/mpirun:$PATH
#同理寻找动态库位置
sudo find / -name libmkl_intel_lp64.so* 
#'/'为'在根目录中查找'，如果知道大概位置则可以先手动找一下，一般在类似 '/intel/oneapi/mkl/2024.0/lib' 的文件夹中可以找到
#添加路径
export LD_LIBRARY_PATH=/opt/intel/mkl/lib/intel64:$LD_LIBRARY_PATH
```

注意，==即使手动运行能够计算，在pbs脚本中也可能找不到==，保险的办法是查看错误日志，即每次执行 'qsub test.pbs' 时输出的 '.err' 文件（文件名可能根据脚本中的命名规则有所不同），其中会说明无法运算的原因。

## compilation issue
在ubuntu 20.04下测试安装时遇到过缺少链接库的问题，需要手动在相应的 'Makefile.am' 中添加，例如：
```bash
#执行make命令时报错
/bin/ld: pbs_server_bin-svr_jobfunc.o: undefined reference to symbol 'floor@@GLIBC_2.2.5' /bin/ld: /lib/x86_64-linux-gnu/libm.so.6: error adding symbols: DSO missing from command line collect2: error: ld returned 1 exit status 
make[2]: *** [Makefile:806: pbs_server.bin] Error 1 
make[2]: Leaving directory '/home/mainland/openpbs-master/src/server' make[1]: *** [Makefile:516: all-recursive] Error 1 
make[1]: Leaving directory '/home/mainland/openpbs-master/src' 
make: *** [Makefile:552: all-recursive] Error 1
```

Makefile:806: pbs_server.bin 说明在/src/server文件夹中的Makefile.am中缺少 'floor@@GLIBC_2.2.5'，添加方法;
```bash
cd ~/software/openpbs-master/src/server
sudo vi Makefile.am
#在最后添加
LIBS += -lm
#清理之前的编译信息
make clean
#重新编译
make
```