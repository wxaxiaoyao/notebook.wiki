## core dump

```
ulimit -c   # 查看是否开启core 0 -- 未开启
ulimit -c filesize[unlimited]  # 开启core 
```

参考：  
- [http://www.cnblogs.com/hazir/p/linxu_core_dump.html](http://www.cnblogs.com/hazir/p/linxu_core_dump.html)


## 软件包源
### debian
deb http://security.debian.org/ jessie/updates main contrib  
deb-src http://security.debian.org/ jessie/updates main contrib  

### ubuntu16.04源
deb http://mirrors.aliyun.com/ubuntu/ xenial main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ xenial-security main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ xenial-proposed main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ xenial main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ xenial-security main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ xenial-proposed main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse  

### ubuntu14.04源
deb http://mirrors.aliyun.com/ubuntu/ trusty main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ trusty-security main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ trusty-updates main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ trusty-proposed main restricted universe multiverse  
deb http://mirrors.aliyun.com/ubuntu/ trusty-backports main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ trusty main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ trusty-security main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ trusty-updates main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ trusty-proposed main restricted universe multiverse  
deb-src http://mirrors.aliyun.com/ubuntu/ trusty-backports main restricted universe multiverse  

###

## 资源地址
- [debian官方网站](http://www.debian.org/)
- [debian镜像地址](http://cdimage.debian.org/debian-cd/)

## 常见问题
1. Could not find CURL (missing: CURL_LIBRARY CURL_INCLUDE_DIR)
> apt-cache search curl # 查找curl库  
> apt-get install libcurl4-openssl-dev  # 安装curl库

2. ssh登录
> vim /etc/ssh/sshd_config  
> root登录: PermitRootLogin yes  
> 密码登录: PasswordAuthentication yes  
> service ssh restart  

3. 格式化输出日期
> date +%Y-%m-%d_%H:%M:%S

资源地址
- [linux命令](http://man.linuxde.net)
- [linux运行级别](http://www.cnblogs.com/acSzz/p/5435194.html)