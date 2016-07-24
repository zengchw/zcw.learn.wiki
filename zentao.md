####禅道的安装
1. 下载
    [下载地址](http://www.zentao.net/download.html)
2. 安装
    linux一键安装包内置了apache, php, mysql这些应用程序，只需要下载解压缩即可运行禅道。
    - 将安装包解压到/opt目录下，注意文件权限和所属者。必须解压到此处。

    ```shell
    tar -zxvf  xxx.tar.gz -C /opt
    ```
   
3. 说明
    - 执行/opt/zbox/zbox start 命令开启Apache和Mysql。
    - 执行/opt/zbox/zbox stop 命令停止Apache和Mysql。
    - 执行/opt/zbox/zbox restart 命令重启Apache和Mysql。
    - 可以使用/opt/zbox/zbox -h命令来获取关于zbox命令的帮助
    - 默认帐号 admin，密码 123456
    - -ap可以修改apache的端口 /opt/zbox/zbox -ap 8080
    - -mp可以修改mysql的端口 /opt/zbox/zbox -mp 1433