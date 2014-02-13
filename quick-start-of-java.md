Java应用快速开发指南
===================================

本开发手册以一个名为`Hello ACE`的工程为例，详细介绍基于`ACE`的`Java Web`应用开发和部署过程。

演示内容：

1. 基于`JSP` & `Servlet`提供网络服务
1. 数据持久化
1. 静态文件访问
1. 在`ACE`中使用阿里云其他产品

开发环境准备
=======================

1. 下载`ACE`的本地应用容器，解压到本地。
1. 安装`JDK`，推荐`1.6+`。
1. 安装`maven`，推荐`2.2.1`。示例工程都以maven为项目构建和管理工具。

创建项目
=======================

1. `ACE`的`Java`应用程序使用标准的`JSP` & `Servlet`在容器中运行，对外提供网络服务，用户可以使用任意开发工具进行创建。
1. 配置工程的依赖包  
在示例工程中，使用`maven`进行依赖管理，请在`pom.xml`中添加ACE仓库地址：<http://acesdk.github.io/repo>  
```xml
<project>
    <repositories>
        <repository>
            <id>acesdk-repository</id>
            <name>Ace Sdk Repository</name>
            <url>http://acesdk.github.io/repo</url>
        </repository>
    </repositories>
<project>
```  
如果使用其他云产品，请在`pom.xml`添加相应`SDK`的依赖：  
```xml
<dependency>
      <groupId>com.alibaba.appengine</groupId>
      <artifactId>services-api</artifactId>
      <version>1.0.1</version>
      <scope>provided</scope>
</dependency>
```  
完整`POM`文件示例见：[ace-java-demo](https://github.com/AliCloudEngine/ace-java-demo)工程的[pom.xml](https://github.com/AliCloudEngine/ace-java-demo/blob/master/pom.xml)。

编译打包
=======================

在工程目录下执行下面的命令：

```bash
mvn install
```

会在`target`目录下生成应用的`war`文件。

发布应用
=======================

本地调试和模拟运行
----------------------

线下开发`SDK`提供本地调试和模拟运行，下载地址：[`ace-container.tar.gz`](http://oss.aliyuncs.com/sdk-container/ace-container.tar.gz)。

使用方法：

1. 解压之前下载的对应的`ace-container.tar.gz`文件，它其实就是我们的应用服务器（`Tomcat`容器）。
2. 打包你的web应用代码（`war`包），放到`ace-container\webapp\`目录下。
3. 运行`ace-container\bin\startup.bat(sh)`启动容器。
4. 访问`127.0.0.1:8080\你应用的名称\页面地址`，访问你的页面。

注意的问题：

1. 日志请输出到`${catalina.base}`的`log`目录下（`tomcat`的`log`目录）。
1. 目前禁止写本地文件，请使用`StoreService`。

本地调试和模拟运行通过后，就可以把`war`文件上传`ACE`并执行部署了。

登录管理控制台
----------------------

打开`ACE`的管理控制台（需要以`aliyun`账号登录）：<http://ace.console.aliyun.com>  

如果你还没有开通`ACE`，目前需要获取先获取邀请码，并输入您收到的邀请码：  
[[37-invite-code.png]]

创建应用
----------------------
* 应用名称： 方便管理应用, 对应用命名；
* 二级域名： 此二级域名为`ACE`全局唯一的命名，需要慎重考虑；
* 开发语言： `ACE`支持`Java`和`PHP`两种语言，请选择您所使用的开发语言；
* 模式: **单实例**意味着您的应用只有一个运行实例；**集群模式**表示您的应用会有多个运行实例，在一段时间内，其中任意一个运行实例的宕机并不影响基本访问；
* 弹性策略： 当您的应用负载过高或其它不可用故障时，弹性策略会自动增加运行您应用的运行实例的资源，以满足正常访问要求；

[[37-create-app.png]]


上传`war`文件
----------------------

进入“版本管理”页，点击“创建版本”，上传代码包；

上传成功后，点击“发布”。
[[37-upload-war.png]]

查看应用状态
----------------------

发布过程中：  
[[37-deploying.png]]

发布成功：  
[[37-deployed.png]]

验证应用可用
----------------------

通过通过二级域名访问主页验证    
[[37-access-app.png]]

开发实战
=======================

使用Servlet & JSP
---------------------------

和普通`Java Web`应用一样。

完整示例见：[ace-java-demo](https://github.com/AliCloudEngine/ace-java-demo)工程的

- 编写`JSP`：[HelloAce.jsp](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/webapp/HelloAce.jsp)
- 编写`Servlet`：[HelloAce.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/HelloAce.java)
- 配置`web.xml`文件：[web.xml](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/webapp/WEB-INF/web.xml)

使用web框架
---------------------------

`ACE`不限制用户使用主流`Web`框架（如：`Spring`、`hibernate`、`struts`等）进行开发，使用方式请用户参考相关框架的官方文档。

标识静态资源（推荐）
---------------------------

为了提供请求的响应效率，`ACE`支持将静态资源类文件（如`js`、`css`、`jpg`等）标识出来单独处理。

例如：对于样式表文件`demo.css`，希望作为静态文件处理。请在`ace4j-meta.xml`文件中添加以下配置：

```xml
<resource include="/css/demo.css">
```

完整示例见： [ace4j-meta.xml](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/webapp/WEB-INF/ace4j-meta.xml)

更详细的`ace4j-meta.xml`文件用法将在后续推出的章节中介绍。

使用扩展服务
=======================

MySQL服务
---------------------------

先开通MySQL服务，设置root密码后开通：  
[[37-create-rds.png]]

开通后显示您的MySQL实例（地址）, 数据库名和帐户名：  
[[37-db-info.png]]    
注意：更多信息和设置请点击进入“数据库控制台”。

设置数据库配置，以`datasource`为例：

假设库名为`ace_demo`，用户名为`ace_demo_user`，密码为`ace_demo_pw`。

```bash
database.driverClassName=com.mysql.jdbc.Driver
database.url=jdbc:mysql://acedemo.mysql.rds.aliyuncs.com:3306/ace_demo
database.userName=ace_demo_user
database.password=ace_demo_pw
```

缓存服务
---------------------------

通过管理控制台创建一个缓存空间（假设名称为`ace_demo`）
[[37-create-cache.png]]

在代码中获取缓存的`Client`，通过Client操作缓存空间，进行数据存取。

```java
CacheService cacheService = CacheServiceFactory.getCacheService("ace_demo");
String key = "key1";
String value = "cache-value";
cacheService.put(key, value);
String get = (String) cacheService.get(key);
```

完整示例见： [CacheServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/CacheServiceDemo.java)

存储服务
---------------------------

创建一个名称为“test”的储存空间：  
[[37-create-store.png]]

修改访问权限: 是为了让其它人可以通过链接访问到您的存储空间：  
[[15-store-privilege.png]]

说明：
当前存储空间名称为`test`, 在此空间下有一个`1.jpg`的图片, 那么用户可以通过`http://test.oss.aliyuncs.com/1.jpg`直接访问到。  
即映入成访问`URL`的规则是 `http://<空间名>.oss.aliyuncs.com/<文件路径>`。

在代码中获取存储的 Client（相应代码在servlet类HelloAce中），通过Client进行数据存取：

```java
StoreService storeService = StoreServiceFactory.getStoreService("test");
String testText = "TestTest";
storeService.saveTextFile(testText, "/test.txt");
String getText = storeService.getTextFile("/test.txt");
```

完整示例见： [StoreServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/StoreServiceDemo.java)


页面抓取服务
---------------------------

使用示例：

```java
FetchUrlService fetchUrlService = FetchUrlServiceFactory.getFetchUrlService();  

// GET方法
String content_get  = fetchUrlService.get("http://www.taobao.com");  
System.out.println(content_get);  

// POST方法
Map parameters=new HashMap();                
parameter.put("a", "aaa");    
parameter.put("b", "bbb");
parameter.put("c", "ccc"); 
parameter.put("d", "ddd");
String content_post  = fetchUrlService.post("http://www.taobao.com",parameters);  
System.out.println(content_post);  
```

完整示例见： [FetchUrlServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/FetchUrlServiceDemo.java)

定时任务服务
------------------

创建一个定时任务：  
[[15-create-timer.png]]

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

使用日志服务
---------------------------

配置`log4j.properties`文件：

```bash
# This is the configuring for logging displayed in the Application Server
log4j.rootLogger = DEBUG,ace4jOlsLocalAppender
#ace4j log appender
log4j.appender.ace4jOlsLocalAppender=com.ace4j.openservices.ace4j.sdk.log4j.Ace4jLogAppender
log4j.appender.ace4jOlsLocalAppender.layout=org.apache.log4j.PatternLayout
log4j.appender.ace4jOlsLocalAppender.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss,SSS}%-5p[%-c]%m%n
log4j.appender.ace4jOlsLocalAppender.Threshold=DEBUG
```

完整示例见： [log4j.properties](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/resources/log4j.properties)

在代码中输出日志：

```java
logger.debug("log debug: Hello Ace!");
logger.warn("log warn: Hello Ace!");
logger.info("log info: Hello Ace!");
logger.error("log error: Hello Ace!");

System.out.println("system out: Hello Ace!");
System.err.println("system err: Hello Ace!");
```

完整示例见： [LogServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/LogServiceDemo.java)

通过管理控制台可以查看到应用输出日志，也可以进行下载。*注意*：可能会有10秒到2分钟的延迟。  
[[37-view-log.png]]