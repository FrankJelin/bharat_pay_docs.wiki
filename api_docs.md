# BharatPay UPI订阅对接文档

1. 概述
   1.1 目的
   本文档提供BharatPay支付系统接口文档说明， 旨在规范、快速的帮助合作伙伴们完成支付的对接。

1.2 适用范围
需要对接BharatPay支付的商户可参考此文档

2.开发说明
2.1 开发环境
本系统只有生产环境。在对接过程中若需要测试环境，商户可在自己的测试环境下对接

2.2 签名
第一步： 设所有发送或者接收到的数据为集合M，将集合M内非空参数值的参数按照参数名ASCII码从小到大排序（字典序），使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串stringA。特别注意以下重要规则：

参数名ASCII码从小到大排序（字典序）；
如果参数的值为空不参与签名；
参数名区分大小写；
验证调用返回或主动通知签名时，传送的sign参数不参与签名，将生成的签名与该sign值作校验。
接口可能增加字段，验证签名时必须支持增加的扩展字段。
第二步：在stringA最后拼接上key(即stringA&key=value)得到stringSignTemp字符串，并对stringSignTemp进行MD5运算，再将得到的字符串所有字符转换为小写，得到sign值signValue。

代码实例
public static String doEncrypt(Map<String, String> map,String mchntKey) {
Object[] keys =  map.keySet().toArray();
Arrays.sort(keys);
StringBuilder originStr = new StringBuilder();
for(Object key:keys){
if(StringUtils.isEmpty(map.get(key))){
continue;
}
originStr.append(key).append("=").append(map.get(key)).append("&");
}
originStr.append("key=").append(mchntKey);
String sign = DigestUtils.md5DigestAsHex(originStr.toString().getBytes());
return sign;
}

3.代收服务
3.1 代收创建
请求地址： https
请求方式 post
Content-Type application/json; charset=utf-8
入参
参数	类型	长度	必填	描述
orderNo	string	64	Y	商户订单号( 不可重复 )
appId	string	---	Y	应用id
amount	string	---	Y	下单金额，整数。单位为卢比。金额范围：50 - 5w
userName	string	64	Y	用户姓名，请传英文名
userId	string	64	N	用户ID
passThroughParam	string	---	N	自定义参数
payWay	string	---	Y	固定值：CASHIER
phone	string	10	Y	用户手机号
email	string	64	Y	用户邮箱
callbackUrl	string	---	Y	用于接受回调的地址
redirectUrl	string	---	Y	付款后跳转的前端页面
signature	string	---	Y	签名
3.2 代收回调
请求地址 用于接受回调的URL
请求方式 POST
content-type FormData
通知参数
参数	类型	必填	描述
appid	string	Y	应用id
amount	string	Y	金额
mchntOrderNo	string	Y	商户订单号
fee	string	Y	手续费
orderNo	string	Y	系统订单号
paySt	string	Y	订单状态；0:待支付,1:支付中,2:支付成功,3:支付失败，4：已关闭
bankcode	string	Y	通道代码
bankTxnId	string	Y	通道id
merchantParam （passThroughParam）	string	Y	商户自定义参数
signature	string	Y	签名
creatTime	string	Y	创建时间
paidTime	string	Y	支付时间
商户需要返回结果
响应	描述
success	英文小写，收到success响应后，停止通知。
商户在收到回调后务必校验参数的一致性，判断sign是否一致。 没有收到则会通知10次，分别为0s,15s,15s,30s,3m,30m,30m,30m,30m,1h

3.3 代收查询
请求地址： https
请求方式 post
Content-Type application/json; charset=utf-8
入参
参数	类型	长度	必填	描述
orderNo	string	64	Y	商户订单号
appId	string	---	Y	应用id
signature	string	---	Y	签名
响应参数
参数	类型	描述
paySt	string	订单状态；0:待支付,1:支付中,2:支付成功,3:支付失败，4：已关闭
amount	string	订单金额
orderNo	string	平台订单号
creatTime	string	创建时间
signature	string	签名
appid	string	应用id
fee	string	手续费
mchntOrderNo	string	商户订单号
merchantParam	string	商户自定义参数
bankTxnId	string	银行交易流水
paidTime	string	支付时间
4.代付服务
4.1 代付创建
请求地址 https:/xxxx
请求方式 POST
Content-Type application/json; charset=utf-8
入参
参数	类型	长度	必填	描述
orderNo	string	64	Y	商户订单号( 不可重复 )
appId	string	---	Y	应用id
amount	string	---	Y	打款款金额，单位为卢比。
userName	string	64	Y	收款人姓名
userId	string	64	N	收款人ID
payAccount	string	64	Y	收款人IMPS账号
ifsc	string	11	Y	IFSC编码
payWay	string	10	Y	固定值：IMPS
passThroughParam	string	64	N	商户自定义参数
phone	string	10	Y	收款人手机号
email	string	64	Y	收款人邮箱
callbackUrl	string	---	Y	用于接受回调的地址
signature	string	---	Y	签名
4.2 代付回调
请求地址 用于接受回调的URL
请求方式 POST
content-type FormData
通知参数
参数	类型	必填	描述
appid	string	Y	应用id
amount	string	Y	金额
mchntOrderNo	string	Y	商户订单号
fee	string	Y	手续费
orderNo	string	Y	系统订单号
paySt	string	Y	订单状态；0:待支付,1:支付中,2:支付成功,3:支付失败，4：已关闭
bankcode	string	Y	utr
bankTxnId	string	Y	通道id
merchantParam（passThroughParam）	string	Y	商户自定义参数
signature	string	Y	签名
creatTime	string	Y	创建时间
paidTime	string	Y	支付时间
商户需要返回结果
响应	描述
success	英文小写，收到success响应后，停止通知。
商户在收到回调后务必校验参数的一致性，判断sign是否一致。 没有收到则会通知10次，分别为0s,15s,15s,30s,3m,30m,30m,30m,30m,1h

4.3 代付查询
请求地址： https
请求方式 post
Content-Type application/json; charset=utf-8
入参
参数	类型	长度	必填	描述
orderNo	string	64	Y	商户订单号
appId	string	---	Y	应用id
signature	string	---	Y	签名
响应参数
参数	类型	描述
paySt	string	订单状态；0:待支付,1:支付中,2:支付成功,3:支付失败，4：已关闭
amount	string	订单金额
orderNo	string	平台订单号
creatTime	string	创建时间
signature	string	签名
appid	string	应用id
fee	string	手续费
mchntOrderNo	string	商户订单号
merchantParam（passThroughParam）	string	商户自定义参数
bankTxnId	string	银行交易流水
bankcode	string	通道代码
5.账户余额查询
请求地址： https
请求方式 post
Content-Type application/json; charset=utf-8
入参
参数	类型	描述
appid	string	应用id
signature	string	签名
timestamp	string	时间戳
响应参数
参数	类型	描述
appid	string	应用id
mchntId	string	商户id
balanceCash	string	可提现额度
balance	string	总额度
freezeamt	string	冻结金额
signature	string	签名