PHP运行环境
===================

* `ACE` `PHP`基于`php5.4`以上版本构建
* 透明定制了部分函数实现, 几乎完全兼容原生`PHP`语法
* 无需定制本地开发环境, 应用无缝迁移到`ACE`
* 全方位分布式集群架构, 高可用, 可伸缩
* 提供了完善的安全隔离以及资源隔离([数据库](http://www.aliyun.com/product/rds/)、[缓存](http://www.aliyun.com/product/ocs/?spm=5176.383715.2.7.CJjHgo)、网络、`CPU`、内存、磁盘`IO`等等)


主要服务限制
---------------

* `svn`代码空间: `512M`
* `session`: `128M`
* `cache`: `512M`
* 禁止设置 `cookie/session` 域为: `*.aliapp.com`
* 本地磁盘空间(临时): `1G`

_注: `ACE` `PHP`提供任意目录和文件写入能力, 但不建议在本地磁盘写文件。_

_任何的本地文件写入修改将视为临时行为，永久性写入请参考[本地读写同步OSS(storage)](https://github.com/AliCloudEngine/doc/wiki/php-app-configs#wiki-%E6%9C%AC%E5%9C%B0%E8%AF%BB%E5%86%99%E5%90%8C%E6%AD%A5ossstorage)_

主要参数配置
---------------

* memory_limit: 脚本可分配的内存 默认: `32M`
* post_max_size: post数据大小 默认: `8M`
* upload_max_filesize: 上传文件大小 默认: `8M`
* default_socket_timeout: `15s`
* max_execution_time: `30s`
* 临时目录: `/ace/tmp`


默认目录结构
---------------
```
|-- webroot
    |--index.php
|-- app.yaml
```
* 所有应用访问的代码和静态资源部署在 webroot 下, 
* webroot 不可在 svn 中删除, 否则会部署不成功


可用扩展
---------------

* [BCMath](http://www.php.net/manual/zh/book.bc.php)
* [Mcrypt](http://cn2.php.net/manual/zh/book.mcrypt.php)

ini_get 可获取配置列表
---------------

* arg_separator.output
* assert.active
* assert.bail
* assert.warning
* assert.callback
* assert.quiet_eval
* auto_detect_line_endings
* date.default_latitude
* date.default_longitude
* date.sunrise_zenith
* date.sunset_zenith
* date.timezone
* default_charset
* default_mimetype
* display_errors
* error_append_string
* error_prepend_string
* error_reporting
* ignore_repeated_errors
* ignore_repeated_source
* precision
* user_agent
* magic_quotes_runtime
* allow_url_fopen
* auto_detect_line_endings
* enable_dl
* error_log
* file_uploads
* include_path
* log_errors
* magic_quotes_gpc
* max_execution_time
* mbstring.func_overload
* memory_limit
* mysql.default_host
* mysql.default_port
* open_basedir
* output_handler
* pcre.recursion_limit
* post_max_size
* register_globals
* safe_mode
* sendmail_from
* SMTP
* smtp_port
* track_errors
* upload_max_filesize
* upload_tmp_dir
* user_agent
* zlib.output_compression
* short_open_tag
* session.cookie_lifetime

ini_set 可配置列表
---------------

* arg_separator.output
* assert.active
* assert.bail
* assert.warning
* assert.callback
* assert.quiet_eval
* auto_detect_line_endings
* date.default_latitude
* date.default_longitude
* date.sunrise_zenith
* date.sunset_zenith
* date.timezone
* default_charset
* default_mimetype
* display_errors
* error_append_string
* error_prepend_string
* error_reporting
* ignore_repeated_errors
* ignore_repeated_source
* precision
* user_agent
* magic_quotes_runtime
* short_open_tag

禁用函数
---------------

* dl
* get_current_user
* get_mygid
* get_myinode
* get_mypid
* get_myuid
* getopt
* getrusage
* php_logo_guid
* putenv
* ini_get_all
* ini_restore
* php_ini_loaded_file
* php_ini_scanned_files
* ini_alter
* php_uname
* phpinfo
* chroot
* chgrp
* chmod
* umask
* chown
* lchgrp
* lchown
* link
* linkinfo
* readlink
* symlink
* system
* exec
* shell_exec
* proc_open
* popen
* proc_nice
* proc_get_status
* proc_close
* passthru
* proc_terminate
* escapeshellcmd
* escapeshellarg
* stream_socket_client
* stream_socket_pair
* stream_get_transports
* stream_socket_server
* import_request_variables
* get_headers
* sys_getloadavg
* pfsockopen
* openlog
* syslog
* closelog
* debug_zval_dump
* mysql_pconnect
* mb_send_mail