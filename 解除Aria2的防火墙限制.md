如果启动Aria2时，没有让防火墙允许对Aria2的访问，那么将会出现无法连接Aria2的问题。  
![首次问询](https://raw.githubusercontent.com/wiki/Mapaler/PixivUserBatchDownload/images/FireWall/FireWallFirstAsk.png)

如果已经被阻止，那么请使用如下流程来允许
1. 在开始菜单搜索`允许应用通过 Windows 防火墙`（打开开始菜单直接输入或者粘贴就行，Win10输入框是隐藏的）  
![开始菜单搜索](https://raw.githubusercontent.com/wiki/Mapaler/PixivUserBatchDownload/images/FireWall/SearchAllowInStartMenu.png)  
或者通过`控制面板 → Windows 防火墙 → 允许应用通过 Windows 防火墙`打开  
![控制面板打开](https://raw.githubusercontent.com/wiki/Mapaler/PixivUserBatchDownload/images/FireWall/SearchAllowInControlPanel.png)
1. 首先授权更改设置，然后找到aria2c打勾，最后确定  
![控制面板打开](https://raw.githubusercontent.com/wiki/Mapaler/PixivUserBatchDownload/images/FireWall/AllowAria2.png)