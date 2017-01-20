linux4.4以上的 安装vmware的几个错误，参考以下几个博客

[Cannot open file "/usr/lib/vmware/settings"....](https://communities.vmware.com/thread/449176?start=0)

[get_user_pages...](https://communities.vmware.com/thread/536705?start=0&tstart=0)

[error: ‘NR_ANON_PAGES’ undeclared](http://blog.csdn.net/byb123/article/details/53212141)

Could not open /dev/vmmon   关闭安全启动即可

其实就是缺什么补什么,然后执行  sudo vmware-modconfig --console --install-all