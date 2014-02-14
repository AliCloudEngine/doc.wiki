ACE页面抓取服务
=================

一.模块
-------------------
模块名：Curl

二.简介
-------------------
页面抓取服务提供了PHP的CURL所提供的页面抓取功能，也能够完成提交表单等常规HTTP请求。

三.方法
-------------------
```php
Alibaba::Curl($url, $method, $data)
```
<table><tbody>
<tr>
<th> 参数 </th>
<th> 可用值 </th>
<th> 说明 </th>
</tr>
<tr>
<td> $url </td>
<td> string </td>
<td> 字符串型的页面地址 </td>
</tr>
<tr>
<td> $method </td>
<td> 'post'|'get' </td>
<td> 限定为两者之一 </td>
</tr>
<tr>
<td> data </td>
<td> array() </td>
<td> 必须为键值对的数组，其中第一维为所传的值 </td>
</tr>
</tbody></table>


四.使用实例
-------------------
## 1) GET
```php
$curl = Alibaba::Curl('http://www.aliyun.com/');
var_dump($curl);

$curl = Alibaba::Curl('http://www.aliyun.com/', 'get');
var_dump($curl);
```
以上实例为最简单的页面GET请求，两种写法等价。

```php
$curl = Alibaba::Curl('http://www.aliyun.com/', 'get', array('test'=>123));
var_dump($curl);
```
如果GET请求时传递了$data，则$data为GET请求中的参数，上例所请求的地址将是：[http://www.aliyun.com/?test=123]

## 2) POST

POST请求需要至少传递2个参数：
```php
$curl = Alibaba::Curl('http://www.aliyun.com/', 'post');
```
如果传递了$data，则$data为POST的内容。
{code}
$curl = Alibaba::Curl('http://localhost/test/redirect.php', 'post', array('test'=>123));
{code}

五.返回数据
-------------------
## 1) 返回数据对象
CURL SDK最终返回的是Alibaba_Proxy_Http_Response对象。
该对象是http请求结果、状态等数据的集合。

## 2) 提供的方法
<table><tbody>
<tr>
<th> 方法名 </th>
<th> 返回结果 </th>
<th> 说明 </th>
</tr>
<tr>
<td> success </td>
<td> boolean </td>
<td> 200和300段的http code都被认为成功。\n如果http code不是200/300段或者curl执行错误，也认为失败。 </td>
</tr>
<tr>
<td> httpcode </td>
<td> int </td>
<td> http状态码 </td>
</tr>
<tr>
<td> errno </td>
<td> int </td>
<td> CURL出错代码 </td>
</tr>
<tr>
<td> error </td>
<td> string </td>
<td> 出错原因 </td>
</tr>
<tr>
<td> header </td>
<td> string </td>
<td> http应答头 </td>
</tr>
<tr>
<td> body </td>
<td> string </td>
<td> http应答主体 </td>
</tr>
</tbody></table>

### 2) 示例
```php
$response = Alibaba::Curl('http://www.aliyun.com/');
if (false == $response->success()) {
    echo $response->errno();
    echo $response->error();
}else{
    echo htmlspecialchars($response->header());
    echo htmlspecialchars($response->body());
}
```