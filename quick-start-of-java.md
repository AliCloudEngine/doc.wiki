Quick Start of Java
=======================

本开发手册以一个名为`Hello ACE`的工程为例，详细介绍基于`ACE`的`Java Web`应用开发和部署过程。

演示内容：

1. 基于`JSP` & `Servlet`提供网络服务
1. 数据持久化
1. 静态文件访问
1. 在`ACE`中使用阿里云其他产品

本地开发环境准备
=======================

1. 下载`ACE`的本地应用容器，解压到本地
1. 安装`JDK`，推荐`1.6+`
1. 安装maven，推荐`2.2.1`。以下示例工程都以maven为项目构建和管理工具。

创建项目
=======================

1. `ACE`的`Java`应用程序使用标准的`JSP` & `Servlet`在容器中运行，对外提供网络服务，用户可以使用任意开发工具进行创建。
1. 配置工程的依赖包  
在示例工程中，使用maven进行依赖管理，请在`pom.xml`中添加ACE仓库地址：<http://acesdk.github.io/repo>  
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

Web服务开发
=======================

使用Servlet & JSP
---------------------------

和普通`Java Web`应用一样。

完整示例见：[ace-java-demo](https://github.com/AliCloudEngine/ace-java-demo)工程的

- `JSP`：[HelloAce.jsp](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/webapp/HelloAce.jsp)
- `Servlet`：[HelloAce.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/com/alibaba/ace/demo/HelloAce.java)
- [web.xml](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/webapp/WEB-INF/web.xml)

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

使用RDS服务（数据库）
---------------------------

1. 开通`RDS`服务，方式如下：
    1. 通过阿里云官网购买独享型的`RDS`实例；
    2. 使用`ACE`免费提供的共享型`MySQL`实例；
1. 通过`RDS`用户控制台获取`RDS`实例的外连接地址、用户和密码。（假设库名为`ace_demo`，用户名为`ace_demo_user`，密码为`ace_demo_pw`）  
[[rds-create.png]]
1. 设置数据库配置，以`datasource`为例：

```bash
database.driverClassName=com.mysql.jdbc.Driver
database.url=jdbc:mysql://acedemo.mysql.rds.aliyuncs.com:3306/ace_demo
database.userName=ace_demo_user
database.password=ace_demo_pw
```

使用Cache服务(缓存)
---------------------------

通过管理控制台创建一个命名空间（假设命名空间名称为`ocsDemo`）  
[[cache-create.png]]

在代码中获取`Cache Client`（相应代码在`servlet`类`HelloAce`中），通过`Client`操作命名空间，进行数据存取。

```java
CacheService cacheService = CacheServiceFactory.getCacheService();
String key = "key1";
String value = "cache-value";
cacheService.put(key, value);
String get = (String) cacheService.get(key);
```

完整示例见： [CacheServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/com/alibaba/ace/demo/service/CacheServiceDemo.java)

使用Store服务(存储)
---------------------------

在代码中获取`Store Client`，通过`Client`创建`Store`实例，进行数据存取。

```java
StoreService storeService = StoreServiceFactory.getStoreService();
String testText = "TestTest";
storeService.saveTextFile(testText, "/test.txt");
String getText = storeService.getTextFile("/test.txt");
```

完整示例见： [StoreServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/com/alibaba/ace/demo/service/StoreServiceDemo.java)

上传部署应用
---------------------------

本地调试和模拟运行通过后，就可以把`war`文件上传`ACE`并执行部署了:

1. 打开`ACE`的管理控制台（需要以`aliyun`账号登录）：<http://ace.console.aliyun.com>  
输入您收到的邀请码  
[[invite-code.png]]
1. 创建APP  
[[app-create.png]]
1. 上传`war`文件  
[[upload-war.png]]
1. 执行部署  
[[app-deploy.png]]
1. 部署成功  
[[start-app.png]]
1. 通过通过二级域名访问主页验证  
[[access-app.jpg]]

使用日志服务
---------------------------

### 1. 配置`log4j.properties`文件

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

### 2. 在代码中输出日志类

```java
logger.debug("log debug: Hello Ace!");
logger.warn("log warn: Hello Ace!");
logger.info("log info: Hello Ace!");
logger.error("log error: Hello Ace!");

System.out.println("system out: Hello Ace!");
System.err.println("system err: Hello Ace!");
```

完整示例见： [LogServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/com/alibaba/ace/demo/service/LogServiceDemo.java)

### 3. 通过管理控制台可以查看到应用输出日志，也可以进行下载

注意：可能会有10秒到2分钟的延迟。  

[[view-log.png]]