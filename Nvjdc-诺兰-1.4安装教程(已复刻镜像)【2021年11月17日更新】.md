[个人博客](https://www.mhyun666.cn/)
# 前言
原作者NolanHzy删库了，现在网上所有的安装教程都失效了，因为拉取不到源码和镜像。下面教程中的镜像是我复刻的的nvjdc 1.4的镜像，源码拉取的是github上fzls备份2021.11.16的nvjdc 1.4版本
# 提示
测试环境：
CentOS 7.6 64bit，arm不支持

源码拉取的是打包过的，自带config.json 配置文件

不是热更新，每次修改配置需要重启容器
# 安装教程（docker安装）
1.拉源码

国内机

`git clone https://ghproxy.com/https://github.com/fzls/nvjdcdocker.git /root/nolanjdc`

国外机

`git clone https://github.com/fzls/nvjdcdocker.git /root/nolanjdc`

2.拉取基础镜像

`docker pull shifanga/nolanhzy:latest`

3 .执行命令

`yum install wget unzip -y`

4.创建一个目录放配置

`cd /root/nolanjdc`

`mkdir -p  Config && cd Config`

5.将config.json文件修改为自己的配置 （拉取的源码里自带config.json文件，安装提示修改即可）

6 .回到nolanjdc目录创建chromium文件夹并进入

`cd /root/nolanjdc && mkdir -p  .local-chromium/Linux-884014 && cd .local-chromium/Linux-884014`

7.下载 chromium

`wget https://mirrors.huaweicloud.com/chromium-browser-snapshots/Linux_x64/884014/chrome-linux.zip && unzip chrome-linux.zip`

8.删除刚刚下载的压缩包

`rm  -f chrome-linux.zip`

9.回到刚刚创建的目录

`cd  /root/nolanjdc`

10.启动镜像

`sudo docker run   --name nolanjdc -p 5703:80 -d  -v  "$(pwd)":/app \
-v /etc/localtime:/etc/localtime:ro \
-it --privileged=true shifanga/nolanhzy:latest`

11.查看日志

`docker logs -f nolanjdc`

出现 NETJDC started 代表安装成功

浏览器输入 ip:5703即可访问，如果打不开检测一下有没有开启端口，确认开启了端口可以重启试试

重启命令

`docker restart nolanjdc`

删除命令

删除容器
 
`docker rm -f nolanjdc`

删除镜像 

`docker rmi -f shifanga/nolanhzy:latest`

