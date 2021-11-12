# Docker部署

本页面为您介绍两种使用docker部署Qzone2TG的方案.

## 准备工作

### 建立工作区

1. 创建一个文件夹作为工作区, 在内部新建`config`目录. 例如:

``` shell
mkdir $HOME/qzone2tg-data
cd $HOME/qzone2tg-data
mkdir config
```

2. 参考[wiki](./配置文档)修改配置文件:

  ``` shell
  vim config/config.yaml
  ```

### 配置Secret Service

> 尽管您可以在运行容器时从命令行传递密码, 但保留这一功能的初衷仅仅是为了方便构建和测试. 我们希望用户使用系统 keyring 存储和管理密码.

在容器外部、宿主机内:

1. 安装
  ~~~ shell
  apt install -y gnome-keyring
  pip install -U keyring
  ~~~
2. 进入 dbus-session:
  `dbus-run-session -- bash`, 或者使用任何你熟悉的 shell. 在此 shell 中继续.
3. 解锁登录keyring: 
  `gnome-keyring-daemon --unlock`, 之后会等待`stdin`的输入, 此时请输入用于解锁登录keyring的密码. 按`ctrl+D`结束.
4. 检查`DBUS_SESSION_BUS_ADDRESS`是否符合预期:

``` shell
> echo $DBUS_SESSION_BUS_ADDRESS
unix:path=/run/user/0/bus   # 数字为userid, 等于 id -u
```

5. 设置您的密码:
  `keyring set qzone2tg <your-qq>`, 之后输入qq密码.
6. 检查密码: 
  `keyring get qzone2tg <your-qq>`

不要退出此 shell. 退出会导致 dbus-session 中止、gnome-keyring 重新上锁. 您仍需在此 shell 中启动 docker 容器. 若您的确退出了 dbus-session, 按`STEP2 & 3`重新进入并解锁即可. 您已保存的密码不会丢失.

> Tips: 您可以使用`screen`, `tmux`等终端复用手段. 

## 部署Qzone2TG

### 1️⃣直接使用 docker 镜像

> For the docker image, go to: https://hub.docker.com/r/jamzumsum/qzone2tg

__前提__: 确保您仍在有 dbus-session 运行的 shell 中.

  ``` shell
  # step into your workspace
  cd $HOME/qzone2tg-data
  # run docker container
  docker run -d --name qzone2tg \
  --restart on-failure \                                              # 错误重启
  --env DBUS_SESSION_BUS_ADDRESS=$DBUS_SESSION_BUS_ADDRESS \          # 映射DBUS环境变量
  -v $PWD/config:/app/config \                                        # 映射配置目录
  -v $PWD/data:/app/data \                                            # 映射数据目录
  -v ${DBUS_SESSION_BUS_ADDRESS#*=}:${DBUS_SESSION_BUS_ADDRESS#*=} \  # 映射DBUS地址
  jamzumsum/qzone2tg:latest
  ```

> - 当配置为 webhook 模式时，需添加 `-p` 端口映射
> - 在 docker 容器中访问`Secret Service`的关键在于 __指定`DBUS_SESSION_BUS_ADDRESS`变量__
以及 __将该变量对应的路径挂载到容器中__.

---

### 2️⃣Docker Compose

1. 安装`docker-compose`.
2. 克隆项目到本地.
3. 设置`DBUS_SESSION_BUS_PATH`用于docker compose file的变量替换:

``` shell
export DBUS_SESSION_BUS_PATH=${DBUS_SESSION_BUS_ADDRESS#*=}
```

4. 按需修改`docker-compose.yml`.
5. 在工作区运行: 

``` shell
docker-compose --project-directory . -f ./docker/docker-compose.yml up -d
```

> 注: nginx 部分未测试, 仅当使用反向代理时增加此容器. `nginx.conf`需要您自行~~copy~~编写. 反向代理的配置参考 [wiki](./Webhook配置#反向代理)
