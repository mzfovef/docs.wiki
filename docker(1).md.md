# Docker使用指南(1) -- 镜像制作 

- 	[1 简介](#1)
	-	[1.1 docker用途](#1.1)
	-	[1.2 docker的构成](#1.2)
-	[2 使用说明](#2)
	-	[2.1 docker安装](#2.1)
	-	[2.2 核心组件](#2.2)
	-	[2.3 基本命令](#2.3)
		-	2.3.1 docker 常见命令清单
		-	2.3.2 search 查看远程dockerHUP仓库以及镜像
		-	2.3.3 pull 从远程仓库下载远程镜像
		- 	2.3.4 images 查看已有的镜像列表
		-	2.3.5 rmi 删除一个镜像
		-	2.3.2 search 查看远程dockerHUP仓库以及镜像
	- 	[2.4 镜像制作](#2.4)     
		-	2.4.1 准备前戏
		-	2.4.2 部署服务
		-	2.4.3 导出镜像
- 	[3 高级应用](#3)
	-	[3.1 dockerfile 编写](#3.1)

## <h2 id="1">一、简介</h2>
### <h3 id="1.1">1.1 为什么要用 docker </h3>
说明：
	docker 使用Go语言研发，2013年出现，遵循Apache 2.0协议。
	docker 出现时为了解决生产环境中的资源动态调配，以及资源之间的隔离以及环境的通用性，docker就是类似于Vm
及虚拟机的轻量级虚拟化，切只是专注于应用级别的虚拟机，即容器级别。
	在容器级别上通过 `Cgroup` 资源组来把各个容器组成各个资源，每个资源一般使用一个kernnel，从而每个服务应
用提供一个容器给其使用，动态分配每个容器的资源使用；而利用kennel级别上使用 `NameSpace`及名称空间来对各个容
器实现环境隔离。

### <h3 id="1.2">1.2 docker的构成</h3>

- Docker功能：
	- 隔离应用
	- 维护镜像
	- 创建易于分发的应用
	- 快速扩展

- Docker组成 :
	- 镜像
	- 容器
	- 链接
	- 数据卷


- `NameSpace` : 名称空间
	- PID NameSpace: 隔离每个用户空间的进程数，Linux 2.6.24版本开始支持；
	- Network NameSpace: 网络名称空间的隔离，Linux 2.6.29版本开始支持；
	- User NameSpace: 用户、用户组具体隔离，Linux 3.8版本以上支持；
	- IPC NameSpace: 信号量、消息队列和共享内存的的隔离；Linux2.6.19;
	- UTS NameSpace: 主机名和域名的隔离, Linux 2.6.19;	
	- Mount NameSpace: 挂载点（文件系统）隔离, Linux 2.4.19;

- `CGroup` : 资源组
	- 简述：工作在内核级别功能，限制、控制与一个进程组群的资源；
	- 资源限制：CPU、内存、IO。
	- 功能：
		- Resource limitation : 资源限制；
		- Prioritization: 优先级控制；
		- Accounting: 审计和统计，主要为计费，比如PVS；
		- Control: 挂起进程，恢复仅此；

用途：动态给进程通信特定资源限制，为进程分配足够的内存带宽等资源，
从而限制进程对底层硬件的资源消耗。

- `CGrounps` 的子系统 ( subsystem ) :
	- blkio : 设定块设备的IO限制，主要为磁盘；
	- cpu : 设定CPU的限制；
	- cpuacct : 报告cgroup中的所使用的CPU资源；]
	- cpuset : 为cgroup中的任务分配CPU和内存资源；
	- memory : 设定内存的使用限制；
	- devices : 控制cgroup中的任务对设备的访问；
	- freezer : ( classid ), 使用等级级别表示来标记网络数据包，以实现基于tc完成对不同的cgroup的·中产生的流量的控制;
	- pef_event : 使用后使cgroup中的任务可以进行统一的性能测试；
	- hugetlb : 对HugeTLB系统进行限制；

	- CGroup中的术语：
		task ( 任务)：进程或线程；
		cgroup : 一个独立的资源控制单位，可以包含一个或多个子系统；
		subsystem : 子系统;
		hlerarchy : 层级;

- AUFS: UnionFS
	UnionFS: 不同的物理位置的目录合并到同一个目录中。

	补充：一种提供高级快照功能，底层的文件系统作为只读，提供多个用户层进行访问和修改，而其
	修改过程只是类似于在一个快照中修改。Adanced UFS为UFS的加强版，日本人研发。

- Device mapper :
	Linux 2.6 内核引入的最重要的技术之一，用于在内核中支持逻辑卷管理的通用设备映射机制；

	Mapped Device
	Mapping Table
	Target Device


## <h2 id="2">二. 使用说明</h2>
### <h3 id="2.1">2.1 docker安装</h3>
说明：
```
	rhel6:
		# yum -y install docker
	rhel7:
		# yum -y install docker-io
```
提示: docker 输入 C/S 架构，因此分为 Server和Client :

- 	Docker Client: 发起docker相关的请求；
- 	Docker Server: 容器运行的节点；

### <h3 id="2.2">2.2 docker核心组件</h3>

-	docker client : docker的客户端工具，是用户使用docker的主要接口，docker client于docker daemon通信并将结果返回给用户；
-	docker deamon : 运行于宿主机上，Doceker守护进程，用户可通过docker client与其交互；
-	image : 
	镜像文件是只读的，用来创建 container, 一个镜像可以运行多个 container, 镜像文件可以通过 Docekerfile 文件创建，可以从docker hub/registry 下载。
-	repository
	-	公共仓库 : Docker hub/registry
	-	私有仓库 : Docker registry
-	docker container : docker的运行实例，容器是一个隔离环境；

说明：每个运行的docker实例是从deamon中产生出来，从repoistory库中找
对应的image来运行所需实例，每个实例就是一个docker容器。

	另外两个重要组件：
		docker link :
		docker volume 

### <h3 id="2.3">2.3 docker 命令</h3>
#### 2.3.1 docker 常见命令清单

	命令使用选项及用法：
	docker [OPTIONS] COMMAND [arg...]

	COMMAND子命令：
-	环境信息相关 ：
			info
			version

-	系统维护相关 :
		images
		inspect
		build
		commit
		pause/unpause
		ps
		rm
		rmi
		run
		start|stop|restart
		top
		kill

-	日志信息相关：
			events
			history
			logs

-	Docker hub服务相关：
			login
			logout
			pull
			push
			search

####　2.3.2 search 查看远程dockerHUP仓库以及镜像
	用法：
	# docker search  TERM
	说明：
		TERM表示指定镜像仓库下的镜像仓库。

	例如：
	# 搜索centos相关的镜像，一般为centos版本的基础精简版镜像
	# docker search centos
	# 搜索热门星度至少为25星的centos相关镜像
	# docker search -f start=25 centos
	# 搜索centos7相关的镜像
	# docker search centos:centos7

####　2.3.3 pull 从远程仓库下载远程镜像
	用法：
	# docker pull [OPTIONS] NAME[:TAG|@DIGEST]
	说明：
		NAME表示镜像名称，TAG表示镜像的标记，一般用来表示镜像的版本号，@DIGEST表示仓库目标。

	例如：
	(1) 下载centos精简版最新版本
	# docker pull centos:latest

####  2.3.4 images 查看已有的镜像列表
	用法：
	# docker images [OPTIONS] [REPOSITORY[:TAG]]
	Options:
		-f, --filter value : 过滤出指定条件的images, dangling=true表示已经不可用的image
		-q, --quiet : 表示只答应出 image镜像的 IMAGE ID即container id容器id。
	说明：
		REPOSITORY : 仓库名称
		TAG : 标签名称

	例如：
	(1) 查看当前所有image
	# docker images
	(2) 查看关于 centos 的 images
	# docker images centos
	(3) 显示状态为 `<none>` 及无用的image
	# docker images -f dangling=true
	(4) 只打印 image的 IMAGE ID
	# docker images -q 

### 2.3.5 run 运行一个镜像
	用法：
	# docker run [OPTIONS] IMAGE [COMMAND] [ARG...]	
	Optionis:
		-a, --attach 附加一个已经运行的镜像中。
		-i 			表示使用交互式运行容器
		-t 			使用tty及伪终端运行容器
		-d 			运行为后台进程，并打印其运行时产生的快照ID
	说明：
		IMAGE: 表示具体的镜像名称，格式为：仓库名:镜像名称
		CMMAND : 表示从镜像运行容器时执行的命令
		ARG: 表示运行命令时传递的参数

	例如：
	(1) 运行一个centos7镜像并echo 一个字符
	# docker run -i -t centos:centos7 echo 'hello world'
	(2) 运行一个centos7镜像并进入其虚拟tty，打开一个sh
	# docker run -i -t centos:centos7 /bin/bash

### 2.3.5 rmi 删除一个镜像 
	用法：
	# docker rm [OPTIONS] CONTAINER [CONTAINER...]
	Options：
		-f, --force 	强制删除指定镜像
	说明：
		CONTAINER :  表示要删除image的镜像ID CONTAINER_ID
	补充：
		CONTAINER可以使用 images -q 命令来只查看镜像的ID
	例子：
	(1) 删除一个镜像
	# docker images centos:centos7
	REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
	docker.io/centos    centos7             3bee3060bfc8        2 weeks ago         192.5 MB
	# docker rmi 3bee3060bfc8
	(2) 强制删除所有不可用的镜像
	# docker rmi -f $(docker images -q -f dangling=true)`


### <h3 id="2.4">2.4 镜像制作<h3>

- 步骤
	1  	下载或制作一个精简版镜像
	2	运行其镜像容器
	3   部署上需要的服务
	4 	退出容器，导出镜像快照

使用镜像-例子：

#### 2.4.1 准备前戏

1、准备一个 centos 的基础镜像

说明：
(1) 在下载之前，如果连接了intelnet，可以进行 search 命令查看"starts"星数
至少为25的，centos 相关的image.

	# docker search -f stars=25 centos7
	INDEX       NAME                    DESCRIPTION                        STARS    OFFICIAL   AUTOMATED
	docker.io   docker.io/centos        The official build of CentOS.     3412      [OK] 

(2) 然后进行下载

	# docker pull centos:centos7
	Trying to pull repository docker.io/library/centos ... 
	

(3) 查看已有的 "iamges"

	# docker images
	REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
	docker.io/ubuntu    14.04               4a2820e686c4        3 days ago          188 MB
	docker.io/centos    centos7             3bee3060bfc8        2 weeks ago         192.5 MB
	docker.io/centos    latest              3bee3060bfc8        2 weeks ago         192.5 MB


	说明：可以看出这里之前通过 "pull" 命令以及下载了另一个 ubuntu的image, 还有刚下载的centos.

(4) 开启宿主机的转发功能

	# echo 1 > /proc/sys/net/ipv4/ip_forward

(5)  run命令登录 centos image sytem, 并测试能根据宿主机桥接连接到外网

	# docker run -i -t centos:centos7 /bin/bash
	[root@e33525b6187e /]# ls
	anaconda-post.log  dev  home  lib64       media  opt   root  sbin  sys  usr
	bin                etc  lib   lost+found  mnt    proc  run   srv   tmp  var
	# ping -W 1 -c 1 www.baidu.com

### 2.4.2 部署 nginx 服务
(1) 安装依赖，添加搜权用户以及目录结构

	# yum -y install gcc gcc-c++ unzip subversion \
	zlib-devel openssl-devel make libtool autoconf wget lrzsz
	# groupadd ebsig && useraad -g ebsig wanson -d /ebsig
	# mkdir -pv /ebsig/{software,inonesoft,tmp}
	# mkdir -pv /ebsig/services/{etc,bin,logs,run}
	# chown -R wanson:ebsig /ebsig/
	# chown -R 777 /ebsig/tmp
	# rm -rf /tmp && ln -s /ebsig/tmp /tmp
	# ln -s /ebsig/inonesoft /usr/local/inonesoft

(2) 编译安装 nginx ，这里openresty是nginx+lua的结合体

	# rz
	# tr zxf openresty-1.9.7.5.tar.gz
	# tar zxf cd nginx-1;
	./configure --prefix=/usr/local/inonesoft/nginx \
	--conf-path=/ebsig/services/etc/nginx/nginx.conf \
	--pid-path=/ebsig/services/run/nginx.pid \
	--error-log-path=/ebsig/services/logs/nginx_error.log \
	--with-pcre \
	--with-http_stub_status_module  \
	--with-http_ssl_module \
	--with-http_ssl \
	--with-luajit 
	# make && make install

(3) 配置测试lua

	# grep -A 2 'lua' /ebsig/services/etc/nginx/nginx.conf
	location /lua {
	    content_by_lua 'ngx.say("Hello, Lua!")';
	}

(4) 测试通过，启动服务

	#  /usr/local/inonesoft/nginx/nginx/sbin/nginx -t
	nginx: the configuration file /ebsig/services/etc/nginx/nginx.conf syntax is ok
	nginx: configuration file /ebsig/services/etc/nginx/nginx.conf test is successful
	# /usr/local/inonesoft/nginx/nginx/sbin/nginx
	# ss -tnl | egrep '\b80\b'
	LISTEN     0      128          *:80                       *:*  

(5) 测试访问ngixn调用lua模块成功，exit退出服务

	# curl localhost/lua
	Hello, Lua!
	# exit

### 2.4.3 镜像快照
(1) 查看docker自动创建的最近一次快照，确认是centos7部署的那一次

	# docker ps -a | head -n 2
	CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                          PORTS               NAMES
	7896b6d4692a        centos:centos7      "/bin/bash"              25 minutes ago      Exited (0) About a minute ago                       adoring_payne

(2) 使用 -q 只显示快照id

	#  docker ps -a -q | head -n 1
	7896b6d4692a

(3) 导出快照

	# docker export -o api.tar 7896b6d4692a

(4) 使用快照文件导入到 images 列表

	# cat api.tar | docker import - test:api
	sha256:3134ea1f986d925eabe868d17b7071efd4097787127ae26eef367d9e6ec0d4c9

(5) 查看api镜像是否导入成功

	# docker images test:api
	REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
	test                api                 3134ea1f986d        48 seconds ago      653.5 MB

(6) 运行测试

	# docker run -it test:api /bin/bash
	[root@6411972be6fc /]#  /usr/local/inonesoft/nginx/nginx/sbin/nginx -v
	nginx version: openresty/1.9.7.5


***  to  be  continue ........... ***