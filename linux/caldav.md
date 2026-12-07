## 日历和联系人服务器Radicale
csdn/杨浦老苏
### docker cli 安装

```
#新建文件夹 radicale 和 子目录
mkdir -p /volume1/docker/radicale/data

#进入 radicale 目录
cd /volume1/docker/radicale

#运行容器
docker run -d \
    --name radicale \
    -p 5232:5232 \
    --init \
    --read-only \
    --security-opt="no-new-privileges:true" \
    --cap-drop ALL \
    --cap-add CHOWN \
    --cap-add SETUID \
    --cap-add SETGID \
    --cap-add KILL \
    --pids-limit 50 \
    --memory 256M \
    --health-cmd="curl --fail http://localhost:5232 || exit 1" \
    --health-interval=30s \
    --health-retries=3 \
    -v $(pwd)/data:/data \
    tomsquest/docker-radicale

```

### docker compose 安装

将下面的内容保存为 docker-compose.yml 文件

```
version: '3.7'

services:
  radicale:
    image: tomsquest/docker-radicale
    container_name: radicale
    ports:
      - 5232:5232
    init: true
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - SETUID
      - SETGID
      - CHOWN
      - KILL
    deploy:
      resources:
        limits:
          memory: 256M
        #  pids: 50
    healthcheck:
      test: curl -f http://127.0.0.1:5232 || exit 1
      interval: 30s
      retries: 3
    restart: unless-stopped
    volumes:
      - ./data:/data

```
然后执行下面的命令

```
#新建文件夹 radicale 和 子目录
mkdir -p /volume1/docker/radicale/data

#进入 radicale 目录
cd /volume1/docker/radicale

#将 docker-compose.yml 放入当前目录

#一键启动
docker-compose up -d

```
运行
在浏览器中输入 http://群晖IP:5232 就能看到登录界面，老苏分别创建了一个 工作 和 生活。


## CalDAV：Radicale生产环境部署实战指南：5步构建高可用CalDAV/CardDAV服务器


Radicale是一个功能强大且轻量级的CalDAV（日历、待办事项）和CardDAV（联系人）服务器，支持事件、待办事项和名片管理。通过Docker容器化部署，你可以快速构建稳定可靠的生产级CalDAV服务器环境，实现个人或团队的日历和联系人数据同步。🚀


### 系统依赖检查
#检查Docker版本
docker --version
 
#检查Docker Compose版本
docker-compose --version
 
#检查Python版本
python3 --version
 
#验证系统架构
uname -m




### 极简部署Radicale：Docker快速搭建自托管日历 / 联系人服务
csdn/江湖有缘

四、下载Radicale镜像
sudo docker pull tomsquest/docker-radicale

五、部署Radicale

5.1 创建目录
创建部署目录/data/radicale/
mkdir -p /data/radicale/data && cd /data/radicale


5.2 使用docker-cli方式部署
使用docker-cli方式部署，官方示例如下。
本次实践使用docker compose方式部署。
```
sudo docker run -d \
    --name radicale \
    --restart always \
    -p 7800:5232 \
    --init \
    --read-only \
    --security-opt="no-new-privileges:true" \
    --cap-drop ALL \
    --cap-add CHOWN \
    --cap-add SETUID \
    --cap-add SETGID \
    --cap-add KILL \
    --pids-limit 50 \
    --memory 500M \
    --health-cmd="curl --fail http://localhost:5232 || exit 1" \
    --health-interval=30s \
    --health-retries=3 \
    -v /data/radicale/data:/data \
    tomsquest/docker-radicale
    
```



5.3 编辑docker-compose.yaml文件
使用docker compose运行Radicale容器
```
version: '3'

services:
  radicale:
    image: tomsquest/docker-radicale
    container_name: radicale
    ports:
      - 7800:5232
    init: true
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - SETUID
      - SETGID
      - CHOWN
      - KILL
    deploy:
      resources:
        limits:
          memory: 500M
        #  pids: 50
    healthcheck:
      test: curl -f http://127.0.0.1:5232 || exit 1
      interval: 30s
      retries: 3
    restart: always
    volumes:
      -  /data/radicale/data:/data
```


5.4 创建Radicale容器
使用docker-compose.yaml文件创建Radicale容器
```
[root@jeven radicale]# docker compose up -d
[+] Running 2/2
 ⠿ Network radicale_default  Created                                                                                                            0.1s
 ⠿ Container radicale        Started                                                                                                            1.2s

```
5.5 检查Radicale容器状态\n检查Radicale容器状态，确保Radicale容器正常启动。

[root@jeven radicale]# docker compose ps
NAME                COMMAND                  SERVICE             STATUS              PORTS
radicale            "docker-entrypoint.s…"   radicale            running (healthy)   0.0.0.0:7800->5232/tcp, :::7800->5232/tcp


六、访问Radicale首页
 docker ps
6.1 进入Radicale初始页
访问地址：http://192.168.3.166:7800，将IP替换为自己服务器IP地址，进入到Radicale初始页。如果无法访问，则检查服务器防火墙是否设置，云服务器的安全组端口是否放行等。
 



### webdav /caldav

WebDAV：
Web-based Distributed Authoring and Versioning
人们开始需要一种在互联网上“协同编辑和管理文档”的方式，实现操作“网络文件”就像操作本地文件一样。

CalDAV：
Calendaring Extensions to WebDAV。
是一种互联网标准日历协议，可理解为“日历同步与管理的通用接口”。
它基于 HTTP/WebDAV，使日历客户端（如手机/电脑系统日历、部分第三方日历应用）能够连接到服务器端日历服务，对日历与日程进行读取、创建、修改、删除，并在不同设备间保持一致；日程数据通常以 iCalendar（.ics）格式进行交换。
