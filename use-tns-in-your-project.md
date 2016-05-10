`!!! 接入tns(thrift name server)，需要以下几步：`
***
## 使server支持tns

* 导入poolAble.thrift
* 让自己的`service extends poolAble.PoolAble`
* 以`TBinaryProtocol`启动thrift server
* 在tns中loadservice列表
* 完成以上几步，tns就可以ping thrift server了

## 在client中使用tns
1. tnsclient已经上传到[maven.oschina.net](http://maven.oschina.net/home.html)，可以直接使用该仓库
2. 直接将[tnsclient](https://github.com/jerrysearch/tnsclient)下载到本地添加maven依赖，然后自己构建
```
<dependency>
  <groupId>com.qibaike</groupId>
  <artifactId>tnsclient</artifactId>
  <version>2.2.0</version>
</dependency>
```

* 在client中构建clusterpool及thriftpool
```
ClusterPool clusterPool = new ClusterPool("local_test", "D2", "D3", "D4");
ThriftPool pool = new ThriftPool(clusterPool, "local_test", "drpc", 10);
```
`注：`
 + `clusterpool建议单例，clusterpool负责监听tns的变化，一个即可`
 + `thriftpool建议一个service保持一个pool即可，thriftpool负责监听单个service的变化`

* 取一个tsnode
```
TSNode tsnode = pool.getOne();
```
* 用这个thrift service node执行业务

## 故障移除

移除一个tsnode
```
pool.brokenNode(tsnode);
```