# monitor with console

console 用于监控cluster中的两大类事件，帮助开发人员进行系统追踪和问题验证。

## monitor

tns(cluster)主要分两类事件：
1. client向某cluster同步cluster list及service list事件
2. cluster间同步cluster、service list事件，及每cluster node 定时ping server 事件

其中，第一类事件，反应某客户端在某一时刻从某台cluster node同步cluster\service list的纪录，开发人员可以通过该纪录判断客户端使用是否OK

## 下载

1. 在releases页面下载同cluster版本匹配的console [releases](https://github.com/jerrysearch/tns/releases)
2. 解压zip文件，解压后的jar包可直接运行

## 使用

```shell
java -jar tns-console-[version]-jar-with-dependencies.jar (one of cluster hostname)
```
![console](https://github.com/jerrysearch/tns/blob/master/console/console.png)