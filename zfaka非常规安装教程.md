# 对于无法正常安装的用户来说,可以参考这篇文章进行强制安装,也叫暴力安装;

> 1.安装数据库,打开phpmyadmin之类数据库管理工具,直接导入 /install/faka.sql

> 2.修改程序数据库连接配置

> 2.1 /conf/application.ini.new 修改为 /conf/application.ini

> 2.2 修改/conf/application.ini以下内容,改为你自己的数据库连接设置

* READ_HOST = 127.0.0.1
* READ_PORT = 3306
* READ_USER = faka
* READ_PSWD = '123456'
* WRITE_HOST = 127.0.0.1
* WRITE_PORT = 3306
* WRITE_USER = faka
* WRITE_PSWD = '123456'
* Default = faka
> 3 锁定安装 在/install/目录下,创建install.lock文件,并写入当前版本号