
 # 第一篇：服务器搭建

自己开发学习 XMPP 就得自己搭建服务器，所以配置步骤还是挺重要的.

##1.  工具

Mac OS X 内置了Apache 和 PHP，这样使用起来非常方便。需要自己安装 mySql.
我的 OS 版本是 Yosemite 10.10.2版本。
### 主要内容包括：
* 启动Apache
* 运行PHP
* 安装MySQL
* 使用phpMyAdmin
* 配置 Openfire
* 设置虚拟主机
* 启动Apache

## 部署步骤
* 1. 在终端中运行`sudo apachectl start`，再输入帐号密码，这样Apache就运行。默认用户名 `root`,密码是自己设置的本机密码。
* 2. 运行`sudo apachectl －v`，你会看到Mac OS X 10.6.3中的Apache版本号。
     在浏览器中输入“http://localhost”，就可以看到出现一个内容为“It works!”的页面，它位于“/Library（资源库）/WebServer/Documents/”下，这是Apache的默认根目录。