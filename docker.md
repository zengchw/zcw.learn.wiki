[官方文档](https://docs.docker.com/engine/userguide/intro/)

[参考wiki btpka3](https://github.com/btpka3/btpka3/blob/master/vm/docker.md)

[参考博客](http://www.linuxidc.com/Linux/2015-09/122885.htm)

### 安装
- ubuntu (14.04以上)
    sudo apt-get update
    sudo apt-get install -y docker.io

- centos(centos7)
    sudo yum install -y docker

- win10
    TODO _内置ububtu子系统安装_

- mac
    TODO

### 概念
1. 镜像(Image)
2. 容器(Container)
3. 仓库(Repository)

### 镜像
- docker pull 获取镜像
```
    docker pull ubuntu          #获取镜像
    docker pull ubuntu:14.04    #获取特定版本
    docker images               #列举本机已有镜像
```
- docker search 搜索镜像
```
    --automated=false       #仅显示自动创建的镜像
    --no-trunc=false        #输出信息不截断显示
    --s,00stars=0           #显示指定星级以上的镜像
```
- docker rmi 删除镜像
```
    docker rmi IMAGE        #IMAGE可以为标签或id
```
- 创建镜像
    1. 基于已有的容器创建
        ```
            docker commit
            -a,--author=""          #作者信息
            -m,--message=""         #提交消息
            -p,--pause=true         #提交时暂停容器运行
            eg:
            sudo docker commit -m "xxxxxx" -a "zcw" containerId newImageName
        ```
    1. 基于本地模板导入
    _TODO_
    1. 基于Dockerfile创建
    _TODO_
- 导出镜像
    ```
        sudo docker save -o ubuntu_14.04.tar ubuntu:14:04
    ```
- 载入镜像
    ```shell
        sudo docker load --input ubuntu_14.04.tar
        或
        sudo docker load < ubuntu_14.04.tar
    ```

### 容器
- 创建容器
    ```
        docker create -it ubuntu:latest
    ```
- 守护态运行
    ```
        docker run -d ubuntu bash       #-d(Daemonized)
    ```
- 进入容器
    ```
        docker attach
        docker exec
        nsenter
    ```
- 删除容器
    ```
        docker rm [OPTIONS] CONTAINER [CONTAINER...]
        -f,--force=false            #强行种植并删除一个运行中的容器
        -l,--link=false             #删除容器的连接，但保留容器
        -v,--volumns=false          #删除容器挂载的数据卷
    ```
- 导出容器
    ```
    sudo docker export CONTAINER_ID >test.tar
    ```
- 导入容器
    ```
    cat test.tar | sudo docker import - test/ubuntu:v1.0
    ```
- 重命名
    ```
    docker rename oldName newName
    ```

### 仓库
    TODO

### 数据管理
- 挂载主机目录作为数据卷
    sudo docker run -d -p --name web -v /src/webapp:/opt/webapp #/src/webapp为主机路径，必须是绝对路径
- 数据卷容器
    ```
    sudo docker run -it -v /dbdata --name dbdata ubuntu
    # 使用--volume-from来挂载dbdata容器的数据卷，然后创建db1、db2两个容器
    sudo docker run -it --volumes-from dbdata --name db1 ubuntu
    sudo docker run -it --volumes-from dbdata --name db1 ubuntu
    ```

### 网路配置
    sudo docker run -d -p 5000:5000 xxxx
    sudo docker run -d -p 127.0.0.1:5000:5000 xxxx