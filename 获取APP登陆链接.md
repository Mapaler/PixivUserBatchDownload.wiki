* [自动获取链接](#使用程序自动获取)
* [手动获取链接](#手动获取)
## 使用程序自动获取
> 由于我的水平就这么点，目前仅用 C# 写了一个 Windows 系统的程序。欢迎其他跨平台大佬编写其他系统的程序。
1. 下载 [Pixiv 登陆重定向捕获程序](resource/Pixiv_Login_Redirect_Capture.zip)，解压后运行。
1. 注册 pixiv 私有协议。  
![访问官方登陆页面](images/Login/exe_register.png)
1. 在 PUBD 选项窗口内点击登录，访问官方登陆页面。  
![访问官方登陆页面](images/Login/visit_login_page.png)
1. 按网页提示登陆，直到网页加载完毕。
1. 选择使用该程序打开 pixiv 链接。
	<details>
	<summary>
	
	![][icon-firefox]火狐</summary>

	点击“选择应用程序”，选择本程序打开链接  
	![火狐，打开链接](images/Login/exe_open_firefox.png)
	</details>
	<details>
	<summary>

	![][icon-chrome]Chrome/Edge 等 Chromium系
	</summary>

	选择打开本程序  
	![Chrome，打开链接](images/Login/exe_open_chrome.png)
	</details>

1. 稍等，程序启动后便会显示 APP 登陆链接。  
![火狐，打开链接](images/Login/exe_opened.png)
1. 尽快复制粘贴到 PUBD 登陆窗口内，点击**登陆**。如果链接过期，登陆会出错。
1. 如果不再使用，可以注销本程序对 pixiv 私有协议的绑定, 之后可以自行删除本程序。

## 手动获取
1. 在 PUBD 选项窗口内点击登录，访问官方登陆页面。  
![访问官方登陆页面](images/Login/visit_login_page.png)
1. 切换到新打开的登陆窗口，按 **F12** 打开开发者工具，或者从浏览器菜单打开。
1. 切换到 **网络/Network** 选项卡
	<details>
	<summary>
	
	![][icon-firefox]火狐</summary>

	选择筛选 **HTML**  
	![火狐，选择HTML](images/Login/network_firefox.png)
	</details>
	<details>
	<summary>

	![][icon-chrome]Chrome/Edge 等 Chromium系
	</summary>

	选择筛选 **文档/DOC**  
	![Chrome，选择DOC](images/Login/network_chrome.png)
	</details>
1. 按网页提示登陆，直到网页加载完毕。
1. 查看最后一个访问网址的 **响应头/Response Headers** 内的 **Location**
	<details>
	<summary>
	
	![][icon-firefox]火狐</summary>

	选择筛选 **HTML**  
	![火狐，找到重定向地址](images/Login/Response_Headers_firefox.png)
	</details>
	<details>
	<summary>

	![][icon-chrome]Chrome/Edge 等 Chromium系
	</summary>

	选择筛选 **文档/DOC**  
	![Chrome，找到重定向地址](images/Login/Response_Headers_chrome.png)
	</details>
1. 得到类似`pixiv://account/login?code=xxxxxx&via=login`的地址。
1. 尽快复制粘贴到 PUBD 登陆窗口内，点击**登陆**。如果链接过期，登陆会出错。

[icon-firefox]: https://www.mozilla.org/media/img/favicons/firefox/browser/favicon.f093404c0135.ico
[icon-chrome]: https://www.chromium.org/_assets/customLogo.png