### vmware安装centos
1. [下载](https://www.centos.org/download/)
    - 最小安装，需要设置网卡，安装过程不累赘，网卡最好设置NAT的

1. 修改主机名  
    ```
    hostname <hostname>                        #临时修改
    hostnamectl set-hostname <hostname>        #永久修改
    ```

1. 修改用户所在组
    ```
    usermod  -g  组名  用户名                               #是修改用户的所在组，是覆盖性的
    usermod -G 组名，组名，组名.....+空格+用户名               #添加多个组
    ```

1. 编辑网络

    ```
    # vi /etc/sysconfig/network-scripts/ifcfg-eth0
    DEVICE=eth0
    BOOTPROTO=static
    ONBOOT=yes
    TYPE=Ethernet
    NM_CONTROLLED=yes
    IPADDR=192.168.192.66
    NETMASK=255.255.255.0
    GATEWAY=192.168.192.2
    DNS1=114.114.114.114
    DNS2=8.8.8.8
    NETWORKING=yes
    ```

1. 强迫症选项

    [网卡名字修改](http://www.linuxidc.com/Linux/2015-09/123396.htm)

1. 文本编辑器安装

    ```
    # Atom by github
    sudo add-apt-repository ppa:webupd8team/atom
    sudo apt-get update
    sudo apt-get install atom
    ```

    ```
    # sublime text 3
    sudo add-apt-repository ppa:webupd8team/sublime-text-3
    sudo apt-get update
    sudo apt-get install sublime-text-installer
    # 无法输入中文解决方案
        git clone https://github.com/lyfeyaj/sublime-text-imfix.git
        cd ~/sublime-text-imfix
        sudo cp ./lib/libsublime-imfix.so /opt/sublime_text/
        sudo cp ./src/subl /usr/bin/
        输入：LD_PRELOAD=./libsublime-imfix.so subl，应该就可以输入中文了，还是太麻烦了，换成脚本，按下面方法创建桌面图标

        #!/bin/bash
        LD_PRELOAD=/opt/sublime_text/libsublime-imfix.so subl
    ```

1. 桌面图标

    ```
    #复制已有应用的图标
    ll /usr/share/applications/*.desktop
    cp /usr/share/applications/firefox.desktop ~/Desktop

    #自定义图标
    vi ~/Desktop/xxx
        [Desktop Entry]
        Name=Robomongo
        Icon=/opt/sublime_text/Icon/48x48/sublime-text.png
        Exec=/home/zcw/shell/sublime_start.sh
        StartupNotify=true
        Terminal=false
        Type=Application
    ```

1. 开机自启

    ubuntu开机会自动执行/etc/rc.local中的脚本

1. lubuntu搜狗黑框处理
    sudo apt-get install xcompmgr
    [参考](http://forum.ubuntu.org.cn/viewtopic.php?f=39&p=3107230)

1. hyper-v安装ubuntu，分辨率设置

    ```
    vi /etc/default/grub
    找到包含"GRUB_CMDLINE_LINUX_DEFAULT"的一行
    改为GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:1366x768"
    sudo update-grub
    reboot
    ```