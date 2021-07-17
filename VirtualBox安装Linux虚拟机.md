### 准备
1. 安装了图形化界面操作系统的服务器  
_图形界面安装命令：yum groupinstall "GNOME Desktop" "Graphical Administration Tools"_
2. 服务器的所有非系统磁盘做raid5
3. VirtualBox安装文件
### 安装Virtualbox
安装：`rpm -ivh VirtualBox-5.2-5.2.14_123301_el7-1.x86_64.rpm` (https://www.virtualbox.org/wiki/Linux_Downloads)  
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
2. 根据实际需求选择内存  
_内存大小计算公式为：（物理机总内存 - 物理机运行所需内存（这里保留了16G）） / 需要虚拟出的服务器台数，即 (256 - 16) / 4 = 60 * 1024 = 61440 MB_  
3. 选择“现在创建虚拟硬盘->创建->现在创建虚拟硬盘\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/6.png)
4. 选择虚拟硬盘文件类型。这里选择“VDI”\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/7.png)
5. 存储在物理硬盘上，这里选择“固定大小”\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/8.png)
6. 选择文件位置，位置根据自己的实际需求来填写（大小也可以动态分配）\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/9.png)
7. 完成
### 相关设置
**主板**\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/11.png)  
**处理器**\
查看物理机CPU核数命令：`cat /proc/cpuinfo | grep processor | wc -l`\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/12.png) 
点击右边的光盘图标，选择之前下载好的CentOS-7系统镜像\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/14.png)  
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/15.png)  
**网络**\
选择桥接模式，选择桥接的网卡，等装好虚拟机系统后，在虚拟机内部设置分配的ip即可。\
注：_如果要开启多个网卡，第一个网卡必须与物理机对应_\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/16.png)  
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/17.png)
### 虚拟机系统安装
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/19.png)
### 复制虚机
在需要复制的虚拟机上右键选择复制\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/21.png)  
完全复制\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/22.png)
### 创建数据盘
点击存储，选择控制器：SATA，点击添加虚拟硬盘按钮\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/23.png)  
创建新的虚拟盘->VHD->固定大小\
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/24.png) 
![](https://github.com/zcxyibu/VirtualBox/blob/1cfb9a53ba135a320e7a179f5726bd85b2b3c46a/images/25.png) 