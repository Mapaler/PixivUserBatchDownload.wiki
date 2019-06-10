# PUBD安装与使用说明
## 使用说明，按照顺序看
1. [科学访问P站](#科学访问p站) -墙内用户必看
1. [下载环境准备](%E4%B8%8B%E8%BD%BD%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87) - 基本的软件配置
1. [选项窗口](%e9%80%89%e9%a1%b9%e7%aa%97%e5%8f%a3) - 下载前的设置准备
1. [下载窗口](%e4%b8%8b%e8%bd%bd%e5%bd%93%e5%89%8d%e7%94%bb%e5%b8%88) - 开始第一次下载
1. [掩码介绍](%E6%8E%A9%E7%A0%81) - 如何按照自己的喜好来命名
1. [自定义掩码介绍](%E8%87%AA%E5%AE%9A%E4%B9%89%E6%8E%A9%E7%A0%81) - 更多命名的选择
1. [下载过滤器介绍](%E4%B8%8B%E8%BD%BD%E8%BF%87%E6%BB%A4%E5%99%A8) - 如何在下载时排除某些插画
1. [远程下载方式](%E8%BF%9C%E7%A8%8B%E4%B8%8B%E8%BD%BD) - 在单位往家里下载
1. [自己修改代码](%E8%87%AA%E6%94%B9%E4%BB%A3%E7%A0%81) - 一些冷门功能

## 首次使用要点
容易被用户忽略的地方：
* 浏览器需要同时安装用户脚本和用户样式。
* 必须启动持续的Aria2-RPC服务。
* 第一次使用脚本需要添加方案。
* 进入下载窗口需要先点击“他的作品”获取数据。

## 科学访问P站

* ### 使用代理的方法
  如果你使用浏览器代理扩展访问P站，推荐使用自动切换模式，并订阅规则列表(AutoProxy格式）  
  `https://github.com/gfwlist/gfwlist/raw/master/gfwlist.txt`  
  建议不要使用全局代理模式，**使用全局代理会导致无法连接本地路径的Aria2**。使用全局代理时请在代理规则里排除`localhost`和`127.0.0.1`。  

* ### nginx反向代理访问方法
  **注：此方法为热心网友提供，本项目不对此方法提供技术支持与安全认证。** 
  1. 从[这里](https://github.com/mashirozx/Pixiv-Nginx)下载已经配置好的nginx
  1. 安装里面的ca证书，放在受信任的机构或者个人里
  1. 将系统的hosts替换成里面的，并把`210.129.120.50   app-api.pixiv.net`改成`127.0.0.1  app-api.pixiv.net`
  1. 启动nginx，然后就可以访问p站了。

* ### 使用HOSTS的方法
  **目前本方法已失效**  
   以前有添加hosts的方式，不使用代理也能访问P站。([如何修改hosts文件？](https://jingyan.baidu.com/article/b907e627d86be046e6891c41.html))  
  需正常使用本程序一定要将P站手机APP使用到的域名解析添加进hosts，网上一些P站的hosts条目仅包含桌面版，导致无法登陆本程序。  
  验证方法：尝试访问[app-api.pixiv.net](https://app-api.pixiv.net/)和[oauth.secure.pixiv.net](https://oauth.secure.pixiv.net/auth/token)这两个网址看是否有返回内容，如果不能连接说明hosts未能正确添加。
```shell
# P站开始
210.129.120.44 pixiv.net
210.129.120.43 www.pixiv.net
210.129.120.41 accounts.pixiv.net
210.129.120.44 touch.pixiv.net
210.140.131.145 source.pixiv.net
210.140.131.145 imgaz.pixiv.net
210.129.120.43 app-api.pixiv.net
210.129.120.41 oauth.secure.pixiv.net
# 下面这三个目前好像还可以解析，暂时不用添加到hosts
# 210.140.131.159 d.pixiv.org
# 210.140.92.140 pixiv.pximg.net
# 210.140.92.134 i.pximg.net
# P站结束
```

#### 域名解析查询网站
以上域名可能有多个IP地址解析（多个服务器），可以按访问速度选择其他更快的IP。你可以自己查询域名对应的其他IP，但不能用国内的IP查询，因为会返回错误结果。

附上数个国外查询网站
* http://ipaddress.com/
* https://www.site24x7.com/find-ip-address-of-web-site.html
* http://whois.domaintools.com/