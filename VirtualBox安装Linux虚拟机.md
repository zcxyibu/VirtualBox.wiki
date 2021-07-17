### 准备
1. 安装了图形化界面操作系统的服务器  
_图形界面安装命令：yum groupinstall "GNOME Desktop" "Graphical Administration Tools"_
2. 服务器的所有非系统磁盘做raid5
3. VirtualBox安装文件
### 安装Virtualbox
安装：`rpm -ivh VirtualBox-5.2-5.2.14_123301_el7-1.x86_64.rpm`  
查看是否安装：`rpm -qa | grep VirtualBox`  
安装完成后Applications->System Tools->Oracle VMVirtualBox  
![](https://github.com/zcxyibu/VirtualBox/blob/ce06f57abc97bbecf0d18b6557bcb12620cee3ad/images/1.png)
### 全局设定
打开VirtualBox软件，进入菜单：管理->全局设定  
![](https://github.com/zcxyibu/VirtualBox/blob/ce06f57abc97bbecf0d18b6557bcb12620cee3ad/images/2.png)  
/data01/目录为raid5磁盘挂载目录，安装时根据实际情况选择  
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/4.png)
### 创建虚拟机
1. 点击“新建”按钮，选择类型Linux，选择对应的版本，这里是Red Hat(64-bit)，也可以根据自己的的实际需求来选择。
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/5.png)