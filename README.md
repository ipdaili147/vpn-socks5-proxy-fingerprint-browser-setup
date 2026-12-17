# 如何配置VPN,在指纹浏览器上使用Socks5 IP？

市面上购买的许多Socks5代理IP无法直接在中国大陆访问，因此您需要先配置代理工具。在此推荐使用xxyun，下载地址为:[https://xxyun.ai](https://xxyun.ai)。

请注意：xx云构建链式代理不是很稳定，无法稳定的通过链式代理方式连接Socks5 IP。它仅支持通过指纹浏览器使用Socks5IP，需要构建双层代理的情况下不建议使用XX云。

## 1.指纹浏览器配置过程

### 1.1.打开xxyun全局代理并打开连接

<p align="center">
  <img src="/assets-1/图片1.png" alt="XX云 TUN 模式设置界面" width="80%">
</p>

### 1.2. 点击设置选择tun模式：

【tun模式；所有系统流量强制走代理，稳定全局状态】

注：部分用户首次使用需要下载tun服务

<p align="center">
  <img src="/assets-1/图片2.png" alt="点击设置选择tun模式" width="80%">
</p>

### 1.3 指纹浏览器操作

（以比特指纹浏览器为例）

<p align="center">
  <img src="/assets-1/图片3.png" alt="指纹浏览器操作" width="80%">
</p>

### 1.4 如何输入自己代理信息（以我自行购买的为例）

<p align="center">
  <img src="/assets-1/图片4.png" alt="如何输入自己代理信息" width="80%">
</p>

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为主机，第二个冒号前为端口，第三个冒号前为账号，剩下的就是密码了。

### 1.5 如何判断自己是否链接上ip

<p align="center">
  <img src="/assets-1/图片5.png" alt="如何判断自己是否链接上ip" width="80%">
</p>

当您按照正确格式进行输入点击代理检测出现下方绿色信息，并且显示ip跟您购买的出口ip一致，那就是配置成功了

### 相关推荐

了解更多关于 vpn配置/代理IP设置等，如 安卓手机、苹果手机、v2rayN 等操作，可以看下面这篇文档：

[https://ipdaili147.github.io/proxy-docs/#/](https://ipdaili147.github.io/proxy-docs/#/)
