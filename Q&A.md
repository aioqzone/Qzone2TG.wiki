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
