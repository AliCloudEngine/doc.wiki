ACE php 基于 php5.4 以上版本构建.
主要服务限制
===========
* svn 代码空间: 512M
* session: 128M
* cache: 512M
* 本地磁盘空间(临时): 1G 
_注: ACE php 提供任意目录和文件写入能力, 但不建议在本地磁盘写文件, 任何的本地文件写入修改将视为临时行为,永久性定入请参考[本地读写同步OSS(storage)](https://github.com/AliCloudEngine/doc/wiki/PHP-app-config#wiki-%E6%9C%AC%E5%9C%B0%E8%AF%BB%E5%86%99%E5%90%8C%E6%AD%A5ossstorage)_

临时目录
============
`/ace/tmp`

可用扩展
============
* [BCMath](http://www.php.net/manual/zh/book.bc.php)
* [Mcrypt](http://cn2.php.net/manual/zh/book.mcrypt.php)

禁用函数
=============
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