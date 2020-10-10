本项目以节省管道流量费用为目标，因此教程默认给出的 Aria2 配置，是直接连接P站下载的（因为 pximg.net 域名目前还没被墙）。  
如果希望使用代理为 Aria2 加速，那么可以主动在 Aria2 配置中设置代理。

```ini
# 输入代理服务器地址，格式为 [http://][USER:PASSWORD@]HOST[:PORT]
# 如 all-proxy=127.0.0.1:1080
all-proxy=<PROXY>
# 可以将代理服务器用户名、密码按上方格式写在链接里，也可单独写参数
all-proxy-user=<USER>
all-proxy-passwd=<PASSWD>
```

> 更多 Aria2 代理相关选项请访问 https://aria2.github.io/manual/en/html/aria2c.html#http-ftp-sftp-options
