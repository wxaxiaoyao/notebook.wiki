## 常用命令
```
docker commit -m="message" -a="author" container_id image:tagname # 更新镜像
```

## Dockerfile
```
FROM  # 基础镜像
MAINTAINER  # 作者
RUN   # 执行命令
CMD   # 容器启动时执行命令
ENTRYPOINT   # 容器启动时执行命令
USER  # 指定使用的容器的用户
EXPOSE  # 暴露端口
ENV   # 添加环境变量
ADD   # 从宿主机拷贝文件到容器
VOLUME # 设置挂载点
WORKDIR # 切换工作目录 类似cd
ONBUILD # 容器内编辑dockerfile
```
参考:  
[http://blog.csdn.net/qinyushuang/article/details/43342553](http://blog.csdn.net/qinyushuang/article/details/43342553)

### 参考
- [菜鸟教程](http://www.runoob.com/docker/ubuntu-docker-install.html)
- [官方教程](https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository)