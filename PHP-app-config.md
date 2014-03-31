* svn 根目录下创建一个 app.yaml 文件, 和 webroot 平级
* 以下是配置格式模板，您可以根据需要修改参数，然后去掉配置项前的"#"，保存后生效
* 说明：“#”为注释标记符号，从#至行尾的字符仅作备注用，不会作为配置参数生效
* 该文件最大不得超过 1.6k 字节
* **修改配置文件后, 记得重新部署(如果没有自动部署) + 重启**
* 默认配置
```
tryuri:
  - path: /
    script: /index.php

ossprefix:
  - /ace/app/
```



配置URL重写
==================
* 支持最多配置10个重写规则
* 支持nginx语法，禁用的字符 ';', "\n", "'", '"', '{', '}'
* 不支持重定向到 http(s) 或 $scheme 服务
```
rewrite:
    - url: ^/1.jpg$
      script: /hello.php
```

特殊应用,如: wordpress
* tryuri 不支持正则表达式,只有路径和入口, 请不要写成类似 rewrite 格式
```
tryuri:
    - path: / #如果你的 blog在 /wp下, 请配置 /wp
      script: /index.php #表示uri请求会转发到 /index.php
```


配置目录访问控制
======================
* 列出禁止浏览器访问的/ace/app/webroot/下的目录
* 支持最多配置10个目录，注意请在目录最后加 ”/“，否则认为是前缀匹配
```
deny:
    - /bin/
    - /admin/
```


配置特定目录的IP黑白名单
========================
* 注意allowip 和 denyip 只能配置其中一个
* 最多配置10个路径规则
* 每个规则最多10个IP
* 路径(目录)名只能匹配`^[a-zA-Z0-9/.//-_]+$`
```
denyuri:
    - path: /bin/
      allowip: ['1.1.1.1', '2.2.2.2']
      denyip: ['3.3.3.3', '4.4.4.4']
```

已有的OSS服务引入
============================
ACE 扩展服务中为每个用户创建了基于OSS 的 storage 服务, 
同时也支持外部 OSS 配置引入, 用于支持分布式读写
```
oss_id: access _key   #请填写阿里云用户中心->安全认证中生效状态的access _key
oss_secret: secret_key  #请填写access_key对应的secret_key
oss_bucket: bucket_name  #请指定用于存储文件bucket
```

本地读写同步OSS(storage)
======================
* 配置网络分布式读写的目录 (路径), 请先在ACE"扩展服务"中创建 storage 服务
* 单个文件写入最大字节数不超过4MB，超出限制的文件不予写入
* 支持最多配置10个目录
* 暂不支持配置目录下对子目录的 rename 操作
* 暂不支持并发读写, 需要自行解决读写一致性问题
* 在所配置的 OSS(storage) bucket 下会生成同路径的文件夹和文件, 请勿删除和修改
```
ossprefix:  
    - /ace/app/webroot/wp-content/ # 填写绝对路径, ACE 上的代码目录以 /ace/app 做为绝对路径
    - /ace/app/webroot/wp-admin/
```