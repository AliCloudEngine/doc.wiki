以下是配置格式模板，您可以根据需要修改参数，然后去掉配置项前的"#"，保存后生效
说明：“#”为注释标记符号，从#至行尾的字符仅作备注用，不会作为配置参数生效
该文件最大不得超过 1.6k 字节
======================================

配置URL重写
支持最多配置10个重写规则
支持nginx语法，禁用的字符 ';', "\n", "'", '"', '{', '}'
不支持重定向到 http(s) 或 $scheme 服务
```
rewrite:
    - url: ^/1.jpg$
      script: /hello.php
```

配置目录访问控制（请列出禁止浏览器访问的/ace/app/webroot/下的目录）
支持最多配置10个目录，注意请在目录最后加 ”/“，否则认为是前缀匹配
```
deny:
    - /bin/
    - /admin/
```

* 配置IP黑名单；
* 支持最多配置10个目录；
* 只允许 数字/点号/斜线；
```
denyip:
    - 1.1.1.1
    - 2.2.2.0/24
```

ACE 扩展服务中为每个用户创建了基于OSS 的 storage 服务, 
同时也支持外部 OSS 配置引入, 用于支持分布式读写
```
oss_id: access _key   #请填写阿里云用户中心->安全认证中生效状态的access _key
oss_secret: secret_key  #请填写access_key对应的secret_key
oss_bucket: bucket _name  #请指定用于存储文件bucket
```

配置网络分布式读写的目录 (路径), 请先在ACE"扩展服务"中创建 storage 服务
注意: 单个文件写入最大字节数不超过4MB，超出限制的文件不予写入
支持最多配置10个目录
```
ossprefix:  #请指定本地映射的目录路径，前缀必须为/ace/app
    - /ace/app/webroot/wp-content/
    - /ace/app/webroot/wp-admin/
```