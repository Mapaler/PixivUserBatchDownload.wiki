本项目以节省流量费用为目标，因此教程默认给出的 Aria2 配置，是直接连接P站下载的（因为 pximg.net 域名当时还没被墙）。  
如果希望使用代理为 Aria2 加速，那么可以主动为 Aria2 添加代理设置。

在 Aria2 配置文件`aria2_Pixiv.ini`中添加 Aria2 的全局下载代理设置。
>v5.16 开始已经可以直接将代理写在下载方案中。

```ini
# 输入代理服务器地址，格式为 [http://][USER:PASSWORD@]HOST[:PORT]
# 如 all-proxy=http://127.0.0.1:1080
all-proxy=<PROXY>
# 如果代理服务器有登录账号密码
# 可以将代理服务器用户名、密码按上方格式写在链接里
# 也可像这样单独写参数
all-proxy-user=<USER>
all-proxy-passwd=<PASSWD>
```

> **注意：目前版本 Aria2 仅支持 http、https、ftp 代理，不支持 socks 代理。**  
> 更多 Aria2 代理相关选项请访问 https://aria2.github.io/manual/en/html/aria2c.html#http-ftp-sftp-options