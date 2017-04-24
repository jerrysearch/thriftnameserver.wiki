
console 用于监控cluster中的两大类事件，帮助开发人员进行系统追踪和问题验证。

## monitor

tns(cluster)主要分两类事件：
1. client向某cluster同步cluster list及service list事件
2. cluster间同步cluster、service list事件，及每cluster node 定时ping server 事件

其中，第一类事件，反应某客户端在某一时刻从某台cluster node同步cluster\service list的纪录，开发人员可以通过该纪录判断客户端使用是否OK

## download

从[releases](https://github.com/jerrysearch/tns/releases)页面下载同cluster版本匹配的console

## useage

```shell
java -jar tns-console-[version]-jar-with-dependencies.jar (one of cluster hostname)
```
![console](https://cloud.githubusercontent.com/assets/2673307/25324769/39b543a8-28fa-11e7-96a6-1baf7021d512.png)

## explain

console按真实事件发生过程进行输出，每秒输出一次，每次输出内容为上一次事件的下一秒事件，若这一秒没有事件用*占行。

**console 输出内容及含义如下：**

| cTime | eTime | source | operation | attributes |
| --- | --- | --- | --- | --- |
| 当前时间 | 事件发生时间 | 事件发起者 | 事件类型 | 事件属性 |

**source内容为pid@hostname**

**operation有如下几种事件类型：**

| 事件 | 描述 |
| --- | --- |
| SYNC_CLUSTER | client同步cluster node列表 |
| SYNC_SERVICE | client同步service node列表 |
| PING_SERVICE | cluster定时ping某service事件 |
| SYNC_CAS | cluster间定时同步cluster、service node列表 |
| TAKE_LEVENT | console从cluster node获取事件列表 |
