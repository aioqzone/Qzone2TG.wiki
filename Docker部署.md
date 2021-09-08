# Docker部署

## Get Started: Run from Docker Image

For the docker image go to: https://hub.docker.com/r/jamzumsum/qzone2tg

### 配置Secret Service

> 尽管您可以在运行容器时从命令行传递密码, 但这一功能的初衷仅仅是为了方便构建和测试. 我们希望用户使用keyring存储和管理密码.

在容器外部、宿主机内:

1. 安装
  ~~~ shell
  apt install -y gnome-keyring
  pip install -U keyring
  ~~~
2. 检查`DBUS_SESSION_BUS_ADDRESS`是否符合预期:
  ~~~ shell
  > echo $DBUS_SESSION_BUS_ADDRESS
  unix:path=/run/user/0/bus   # 数字为userid, 等于 id -u
  ~~~
3. 进入dbus session:
  `dbus-run-session -- bash`, 或者使用任何你熟悉的shell. 在此shell中继续.
4. 解锁登录keyring: 
  `gnome-keyring-daemon --unlock`, 之后会等待`stdin`的输入, 此时请输入用于解锁登录keyring的密码. 按`ctrl+D`结束.
5. 设置您的密码:
  `keyring set qzone2tg <your-qq>`, 之后输入qq密码.
6. 检查step5: 
  `keyring get qzone2tg <your-qq>`

不要退出dbus session. 退出会导致login keyring重新上锁. 您应当在此session中启动docker容器. 您可以使用`screen`, `tmux`等终端复用手段.

### 启动容器

1. 下载配置文件到挂载目录（如果失败，请手动创建）

  ``` shell
  mkdir -p ~/qzone2tg-data/config && \
  wget -O ~/qzone2tg-data/config/config.yaml \
      https://raw.githubusercontent.com/JamzumSum/Qzone2TG/master/misc/example.yaml
  ```

2. 修改配置文件

  ``` shell
  vim ~/qzone2tg-data/config/config.yaml
  ```

3. 创建并运行容器

  ``` shell
  docker run -d --name qzone2tg \
  --restart on-failure \
  --env DBUS_SESSION_BUS_ADDRESS=$DBUS_SESSION_BUS_ADDRESS \
  -v $HOME/qzone2tg-data/config:/app/config \
  -v $HOME/qzone2tg-data/data:/app/data \
  -v $DBUS_SESSION_BUS_ADDRESS:$DBUS_SESSION_BUS_ADDRESS \
  jamzumsum/qzone2tg:latest
  ```

> 在docker容器中访问`Secret Service`的关键在于 __指定`DBUS_SESSION_BUS_ADDRESS`变量__ 以及 __将该变量对应的路径挂载到容器中__.


### Note

* 当配置为 webhook 模式时，需添加 `-p` 端口映射
* 证书与私钥可以放在 `qzone2tg-data/config` 目录下

## Advanced: Docker Compose for Reverse Proxy

> The compose file is still in beta, use it __only for test__. 
> And `config/nginx.conf` is not ready yet.

1. Install `docker-compose`.
2. Clone the project and step into project root.
3. Edit `docker-compose.yml`. 
3. Run `docker-compose up -d`.
