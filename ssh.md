# 生成公钥、私钥

```
    ssh-keygen -t rsa -f ~/.ssh/id_rsa_github  -C "zcw1994@live.com"
```

# 使用多密钥
* 编辑~/.ssh/config文件，文件参内容如下 
```
    Host github
    Hostname github.com
    IdentityFile ~/.ssh/id_rsa_github
    User zcw
```

# git for windows使用多密钥
* 查看系统ssh-key代理,执行如下命令
```
    $ ssh-add -l
    Could not open a connection to your authentication agent.
    如果发现上面的提示,说明系统代理里没有任何key,执行如下操作
    $ exec ssh-agent bash
```

* 如果系统已经有ssh-key 代理 ,执行下面的命令可以删除
```
    $ ssh-add -D
```

* 添加密钥到ssh-agent
```
    $ ssh-add ~/.ssh/id_rsa_github
```