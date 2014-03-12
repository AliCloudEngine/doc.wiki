ACE Java SDK使用指南
===========================

目前包含的服务有：

- `Cache`服务（缓存）
- `Store`服务（文件存储）
- `FetchUrl`服务（Http请求代理）
- `Log`服务（收集日志在ACE控制台上查看）

下面给出服务使的用说明。


服务使用
-----------------------------

在`ACE`的控制台上可以分配服务实例（如缓存服务、存储服务）。

分配的服务实例有一个名称，在应用代码中可以通过对应服务的工厂（`XxxServiceFactory`）来获取服务接口使用。

这样的使用方法应用无需在应用配置各个服务实现的信息。

### Cache服务(缓存)


#### 服务获取

通过`CacheServiceFactory`来获取服务。

示例如下：

```java
// 获取缺省的CacheService
CacheService cacheService1 = CacheServiceFactory.getCacheService();
cacheService1.put("k1", "v1");

// 获取指定的CacheService
CacheService cacheService2 = CacheServiceFactory.getCacheService("namespace2");
cacheService2.put("k2", "v2");
```

#### 使用

- 使用示例参见： [CacheServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/CacheServiceDemo.java)
- `CacheService`的接口文档详见`JavaDoc`： [CacheService](http://alicloudengine.github.io/doc/java-api/1.2.0/com/alibaba/appengine/api/cache/CacheService.html)

### Store服务(存储)

#### 服务获取

通过`StoreServiceFactory`来获取服务。

示例如下：

```java
// 获取缺省的StoreService
StoreService storeService1 = StoreServiceFactory.getStoreService();
// 获取指定的StoreService 
StoreService storeService2 = StoreServiceFactory.getStoreService("namespace2");
```

#### 使用

- 使用示例参见： [StoreServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/StoreServiceDemo.java)
- `StoreService`的接口文档详见`JavaDoc`： [StoreService](http://alicloudengine.github.io/doc/java-api/1.2.0/com/alibaba/appengine/api/store/StoreService.html)

### FetchUrl服务

#### 服务获取

通过`FetchUrlServiceFactory`来获取服务。

```java
FetchUrlService fetchUrlService = FetchUrlServiceFactory.getFetchUrlService();
```

#### 使用

- 使用示例参见： [FetchUrlServiceDemo.java](https://github.com/AliCloudEngine/ace-java-demo/blob/master/src/main/java/ace/demo/service/FetchUrlServiceDemo.java)
- `FetchUrlServiceDemo`的接口文档详见`JavaDoc`： [FetchUrlService](http://alicloudengine.github.io/doc/java-api/1.2.0/com/alibaba/appengine/api/fetchurl/FetchUrlService.html)

使用自己分配服务实例
----------------------------

由`ACE`分配的服务实例，虽然无需配置。

如在应用中要使用在`Aliyun`上自己购买的服务（如`OCS`、`OSS`），`ACE`下使用自己服务方式有：

- 可以独立于`ACE`的方式使用，即不依赖`ACE`的`SDK`和`API`。
- 把服务实例配置到`ACE`的`SDK`中，这样可以和`ACE`分配的服务实例一样，统一走`ACE`的`API`。

通过`ACE`的`SDK`来使用在`Aliyun`上自己购买的服务可以有如下的便利：

- `ACE`的`SDK`更简单统一。
- `ACE`可以把服务实例和应用关联起来，在`ACE`的`Portal`上提供统一查看：【这些功能正在持续开发和加强中】
    - 应用使用了哪些服务实例
    - 服务实例的状态
    - 服务实例的使用量
    - 如果应用出错，可能是哪个服务实例有问题
    - ……

服务实例配置到`ACE`的`SDK`中的方法如下：

在`Class Path`上放置`Properties`配置文件`appengine-service.properties`，文件中给出服务实例的配置信息。

这样使用服务的工厂（`XxxServiceFactory`）来获取服务实例时，会从这个文件中获取实例配置并初始化好实例。

配置文件`appengine-service.properties`的内容和格式示例如下：

```bash
# KV的格式： <服务类型>.<别名>.<属性名>=<属性值>
oss.foo.accessKeyId=ABC123XYZ
oss.foo.accessKeySecret=ABC123XYZ
oss.foo.bucketName=bucket1
```

### 服务实例配置的属性说明

注意，服务类型是个字符串常量，大小写也不要写错。

| 服务类型 | 属性 | 含义 | 必选？ | 备注 |
| ----- | ----- | ----- | ----- | ----- |
| oss  | | | | 购买的`OSS`实例 |
| | endpoint | `OSS endpoint` | 否 | 缺省是`http://oss-internal.aliyuncs.com` |
| | accessKeyId | | 是 | |
| | accessKeySecret | | 是 | |
| | bucketName | bucket名 | 是 | |
| ocs | | | |
| | host | `OCS`地址 | 是 | |
| | port | 端口 | 是 | |
| | username | 用户名 | 是 | |
| | password | 密码 | 是 | |

更多信息
-----------------------------

- [ace-java-demo](https://github.com/AliCloudEngine/ace-java-demo)工程给出使用示例。
- [[Quick Start of Java|quick-start-of-java]]给出上面示例工程的说明（含线上部署）
