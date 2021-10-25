## 远程主机强迫关闭了一个现有的连接

- Q:
~~~
telegram.vendor.ptb_urllib3.urllib3.exceptions.ProtocolError: ('Connection aborted.', ConnectionResetError(10054, '远程主机强迫关闭了一个现有的连接。', None, 10054, None))
~~~
- A:
  - 可能是触发了代理服务商的DDOS保护, 也可能和国内混乱的DNS解析有关.
  - 确切地说, 这是一个网络环境问题. 具体地说, 找不到症结所在)
  - 如果你使用代理, 请尝试跟踪代理过程, 检查是否有显而易见的错误(如TG IP未经代理被直接请求)
  - 条件允许可以尝试webhook

---

## 在Linux下配置keyring SecretService后端

Linux下Keyring的KWallet后端依赖于`dbus-python`, 构建它需要配置依赖.

~~~ shell
apt install -y gnome-keyring
pip install -U keyring
~~~

### 桌面/服务器环境

安装完成后运行:
~~~ shell
dbus-run-session -- \
echo 'your-login-keyring-password' | gnome-keyring-daemon --unlock && \
python src/__main__.py
~~~

### Docker容器

参见[Docker部署](https://github.com/JamzumSum/Qzone2TG/wiki/Docker%E9%83%A8%E7%BD%B2#配置Secret%20Service).

## PYTHONPATH

如果您使用源码安装, 通常需要配置`PYTHONPATH`, 否则可能会有找不到`qzone2tg`的问题.
`PYTHONPATH`是一个环境变量, 您可以使用任何您喜欢的方式来配置此变量.
比如:
- Linux: `export PYTHONPATH=src:$PYTHONPATH`
- Windows: `$env:PYTHONPATH="src;$env:PYTHONPATH"` (未经测试)

其他方式如`.env`, IDE配置等均可能有效.
