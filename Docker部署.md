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

### 配置 Secret Service

> 尽管 docker 部署很方便, 但 docker 用户在使用 secret service 上存在一定困难.
> 本小节帮助您配置可用的 secret service.

> 以下步骤由作者在 debian 10上验证. 理论上可以扩展到所有使用 apt 作为包管理器的headless linux. linux桌面环境可能需要自行测试, 欢迎贡献PR.

以下操作均在在容器外部、宿主机内.

1. 安装依赖和工具:

  ``` sh
  apt install -y gnome-keyring xdb-dbus-proxy
  pip install -U keyring
  ```

2. 进入 dbus-session:

  `dbus-run-session -- bash`, 或者使用任何你熟悉的 shell. 这会让你进入一层新 shell, 在此 shell 中继续.

3. 解锁登录 keyring:

  运行`gnome-keyring-daemon --unlock`.
  此程序会(无提示地)等待来自 stdin 的输入, 此时请输入用于解锁登录keyring的密码. 回车后按`ctrl+D`结束.

4. 检查`DBUS_SESSION_BUS_ADDRESS`是否符合预期:

  ``` shell
  > echo $DBUS_SESSION_BUS_ADDRESS
  unix:abstract=/tmp/dbus-xxxxxxx,guid=..........................
  ```

5. 存储和查看密码:

  因为您已经在此 dbus-session 中解锁keyring, 因此您可以:
  ``` sh
  # 存储密码
  keyring set qzone2tg <your-qq>
  # 查看密码
  keyring get qzone2tg <your-qq>
  ```

6. 允许 dbus 到 docker 容器的连接:

  ```sh
  xdb-dbus-proxy $DBUS_SESSION_BUS_ADDRESS /tmp/proxybus
  # 可使用 ctrl+Z 和 bg %<tid> 来将前台任务转到后台
  # 高级用户可以自定义filter等 作者不是高级用户 作者甚至不用docker)
  ```

不要退出此 shell. 退出会导致 dbus-session 中止、gnome-keyring 重新上锁. 您接下来需要在此 shell 中启动 docker 容器.
若您的确退出了 dbus-session, 按`STEP2 & 3`重新进入并解锁即可. 已保存的密码不会丢失.

> Tips: `screen`, `tmux`等终端复用手段可以和 dbus-run-session 很好地结合.

---

## 部署Qzone2TG

__Tips:__ 两种方式是并列关系, 选一种方法即可部署

### 1️⃣直接使用 docker 镜像

> For the docker image, go to: https://hub.docker.com/r/jamzumsum/qzone2tg

__前提__: 确保您仍在有 dbus-session 运行的 shell 中; 确保您的当前位置是上一节中建立的工作目录.

  ``` sh
  docker run -d --privileged \
  --name qzone2tg \                                           # 容器名
  --restart on-failure \                                      # 错误重启
  -v $PWD/config:/app/config \                                # 映射配置目录
  -v $PWD/data:/app/data \                                    # 映射数据目录
  -v /tmp/proxybus:/run/user/0/bus \                          # 映射DBUS地址
  jamzumsum/qzone2tg:latest
  ```

- 高级用户: 若 `-u` 指定了容器内用户, 需更改容器内映射地址: `/run/user/{userid}/bus`
- 当配置为 webhook 模式时，需添加 `-p` 端口映射. (webhook 用户建议探索 2️⃣docker-compose)

> Dev info: 在 docker 容器中访问`Secret Service`的关键在于 __指定`DBUS_SESSION_BUS_ADDRESS`变量__
以及 __将该变量对应的路径挂载到容器中__.

---

### 2️⃣Docker Compose

1. 安装`docker-compose`.
2. 克隆项目到本地. 进入项目目录.
3. 设置`DBUS_SESSION_BUS_PATH`用于 docker-compose.yml 的变量替换:

``` shell
export DBUS_SESSION_BUS_PATH=/tmp/proxybus
```

4. 按需修改`docker-compose.yml`.
5. 在工作区运行:

``` shell
docker-compose --project-directory . -f ./docker/docker-compose.yml up -d
```

> 注: nginx 部分未测试 (作者凭空写就). 仅当使用反向代理时增加此容器. `nginx.conf`尚需您自行~~copy~~编写. 反向代理的配置参考 [wiki](./Webhook配置#反向代理)
