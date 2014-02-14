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
<table class="confluenceTable"><tbody>
<tr>
<th class="confluenceTh"> 方法 </th>
<th class="confluenceTh"> 参数 </th>
<th class="confluenceTh"> 返回值 </th>
<th class="confluenceTh"> 说明 </th>
</tr>
<tr>
<td class="confluenceTd"> get </td>
<td class="confluenceTd"> $object[, $path] </td>
<td class="confluenceTd"> boolean|string 失败返回false,如果传入$path成功返回true，未传$path则成功返回文件内容 </td>
<td class="confluenceTd"> 本方法将取出$object的内容并保存到$path的路径。 $object为要取出的对象的名称，$path为要保存的本地路径 </td>
</tr>
<tr>
<td class="confluenceTd"> getMeta </td>
<td class="confluenceTd"> $object </td>
<td class="confluenceTd"> array </td>
<td class="confluenceTd"> 取得文件的元信息 </td>
</tr>
<tr>
<td class="confluenceTd"> saveText</td>
<td class="confluenceTd"> $object, $content[, $exp_time] </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 将$content的内容保存到名为$object的位置，$exp为过期时间 </td>
</tr>
<tr>
<td class="confluenceTd"> saveFile</td>
<td class="confluenceTd"> $object, $file </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 将本地文件$file上传到$object的位置 </td>
</tr>
<tr>
<td class="confluenceTd"> fileExists </td>
<td class="confluenceTd"> $object </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 检查$object是否存在 </td>
</tr>
<tr>
<td class="confluenceTd"> delete </td>
<td class="confluenceTd"> $object </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 删除$object </td>
</tr>
<tr>
<td class="confluenceTd"> move </td>
<td class="confluenceTd"> $from, $to </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 将Storage上的文件$from移动到$to的位置($to是新的文件名) </td>
</tr>
<tr>
<td class="confluenceTd"> copy </td>
<td class="confluenceTd"> $from, $to </td>
<td class="confluenceTd"> boolean </td>
<td class="confluenceTd"> 将Storage上的文件$from复制到$to的位置($to是新的文件名) </td>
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