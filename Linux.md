> ### apt-get & yum

一般来说著名的linux系统基本上分两大类：

1.RedHat系列：Redhat、Centos、Fedora等

2.Debian系列：Debian、Ubuntu等

RedHat 系列 
* 1 常见的安装包格式 rpm包,安装rpm包的命令是“rpm -参数” 
* 2 包管理工具 **yum**
* 3 支持tar包

Debian系列 
* 1 常见的安装包格式 deb包,安装deb包的命令是“dpkg -参数” 
* 2 包管理工具 **apt-get** 
* 3 支持tar包
> ### VIM 
多窗口操作
*  **横向**切割窗口
* :sp+窗口名
*  **纵向**切割窗口
* :vsp+窗口名
***  
copy all -> ggyG  

del all -> dG

undo -> u  

redo -> <C-r>  

copy -> yy  

paste -> p   

save&quit -> ZZ  

insert at _Next Row_ -> o   

to N row -> :n like :137  

to first row -> gg  

to final row -> G  

to next {[()]} -> %  

to next or previous Same Word -> * #  

L -> h up -> j down -> k R -> l

comment注释 mutil row -> C-v , going down , I// [esc][esc]  
![](http://yannesposito.com/Scratch/img/blog/Learn-Vim-Progressively/rectangular-blocks.gif)
  
auto TAB -> C-p  
![autoTAB](http://yannesposito.com/Scratch/img/blog/Learn-Vim-Progressively/completion.gif)

***
*  **vi与shell切换**  
* **:r !**_command_  可以把shell输出的执行后的命令输出在文件中（_你右边可以打开一个文件专门用来记录log_）
* :shell 可以在不关闭vi的情况下切换到shell命令行
*  exit 从shell回到vi
* ：vi + 文件名 打开文件
***
*  显示行号
*  set nu
***
*  切换窗口
*  ctrl + ww
***
*  调整横向大小
*  :vertical res + num 
***
*  关闭窗口
*  ：q
***
*  保存
*  ：w
***
*  浏览当前文件目录下的文件 可选择切换
* ：Ex

> ## ssh云服务器相关  

`netstat -a -n`  
-a 显示状态  
-n 显示端口号  
  
打开telnet客户端 检测端口状态
控制面板-->程序和功能-->打开或关闭windows 功能-->telnet 客户端
