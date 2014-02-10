安全禁用及配置
=======================

资源限制
--------------------

* memory_limit：脚本可分配的内存，默认：32M
* post_max_size：post数据大小，默认：10M
* upload_max_filesize：上传文件大小，默认：4M

安全禁用函数
--------------------

### PHP Options and Information

* dl
* get_current_user
* get_magic_quotes_runtime
* set_magic_quotes_runtime

### 获取脚本用户及资源信息

* get_mygid
* get_myinode
* get_mypid
* get_myuid
* getopt
* getrusage
* php_logo_guid
* puten

### 获取ini配置文件信息

* ini_get_all
* ini_get
* ini_restore
* ini_set
* php_ini_loaded_file
* php_ini_scanned_files
* ini_alter

### 获取php服务信息

* php_uname
* phpinfo

### PHP目录操作

* chroot

### PHP文件操作

* chgrp
* chmod
* chown
* lchgrp
* lchown
* link
* linkinfo
* move_uploaded_file
* readlink
* symlink
* rename
* tempnam
 
### 程序执行

* system
* exec
* shell_exec
* proc_open
* popen
* proc_nice
* proc_get_status
* proc_close
* proc_terminate
* escapeshellcmd
* escapeshellarg

### 网络

* psockopen

### 其他

* stream_socket_server
* import_request_variables
* get_headers
* sys_getloadavg
* openlog
* syslog
* closelog
* debug_zval_dump
* mail
* mysql_pconnect
* 无posix与socket扩展

### 配置限制

* allow_url_fopen：off
* allow_url_include：off

具体影响及解决方法
--------------------

### 文件缓存

`CE`本地文件读写受限制，虽然通过上面的文件读写同步可以实现，但是考虑到效率问题，建议在文件缓存上面再部署一层全文`memcache`缓存结构。 
 
### Memcache缓存        

```php
$mem = new Memcache();  //创建memcache对象，内部会访问agent获取地址及ID
$mem->init();
 
//保存数据
$mem->set('key1', 'This is first value', 0, 60);
$val = $mem->get('key1');
 
//替换数据
$mem->replace('key1', 'This is replace value', 0, 60);
$val = $mem->get('key1');
 
//保存数组
$arr = array('aaa', 'bbb', 'ccc', 'ddd');
$mem->set('key2', $arr, 0, 60);
$val2 = $mem->get('key2');
 
//删除数据
$mem->delete('key1');
$val = $mem->get('key1');
 
//关闭连接
$mem->close();
```

### 存储服务

由于不能直接写本地文件，`move_uploaded_file`方法已不能正常使用，改用`CE`提供方法支持`move_uploaded_file($tmp_name, $filename)`

替换为：

```php
$ce = new CEStorage();
$result = $ce->upload($tmp_name, $filename);
#$rs1 = $ce->errmsg();  输出错误信息
#$rs2 = $ce->errno();
```

`$result`为返回的附件文件路径，形如: `www.domain.com/ACE_bucket/$filename`，该路径可直接访问。

 
