## cluster组建
* 修改配置文件
````
cat config/core.properties
hostname=<listen ip>
默认取本机hostname
````
* 在多台机器上分别启动tns实例
* 执行meet（host）操作，将各实例组建成集群`tns满足传递关系，1 meet 2, 2 meet 3 或 1 meet 2， 3 meet 1均可`
* service实例添加，在集群中一台机器上添加即可

#### 管理命令

```
$>domain CNodeManagerMBean
#domain is set to CNodeManagerMBean
$>bean name=cNodeManagerMBean
#bean is set to CNodeManagerMBean:name=cNodeManagerMBean
$>info
#mbean = CNodeManagerMBean:name=cNodeManagerMBean
#class name = com.jerry.thriftnameserver.cluster.CNodeManager
#there is no attribute
# operations
  %0   - java.lang.String clusterStatus()
  %1   - java.lang.String meet(java.lang.String p1)
  %2   - java.lang.String tombstone(long p1)
#there's no notifications
$>
```

#### cluster管理 `cd tools`
* 组建集群
`./nodetool meet D0 D1 ...`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 12951 is opened
#bean is set to CNodeManagerMBean:name=cNodeManagerMBean
#calling operation meet of mbean CNodeManagerMBean:name=cNodeManagerMBean
#operation returns:
FAIL, Exception : java.net.UnknownHostException: D0
#calling operation meet of mbean CNodeManagerMBean:name=cNodeManagerMBean
#operation returns:
FAIL, Exception : java.net.ConnectException: Connection refused
#disconnected
#bye
```
* 加载service列表
`./nodetool loadService service.cfg`

```
./nodetool loadService service.cfg
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 12951 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation onLine of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
TSNode(host:D4, port:7912, id:1452137303199, vNodes:0, pingFrequency:10, serviceName:drpc, state:Joining, timestamp:1452137303200)
#disconnected
#bye
```
* 单独增加一个service node
`./nodetool onLine drpc D4 7912 30`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 14524 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation onLine of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
TSNode(host:D4, port:7912, id:1452582139000, vNodes:0, pingFrequency:30, serviceName:drpc, state:Joining, timestamp:1452582139000)
#disconnected
#bye
```
* 查看集群状态
`./nodetool clusterstatus`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 7670 is opened
#bean is set to CNodeManagerMBean:name=cNodeManagerMBean
#calling operation clusterStatus of mbean CNodeManagerMBean:name=cNodeManagerMBean
#operation returns:
    STATE               HOST                ID                  TIMESTAMP

    UP                  D2                  1451210998957       1451217865846
    UP                  D3                  1451211019950       1451217794627
    UP                  D4                  1451211115271       1451217770469

#disconnected
#bye
```

* 查看service状态
`./nodetool servicestatus`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 7670 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation serviceStatus of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
drpc :
TSNode(host:D4, port:7912, id:1451211365171, vNodes:1, pingFrequency:10, serviceName:drpc, state:UP, timestamp:1451217846016)
TSNode(host:D4, port:7912, id:1451217740245, vNodes:1, pingFrequency:10, serviceName:drpc, state:UP, timestamp:1451217850256)
TSNode(host:D4, port:7912, id:1451212254550, vNodes:1, pingFrequency:10, serviceName:drpc, state:UP, timestamp:1451217855126)
TSNode(host:D4, port:7912, id:1451211589865, vNodes:1, pingFrequency:10, serviceName:drpc, state:UP, timestamp:1451217850593)

#disconnected
#bye
```

* 下线一个service node `./nodetool offLine drpc 1452134628511`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 12951 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation offLine of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
OK !
#disconnected
#bye

./nodetool serviceStatus
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 12951 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation serviceStatus of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
STATE          SERVICENAME    HOST            PORT           ID             VNODES         PINGFREQUENCY  TIMESTAMP

Leaving        drpc           D4              7912           1452134628511  20             10             1452137162337
UP             drpc           D4              7912           1452076688410  20             10             1452137162881

#disconnected
#bye
```

#### nodetool 最佳实践
###### 自动补全
* chmod u+x nodetool
* bash_profile中增加`complete -f -W "meet clusterStatus serviceStatus offLine onLine loadService" nodetool`
* source ~/.bash_profile
* ./nodetool [tab]

这时执行nodetool时就可以使用自动补全工具了!

###### 节点宕机邮件通知
tns支持节点（tns node、service node）宕机邮件通知功能，并且已经引入mail包，使用时配置log4j.properties，增加error级别的mail appender即可，当宕机发生会通过邮件得到通知。

节点恢复的事件会通过warn输出到log，对该信息同样敏感的话，也可以配置到mail appender。