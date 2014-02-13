PHP应用快速开发指南
===================================

创建应用
=====================

* 应用名称： 方便管理应用, 对应用命名；
* 二级域名： 此二级域名为`ACE`全局唯一的命名，需要慎重考虑；
* 开发语言： `ACE`支持`Java`和`PHP`两种语言，请选择您所使用的开发语言；
* 模式: **单实例**意味着您的应用只有一个运行实例；**集群模式**表示您的应用会有多个运行实例，在一段时间内，其中任意一个运行实例的宕机并不影响基本访问；
* 弹性策略： 当您的应用负载过高或其它不可用故障时，弹性策略会自动增加运行您应用的运行实例的资源，以满足正常访问要求；

[[15-create-app.png|width=384px]]

创建版本
=====================

在创建应用成功后出现：  
[[15-create-version.png|width=256px]]

点击“上传应用”, 进入“版本管理”界面：   
[[15-update-app.png|width=256px]]

这边我们新用户表示暂时没有其它版本的代码可以复制, 选择“以后再提交代码”, 最后在版本管理界面中出现刚刚创建好的默认代码版本：  
[[15-create-svn.png|width=284px]]

[[15-code-version.png|width=768px]]

上传代码
=====================

在创建好版本后, 您可以使用任意`svn`工具上传代码, 对于`Windows`用户, 可以使用`TortoiseSVN`, 下载地址: <http://tortoisesvn.net/downloads.zh.html>, 安装完成后, 创建一个空目录, 右击鼠标导出(`SVN Checkout`)：  
[[15-svn-co.png|width=256px]]

输入版本管理中的`SVN`地址：  
[[15-svn-addr.png|width=320px]]

正常情况下, 会要求输入您的`svn`用户名/密码, 您可以在“版本管理”面板的下方查看您的用户名, 第一次使用时请修改您的`svn`密码：  
[[15-svn-passwd.png|width=320px]]

代码导出后, 您可以看到默认的根目录下有一个`webroot`目录, 以及目录中的`index.php`文件。在此之后, 对于新增的代码文件时需要通过右击文件, 弹出菜单的 “SVN add” 操作来添加：代码导出后, 您可以看到默认的根目录下有一个`webroot`目录, 以及目录中的`index.php`文件。在此之后, 对于新增的代码文件时需要通过右击文件, 弹出菜单的 “SVN add” 操作来添加：  
[[15-svn-add.png|width=256px]]

然后再进行“SVN Commit” 操作, 正式提交到`ACE SVN`上：  
[[15-svn-ci.png|width=256px]]

在“版本管理”界面中, 可提交代码后自动部署, 可点击“开启”, 在本地提交的代码就会在当前应用自动部署生效：  
[[15-version-deploy.png|width=160px]]

发布应用
=====================

“启动预览” 功能可以在发布前先查看应用站点的情况, 类似预发布功能；

“发布” 功能即相当于应用站点正式上线, 在发布当前版本上线后, 您可根据具体情况随时点击“重新发布”重启您的应用：  
[[15-code-version.png|width=768px]]

访问应用
=====================

