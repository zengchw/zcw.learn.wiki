# vmware安装centos

    1. [下载](https://www.centos.org/download/)
         - 最小安装，需要设置网卡，安装过程不累赘，网卡最好设置NAT的

    1. 编辑网络
        '''sh
            # vi /etc/sysconfig/network-scripts/ifcfg-eth0
            #my network set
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
        '''
    1. 强迫症选项
        [网卡名字修改](http://www.linuxidc.com/Linux/2015-09/123396.htm)