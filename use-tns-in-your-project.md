`!!! 接入tns(thrift name server)，需要以下几步：`
***
## 使server支持tns

1. 导入poolAble.thrift
2. 让自己的`service extends poolAble.thrift`
3. 以`TBinaryProtocol`启动thrift server
4. 在tns中loadservice列表
5. 完成以上几步，cluster就构建完毕了

## 在client中使用tns

```java
<dependency>
  <groupId>com.github.jerrysearch</groupId>
  <artifactId>tns-client</artifactId>
  <version>3.0.1</version>
</dependency>
```

* 在client中构建clusterpool及thriftpool

```java
ClusterPool clusterPool = new ClusterPool("D2", "D3", "D4");
ThriftPool pool = new ThriftPool(clusterPool, "drpc", 10);
```
`注：`
 + `clusterpool建议单例。clusterpool负责监听tns的变化，一个即可`
 + `thriftpool建议一个service保持一个pool即可，thriftpool负责监听单个service的变化`

* 取一个tsnode

```java
TSNode tsnode = pool.getOne();
```
* 用这个thrift service node执行业务

## 故障移除

移除一个tsnode

```java
pool.brokenNode(tsnode);
```