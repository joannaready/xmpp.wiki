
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
* 3. 在终端中运行`sudo vi /etc/apache2/httpd.conf`，打开Apache的配置文件修改如下内容：
     
     3.1修改两个目录：
        DocumentRoot "/Library/WebServer/Documents"
        <Director "/Library/WebServer/Documents">
     为自己的安装目录：/Users/[用户名]/Sites/
     如我的是：
        DocumentRoot "/Users/qiaoxingxing/Sites"
        <Director "/Users/qiaoxingxing/Sites">
     3.2修改 Apache 目录：
      Options indexes(新添加) FoliiowSymLinks Multiviews
      如果没有的话无法正常访问，添加 Indexes 选项可以允许浏览器目录
* 4. 运行“sudo cp /etc/php.ini.default /etc/php.ini”，模块这样就可以通过php.ini来配置PHP的功能：
    4.1 找到：`#LoadModule php5_module libexec/apache2/libphp5.so'，点击 i 变换为 insert模式，把前面的#号去掉，esc 退出编辑模式，保存并退出vi（在命令行输入:wq）。
* 5. 启动 Apache
   5.1 运行`sudo apachectl -k start`，启动Apache，这样PHP就可以用了.浏览器输入：localhost
   5.2 配置变更后重启`sudo apachectl  -k restart`重启，刷新浏览器就可以使用 PHP 了。