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

## 首次使用容易被用户忽略的地方
* 必须启动持续的Aria2-RPC服务。
* 第一次使用脚本需要在设置里登陆和添加下载方案。（P站曾经可以不登陆，现在必须登录）
* 进入下载窗口需要先点击“他的作品”获取数据，或在设置里勾选自动分析。

## 快速视频教程
* [电脑端教程](//www.bilibili.com/video/BV1kx411U7oA/)
* [安卓端教程](//www.bilibili.com/video/BV11t4y1Q71Z/)

## 科学访问P站
### 使用代理的方法
如果你使用浏览器代理扩展访问P站，推荐使用自动切换模式，并订阅规则列表  
`https://github.com/gfwlist/gfwlist/raw/master/gfwlist.txt`(AutoProxy 格式)  
一般不使用全局代理模式，**使用全局代理会导致无法连接本地/局域网 IP 的 Aria2**。确需使用全局代理时，请在代理规则里排除`localhost`和`127.0.0.1`。  
#### Aria2 也使用代理访问来加速下载
2021年1月24日 经网友提醒，`i.pximg.net`可能也已经被墙，所有图片 Aria2 下载失败。  
需为 Aria2 也设置代理服务器，请见 [Aria2 通过代理下载](Aria2%e9%80%9a%e8%bf%87%e4%bb%a3%e7%90%86%e4%b8%8b%e8%bd%bd)

### nginx反向代理访问方法
**注：此方法为热心网友提供，本项目不对此方法提供技术支持与安全认证。** 
1. 从[这里](https://github.com/mashirozx/Pixiv-Nginx)下载已经配置好的nginx
1. 安装里面的ca证书，放在受信任的机构或者个人里
1. 将系统的hosts替换成里面的，并把`210.129.120.50   app-api.pixiv.net`改成`127.0.0.1  app-api.pixiv.net`
1. 启动nginx，然后就可以访问p站了。
#### 附上数个国外域名解析查询网站
* http://ipaddress.com/
* https://www.site24x7.com/find-ip-address-of-web-site.html
* http://whois.domaintools.com/