# Webhook

> polling模式相对简单, 适合测试. 如果已经可以确保程序的稳定运行, 建议使用webhook模式.

## 配置

webhook在`bot`部分有专门的配置: 
(完整配置以[配置文档][1]为准)
~~~ yaml
  webhook:
    # 服务器地址, 重要
    server: ${oc.env:SERVER_NAME}
    # 可选, 默认为空. 
    # webhook的地址为 https://{server}/{prefex}/{token}
    # prefex为空时为 https://{server}/{token}
    # prefex可能会为反向代理提供方便.
    prefex: tg
    # 访问环境变量, 或者也可以直接给端口号. 默认80. 仅支持80/88/443/8443.
    port: ${oc.env:WEBHOOK_PORT}
    # 证书路径, 重要, 仅用于https
    cert: /etc/letsencrypt/live/${bot.webhook.server}/cert.pem
    # 私钥路径, 重要, 仅用于https
    key: /etc/letsencrypt/live/${bot.webhook.server}/privkey.pem
    # 最大连接数. 可选.
    max_connections: 40
~~~

## 开启https

设置配置中`webhook.cert`和`webhook.key`两项即可. (未测试)

## 反向代理

在设置中不需要开启https, 由反代服务器负责https等等. 以下给出一个小例子.

webhhok配置:
~~~ yaml
  webhook:
    server: ${oc.env:SERVER_NAME}
    prefex: qzonebot
    port: 8443
    max_connections: 10
~~~

nginx对应配置:
~~~ nginx
    location ^~ /qzonebot/ { # qzonebot
        proxy_redirect off;
        proxy_pass http://127.0.0.1:8443/;  # 注意结尾的/非常重要, 不加/的话也可以自己改一下tg.py的代码:D
        proxy_http_version 1.1;
        # 其实下边的都不一定有用) 都是从别的应用反代那里直接抄来的(
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;

        # Show real ip
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        access_log off;
    }
~~~

仅供参考.

[1]: https://github.com/JamzumSum/Qzone2TG/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E6%A1%A3 "配置文档"
