ACE缓存服务
==============

一.模块
--------------
模块名：Cache

二.简介
--------------
ACE的缓存服务使用OCS。
开放缓存服务(Open Cache Service，简称OCS）为在线缓存服务，实现热点数据的快速响应及数据的持久化保存，OCS支持Key-Value的数据结构，兼容Memcached协议的客户端都可与服务端通信。
OCS支持即开即用的方式快速部署，对于动态Web、APP应用，可通过缓存服务减轻对数据库的压力，从而提高网站整体的响应速度。
OCS为缓存服务，而非持久存储，如果需要保证数据不会丢失，请使用持久存储服务。

三.方法
--------------
<table><tbody>
<tr>
<th> 方法 </th>
<th> 参数 </th>
<th> 返回值 </th>
<th> 说明 </th>
</tr>
<tr>
<td> get </td>
<td> $key </td>
<td> string|false </td>
<td> $key为要取出的数据的键名,也可以是一个包含多个键名的数组 </td>
</tr>
<tr>
<td> set </td>
<td> $key, $value[, $exp] </td>
<td> boolean </td>
<td> $value为要存储的值，$exp为过期时间 </td>
</tr>
<tr>
<td> add </td>
<td> $key, $value, $exp </td>
<td> boolean </td>
<td>&nbsp;</td>
</tr>
<tr>
<td> replace </td>
<td> $key, $value, $exp </td>
<td> boolean </td>
<td>&nbsp;</td>
</tr>
<tr>
<td> delete </td>
<td> $key </td>
<td> boolean </td>
<td>&nbsp;</td>
</tr>
<tr>
<td> decrement </td>
<td> $key[, $step = 1] </td>
<td> int </td>
<td> $step为步长，默认为1 </td>
</tr>
<tr>
<td> increment </td>
<td> $key[, $step = 1] </td>
<td> int </td>
<td>&nbsp;</td>
</tr>
</tbody></table>


四.使用实例
--------------
```php
Alibaba::Cache()->add('key1', time());
Alibaba::Cache()->set('key2', time());

$array = array(
    'key1', 'key2'
);
$values = Alibaba::Cache()->get($array);
$values = Alibaba::Cache()->get('key1');
print_r($values);
```