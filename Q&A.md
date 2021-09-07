## 远程主机强迫关闭了一个现有的连接

- Q:
~~~
telegram.vendor.ptb_urllib3.urllib3.exceptions.ProtocolError: ('Connection aborted.', ConnectionResetError(10054, '远程主机强迫关闭了一个现有的连接。', None, 10054, None))
~~~
- A:
  - 原因不明
  - 可能是触发了代理服务商的DDOS保护
  - 如果你使用polling + 代理, 请尝试使用webhook
  - 否则请开issue

---

## 在Linux下配置keyring SecretService后端

Linux下Keyring的KWallet后端依赖于`dbus-python`, 构建它需要配置依赖.

### 桌面环境

~~~ shell
apt install pkg-config libdbus-1-dev libglib2.0-dev
pip install -U secretstorage dbus-python
~~~

正常运行脚本即可.

### 非桌面环境 (Headless)

> i.e. w/o X11 server available

~~~ shell
apt install pkg-config libdbus-1-dev libglib2.0-dev gnome-keyring
pip install -U secretstorage dbus-python
~~~

安装完成后按如下步骤操作:
1. `dbus-run-session -- sh`, 进入新的session, 在此shell中继续
2.  `gnome-keyring-daemon --unlock`, 之后会等待`stdin`的输入, 即此时输入用于解锁登录keyring的密码. 按`ctrl+D`结束.
> Tips: 结束后该进程转为后台. 使用`gnome-keyring-daemon --unlock --foreground`使其保持前台. 这在检查问题时非常有用.
3. 正常运行脚本即可.
