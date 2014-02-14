ACE关系型数据库服务
================

一.模块
----------------
模块名：Mysql

二.简介
----------------
关系型数据库服务（Relational Database Service，简称RDS）是一种稳定可靠、可弹性伸缩的在线数据库服务。RDS采用即开即用方式，兼容MySQL、SQL Server两种关系型数据库，并提供数据库在线扩容、备份回滚、性能监测及分析功能。

ACE使用RDS作为MySQL的替代产品，支持MySQL语法和协议的情况下性能倍增，内网互通避免网络瓶颈。

三.方法与示例
----------------
__construct(string $driver, string\|false $singleton_key)
本SDK只有一个构造方法直接供外部调用。
通过本方法可以返回一种数据库驱动的实例或连接句柄。

### 参数

**$driver**
传入的值是要返回的客户端的类型，能传入的值只有3种：mysql、mysqli、pdomysql

**$singleton_key***
string|boolean false
如果传入任意字符串，则生命周期内下次调用也传相同的字符串时，返回之前所使用的实例，避免不必要的开销。
返回新的连接实例则不传或者传false。

### 示例
Alibaba::Mysql('pdomysql', false);

h5. 当传入mysqli或者不传参的时候
```php
Alibaba::Mysql();
Alibaba::Mysql('mysqli');
Alibaba::Mysql('mysqli', 'singleKey');
```
上例将返回mysqli的实例，类型详见[Mysqli](http://cn2.php.net/manual/zh/mysqli.construct]php)。
如上例所示，如果返回mysqli实例时{*}可以传入第2个参数*，这个参数默认为false，表示创建一个新的实例(新的数据库连接)，而传入任何字符串则将以该字符串作为键来返回唯一实例，避免重复建立连接。