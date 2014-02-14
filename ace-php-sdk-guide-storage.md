ACE持久存储服务
===============

一.模块
---------------
模块名：Storage

二.简介
---------------
开放存储服务（Open Storage Service，简称OSS）是支持任意数据类型的存储服务，支持任意时间、地点的数据上传和下载，OSS中每个存储对象（object）由名称、内容、描述三部分组成。
OSS使您获得更稳定更安全的存储服务，使您开发大容量和高并发系统变得更容易，按量付费的方式能帮助您降低财务风险和成本。

三.方法
-------------
<table><tbody>
<tr>
<th> 方法 </th>
<th style="width:220px"> 参数 </th>
<th > 返回值 </th>
<th> 说明 </th>
</tr>
<tr>
<td> get </td>
<td> $object<br>[, $path] </td>
<td> boolean|string 失败返回false,如果传入$path成功返回true，未传$path则成功返回文件内容 </td>
<td> 本方法将取出$object的内容并保存到$path的路径。 <br>$object为要取出的对象的名称，$path为要保存的本地路径 </td>
</tr>
<tr>
<td> getMeta </td>
<td> $object </td>
<td> array </td>
<td> 取得文件的元信息 </td>
</tr>
<tr>
<td> saveText</td>
<td> $object, <br>$content<br>[, $exp] </td>
<td> boolean </td>
<td> 将$content的内容保存到名为$object的位置，<br>$exp为过期时间 </td>
</tr>
<tr>
<td> saveFile</td>
<td> $object, <br>$file </td>
<td> boolean </td>
<td> 将本地文件$file上传到$object的位置 </td>
</tr>
<tr>
<td> fileExists </td>
<td> $object </td>
<td> boolean </td>
<td> 检查$object是否存在 </td>
</tr>
<tr>
<td> delete </td>
<td> $object </td>
<td> boolean </td>
<td> 删除$object </td>
</tr>
<tr>
<td> move </td>
<td> $from, $to </td>
<td> boolean </td>
<td> 将Storage上的文件$from移动到$to的位置($to是新的文件名) </td>
</tr>
<tr>
<td> copy </td>
<td> $from, $to </td>
<td> boolean </td>
<td> 将Storage上的文件$from复制到$to的位置($to是新的文件名) </td>
</tr>
</tbody></table>


四.使用实例
-------------
```php
//用法一(使用默认别名)：
$object = Alibaba::Storage()->get('object');

//用法二：
$Storage = Alibaba::Storage('别名');
$res = $Storage->saveText("_the_test_case_key", "anything", -11);
echo '通过文本上传文件:';
var_dump($res);

echo '检查文件是否存在:';
$res = $Storage->fileExists("显然不存在的object");
var_dump($res);
$res = $Storage->fileExists("_the_test_case_key");
var_dump($res);

echo '取得meta信息:';
$res = $Storage->getMeta("_the_test_case_key");
var_dump($res);

echo '通过本地文件上传文件:';
$res = $Storage->saveFile("_the_test_case_key", "./1.txt");
var_dump($res);

echo '拷贝文件（预期成功）:';
$res = $Storage->move("_the_test_case_key", "_the_test_case_key_1");
var_dump($res);

echo '删除:';
$res = $Storage->delete("_the_test_case_key");
var_dump($res);

echo '移动文件（预期失败）:';
$res = $Storage->move("_the_test_case_key", "_the_test_case_key_1");
var_dump($res);

echo '获取:';
$res = $Storage->get("_the_test_case_key_1");
var_dump($res);

echo '删除:';
$res = $Storage->delete("_the_test_case_key_1");
```