使用您创建应用时填写的二级域名( http://您的二级域名.aliapp.com )直接在浏览器上打开访问您的应用。

使用扩展服务
=====================

获取扩展服务
------------------

### 初始化服务SDK

通过`Alibaba::`应用`SDK`名，来初始化相关服务的`SDK`。
以存储服务为例：
```php
$storage = Alibaba::Storage('存储空间名称');
```
### 传入参数

有的`SDK`模块允许在获取实例时传入参数，有的允许在使用时传入参数。
以存储服务为例：

```php
$storage = Alibaba::Storage('存储空间名称'); //使用指定的存储空间
$storage = Alibaba::Storage(); //使用默认系统默认的存储空间
```

具体情况详见相关扩展服务的详细说明。

缓存服务
------------------

在控制台创建一个名称为`mycached`的缓存空间：  
[[15-create-cache.png|width=384px]]

在代码中使用`mycached`：

```php
Alibaba::Cache('mycached')->add('key1', time());
Alibaba::Cache('mycached')->set('key2', time());
 
$array = array(
    'key1', 'key2'
);
$values = Alibaba::Cache('mycached')->get($array);
$values = Alibaba::Cache('mycached')->get('key1');
print_r($values);
```

MySQL服务
------------------

先开通`MySQL`服务，设置`root`密码后开通：  
[[15-create-mysql.png|width=256px]]

开通后显示您的`MySQL`实例(地址)，数据库名和帐户名：  
[[15-mysql-info.png|width=256px]]

注意：更多信息和设置请点击进入“数据库控制台”。

定时任务服务
------------------

创建一个定时任务：  
[[15-create-timer.png|width=640px]]

说明：

* 执行的`URL`： 为当前应用中的某个已存在的`URL`。
* 时间规则： 可参考`Quartz`的`crontab`的规则。   
做了特殊的限制，不允许用户对秒级字段进行设置。因此合法的最小调度单位为分钟（例如：`* * * * ?`表示每分钟0秒的时候执行；这相当于在`Quartz cron`中表达式的最左处拼上一个`0 `字段。注意`?`号是因为日和周几有可能冲突，所以日和周几不能同时为`*`，两个只能有一个`*`，有一个`?`）。  
例子：    
`30 20 * * ?` 每晚的`20:30`执行  
`*/2 * * * ?` 每2分钟0秒执行  
`*/5 * * * ?` 每5分钟0秒执行  
`30 0 * * ?` 每天凌晨0点30分0秒执行  
`0 * * * ?` 每小时0分0秒执行
* 手工触发直接在控制台发起一次任务调用。

页面抓取服务
------------------

在代码中使用页面抓取服务实例：

### GET请求

```php
// 以下实例为最简单的页面GET请求，两种写法等价。
$curl = Alibaba::Curl('http://www.aliyun.com/', 'get'); // 第一种写法，指定get方法
var_dump($curl);

$curl = Alibaba::Curl('http://www.aliyun.com/'); // 不指定方法，系统默认方法为get
var_dump($curl);

// 如果GET请求时传递了$data，则$data为GET请求中的参数，上例所请求的地址将是： http://www.aliyun.com/?test=123
$curl = Alibaba::Curl('http://www.aliyun.com/', 'get', array('test'=>123));
var_dump($curl);
```

### POST请求

```php
// POST请求需要至少传递2个参数：
$curl = Alibaba::Curl('http://www.aliyun.com/', 'post');

// 如果传递了$data，则$data为POST的内容。
$curl = Alibaba::Curl('http://localhost/test/redirect.php', 'post', array('test'=>123));
```

存储服务
------------------

创建一个名称为`test`的储存空间：  
[[15-create-store.png|width=512px]]

修改访问权限: 是为了让其它人可以通过链接访问到您的存储空间：  
[[15-store-privilege.png]]

说明：
当前存储空间名称为`test`, 在此空间下有一个`1.jpg`的图片, 那么用户可以通过`http://test.oss.aliyuncs.com/1.jpg`直接访问到。  
即映入成访问`URL`的规则是 `http://<空间名>.oss.aliyuncs.com/<文件路径>`。

代码示例：

```php
// 指定一个存储空间：
$storage  = Alibaba::Storage('test');
$res = $storage ->saveText("_the_test_case_key", "anything", -11);
echo '通过文本上传文件:';
var_dump($res);
 
echo '检查文件是否存在:';
$res = $storage ->fileExists("显然不存在的object");
var_dump($res);
$res = $storage ->fileExists("_the_test_case_key");
var_dump($res);
 
echo '取得meta信息:';
$res = $storage ->getMeta("_the_test_case_key");
var_dump($res);
 
echo '通过本地文件上传文件:';
$res = $storage ->saveFile("_the_test_case_key", "./1.txt");
var_dump($res);
 
echo '拷贝文件（预期成功）:';
$res = $storage ->move("_the_test_case_key", "_the_test_case_key_1");
var_dump($res);
 
echo '删除:';
$res = $storage ->delete("_the_test_case_key");
var_dump($res);
 
echo '移动文件（预期失败）:';
$res = $storage ->move("_the_test_case_key", "_the_test_case_key_1");
var_dump($res);
 
echo '获取:';
$res = $storage ->get("_the_test_case_key_1");
var_dump($res);
 
echo '删除:';
$res = $storage ->delete("_the_test_case_key_1");
```