## cluster构建

1. 修改配置文件
````
config/core.properties
#默认取本机hostname
hostname=<listen ip>
````
2. 在多台机器上分别启动tns实例
3. 执行meet（host）操作，将各实例组建成集群。`tns满足传递关系，1 meet 2, 2 meet 3 或 1 meet 2， 1 meet 3均可`
4. service实例添加，在集群中一台机器上添加即可

## cluster管理
* 支持的命令`./nodetool`

```
meet <host> <host> ...
clusterStatus
serviceStatus
offLine <serviceName> <Id>
onLine <serviceName> <host> <port> <pingFrequency>
loadService <file>
```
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
* 增加service node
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

* 下线service node `./nodetool offLine drpc 1452134628511`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 12951 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation offLine of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
OK !
#disconnected
#bye
```

* 查看集群状态
`./nodetool clusterstatus`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 6889 is opened
#bean is set to CNodeManagerMBean:name=cNodeManagerMBean
#calling operation clusterStatus of mbean CNodeManagerMBean:name=cNodeManagerMBean
#operation returns:
    STATE               HOST                ID                  VERSION             TIMESTAMP           TIME

    UP                  D4                  624657710           87515               1491017546659       2017-04-01 11:32:26
    UP                  D5                  625581231           87515               1491017550300       2017-04-01 11:32:30
    UP                  D6                  625572845           87515               1491017546659       2017-04-01 11:32:26

#disconnected
#bye
```

* 查看service状态
`./nodetool servicestatus`

```
Welcome to JMX terminal. Type "help" for available commands.
#Connection to 6889 is opened
#bean is set to SNodeManagerMBean:name=sNodeManagerMBean
#calling operation serviceStatus of mbean SNodeManagerMBean:name=sNodeManagerMBean
#operation returns:
STATE          SERVICENAME    HOST            PORT           ID             VNODES         PINGFREQUENCY  TIMESTAMP      TIME

UP             ucenter        D2              7915           1490580035936  2              10             1491017714919  2017-04-01 11:35:14

UP             crpc-1.0       D4              7913           1490580035970  10             10             1491017713518  2017-04-01 11:35:13
UP             crpc-1.0       D5              7913           1490580035965  10             10             1491017714487  2017-04-01 11:35:14

UP             drpc-1.0       D1              7912           1490580035975  1              10             1491017713518  2017-04-01 11:35:13

UP             dcenter        D3              7916           1490580035979  1              10             1491017719027  2017-04-01 11:35:19

UP             drpc-2.1       D3              7912           1490580035988  1              10             1491017713828  2017-04-01 11:35:13
UP             drpc-2.1       D2              7912           1490580035984  1              10             1491017719200  2017-04-01 11:35:19

UP             crpc-2.1       D2              7913           1490580035992  10             10             1491017714488  2017-04-01 11:35:14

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
```

## nodetool 最佳实践
#### 自动补全
1.  chmod u+x nodetool
2. bash_profile中增加`complete -f -W "meet clusterStatus serviceStatus offLine onLine loadService" nodetool`
3. source ~/.bash_profile
4. ./nodetool [tab]

这时执行nodetool时就可以使用自动补全工具了!

#### 节点宕机邮件通知
tns支持节点（tns node、service node）宕机邮件通知功能，并且已经引入mail包，使用时配置log4j.properties，增加error级别的mail appender即可，当宕机发生会通过邮件得到通知。

节点恢复的事件会通过warn输出到log，对该信息同样敏感的话，也可以配置到mail appender。

