ACE PHP SDK使用指南
=====================

文档目录
----------------------
1. 导览
2. [[ACE关系型数据库服务|ace-php-sdk-guide-mysql]]
3. [[ACE持久存储服务|ace-php-sdk-guide-storage]]
4. [[ACE缓存服务|ace-php-sdk-guide-cache]]
5. [[ACE页面抓取服务|ace-php-sdk-guide-curl]]

一.总入口
----------------------

类Alibaba为所有ACE PHP SDK的总入口。
通过 Alibaba::应用SDK名 来初始化相关SDK。

以开发存储和数据库为例：
```php
$storage = Alibaba::Storage('从控制台设置的别名');
$mysql   = Alibaba::Mysql();
```
所有ACE PHP SDK的模块调用方式都可以用以上方式完成。

二.传参
----------------------
有的SDK模块允许在获取实例时传参，有的允许在使用时传参。
以OSS和RDS为例：

```php
$storage = Alibaba::Storage('从控制台设置的别名');
$mysql   = Alibaba::Mysql('mysql');
```

这里的参数可以传也可以省略，开放存储如果不传参，则会使用默认值进行连接。
数据库SDK如果不传参则默认返回mysqli的实例。
如果传入mysql则返回mysql的连接句柄。

当然，具体情况详见相关模块的细节。

三.调用接口取得SDK模块的返回值
----------------------

不同的SDK模块的返回值是不一样的，具体返回值详见相关模块文档。