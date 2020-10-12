**q 退出**

**文件管理**

* ls 显示文件或者目录 list show

   * ls-a 列出当前目录下所有文件及目录，包括隐藏（all）

   * ls-l 显示文件详细信息（list） 

   * ls *[0-9]*:显示包含数字的文件名和目录名

**文件显示**

* cat  filename 一次性从上到下显示文件内容，适用于内容较少的情况
* more 一页一页方便阅读 空格下一页 b（back）上一页

**切换目录 cd change dictionary**

cd 进入个人主目录

cd/home:进入home目录  cd.user/bin 绝对路径

cd..：返回上一级目录

cd../.. 返回上两级目录

cd-返回上次所在的目录

* pwd：显示当前工作路径 绝对路径

创建目录 mkdir  目录名称

递归创建目录  mkdir a/b/c-p 

touch  创建空文件

拷贝命令 cp ./c/test . 当前目录下的c目录里面 拷贝到当前路径

cp-a /home/10691193/test . 拷贝目录

mv：移动文件/重命名

rm:删除文件/目录

ln:建立一个链接 

**find**
* find -name "test"//查找文件名称包含test的文件
* find . -name "*.c"//将目前目录及其子目录下所有延伸档名是 c 的文件列出来。
* 查找包含某个字符串的文件   find . | xargs grep string #  管道命令符是把上一部的结果传递给下一步来处理。find .得到的结果是一串文件名集合，如果直接传递给grep的话，grep会把这些文件名看作一些无意义的字符串来处理。但是传递给xargs，他会把他当作一个有意义的文件来处理。

**tar**：压缩、解压文件

**实时查看日志文件的前后几行**

tail -n 1000:显示后1000行

tail -n +1000：从1000行开始显示

head -n 1000:显示前面1000行

grep 在文本文件中查找某个字符串  统计某个字符串出现的次数

grep-n:显示在第几行

grep-in：不区分大小写

**端口占用情况**
* lsof(list open file):列出当前系统打开文件的工具
  * lsof -i:8000//查看服务器端口8000的占用情况
  * [root@localhost ~]# lsof -i:需要root权限

* netstat-tunlp:显示tcp/udp端口占用情况
   * t:tcp  
   * u:udp  
   * n：拒绝显示别名，能显示数字的全部转化为数字 
   * l:仅列出listen的服务状态 
   * p:显示建立相关连接的程序名
   * netstat-ntlp:查找当前tcp端口
   * netstat-ntulp | grep 80 :查找所有80端口的使用情况

**查看进程**
* ps-elf：查看进程的静态统计信息

* kill 杀死进程
   * 在查到端口占用的进程后，如果要杀掉对应的进程可以使用kill命令
   * kill-9 PID  kill-9 26993(刚刚查到的进程的PID)

awk 把文件逐行读入，以空格为默认分隔符进行切片，切开的部分再做其他处理

sed(stream editor 流编辑器) 以行为单位进行处理，替换/更新/删除文件里面的内容

man 命令：查看命令的介绍

top 实时显示进程的动态 

查看网络连接状态 netstat-an

查看主机名 hostname

查看内存 free-g 按照G的大小显示内存大小

查看文件系统中各个硬盘的大小 df

文本处理

vi/vim 创建一个文件并且对他的内容进行编辑

|：管道符号

echo:输出文件到屏幕

>:输出重定向

查看系统进程 ps-aux  

**LINUX查看端口占用情况**
* lsof(list open file):列出当前系统打开文件的工具
  * 
kill 杀死进程

查看开了哪些端口 netstat-lnp

查看网络连接状态 netstat-an

查看主机名 hostname

查看内存 free-g 按照G的大小显示内存大小

查看文件系统中各个硬盘的大小 df

awk 把文件逐行读入，以空格为默认分隔符进行切片，切开的部分再做其他处理

sed(stream editor 流编辑器) 以行为单位进行处理，替换/更新/删除文件里面的内容

man 命令：查看命令的介绍

top 实时显示进程的动态 
