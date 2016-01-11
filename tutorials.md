`!!!注：2.0版本很多操作已经被废弃，支持的操作以实际为准`
## 源码构建
#### 下载
`git clone ssh://git@git.ws.700bike.com.cn:18822/pubservice/thriftnameserver.git`
#### 服务器上构建
```
cd thriftnameserver
mvn clean package exec:exec
```
#### 本地构建
```
mvn clean package
cd target
unzip thriftnameserver-<version>-bin.zip
cd thriftnameserver-<version>
```
## zip包构建

* 从[releases](https://git.ws.700bike.com.cn/pubservice/thriftnameserver/tags)下载相应版本zip包
* `unzip thriftnameserver-version-bin.zip`

## 目录结构
```
drwxr-xr-x. 2 web web 4096 Dec 23 11:40 tools   //交互工具
drwxr-xr-x. 2 web web 4096 Dec 23 11:40 lib  //依赖jar包
drwxr-xr-x. 2 web web 4096 Dec 23 11:41 config  //配置文件
drwxr-xr-x. 2 web web 4096 Dec 23 11:41 bin  //管理脚本
drwxr-xr-x. 2 web web 4096 Dec 23 11:40 agent  //加载配置文件agent
```
## 启动
```
cd thriftnameserver
sh bin/bootstrap.sh start
```
## 检查是否启动
```
jps
tail -f logs/info.log
```
## thriftnameserver交互
交互工具[jmxterm](http://wiki.cyclopsgroup.org/jmxterm/)
* 启动jmxterm`java -jar ~/jmxterm-1.0-alpha-4-uber.jar`
* 列出所有jvm`jvms`
* 连接thriftnameserver的pid`open <pid>`
* 选择domain `domain SNodeManagerMBean`
* 选择交互的bean`bean name=sNodeManagerMBean`
* 列出所有操作`info`

#### 操作列表
```
$>info
#mbean = SNodeManagerMBean:name=sNodeManagerMBean
#class name = com.jerry.thriftnameserver.bean.SNodeManager
#there is no attribute
# operations
  %0   - java.lang.String helpList()
  %1   - java.lang.String helpListAll()
  %2   - java.lang.String helpListDelayQueue()
  %3   - java.lang.String helpOffline()
  %4   - java.lang.String helpOfflineAll()
  %5   - java.lang.String helpOnLine()
  %6   - java.lang.String list(java.lang.String p1)
  %7   - java.lang.String listAll()
  %8   - java.lang.String listDelayQueue()
  %9   - java.lang.String offLine(java.lang.String p1,java.lang.String p2)
  %10  - java.lang.String offlineAll()
  %11  - java.lang.String onLine(java.lang.String p1,java.lang.String p2,int p3,long p4)
  %12  - java.lang.String onLine(java.lang.String p1,java.lang.String p2,int p3,long p4,java.lang.String p5)
#there's no notifications
$>
```
#### 各操作介绍
* clearAll 清除本机负责的所有目标thrift server
* closePing 关闭到目标主机的ping，但目标主机仍然可以被客户端获取到
* list 列出servicename下所有thrift srver地址（包含不可用）
* listAll 列出所有servicename下所有thrift srver地址（包含不可用）
* listClosedMap 列出已经关闭ping的thrift server地址
* listDelayQueue 列出所有在ping任务列表中的thrift server地址
* offLine 使目标service的目标instancename实例下线，下线的thrift server不被ping并且不会被客户端取到
* onLine 添加某srvicename的单个实例到nameserver，nameserver会定时检测目标服务是否可用，可用的地址可以被客户端获取到
* onLine 同上，只是多了一个instancename参数，使用者可以指定实例名字，默认不指定为当前时间毫秒值
* openPing 被closeping的目标主机，重新加入到ping任务列表

###### onLine
```
$>run onLine datarpc D4 7912 30
#calling operation onLine of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
Node [serviceName=datarpc, host=D4, port=7912, instanceName=1450293297290, pingFrequency=30]
$>
```
###### list
```
$>run list datarpc
#calling operation list of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
Node [serviceName=datarpc, host=D4, port=7912, instanceName=1450293297290, vNodes=1, pingFrequency=30, health=true, lastPingtTime=1450293447309]

$>
```
###### listAll
```
$>run listAll
#calling operation listAll of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
datarpc : 
Node [serviceName=datarpc, host=D4, port=7912, instanceName=1450293297290, vNodes=1, pingFrequency=30, health=true, lastPingtTime=1450293507316]

$>
```

###### listDelayQueue
```
$>run listDelayQueue
#calling operation listDelayQueue of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
Node [serviceName=datarpc, host=D4, port=7912, instanceName=1450293297290, pingFrequency=30]

$>
```
###### closePing
```
$>run closePing datarpc 1450293297290
#calling operation closePing of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
OK !
$>
```
###### listClosedMap
```
$>run listClosedMap
#calling operation listClosedMap of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
Node [serviceName=datarpc, host=D4, port=7912, instanceName=1450293297290, pingFrequency=30]

$>
```

###### openPing
```
$>run openPing datarpc 1450293297290
#calling operation openPing of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
OK !
$>
```

###### offLine
```
$>run offLine datarpc 1450293297290
#calling operation offLine of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
OK !
$>run list datarpc
#calling operation list of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns: 
EMPTY !
$>
```

###### helpOnLine
```
$>run helpOnLine
#calling operation helpOnLine of mbean NodeManagerMBean:name=nodeManagerMBean
#operation returns:
SYNOPSIS
    string serviceName, string host, int port, long pingFrequency, [string instanceName]

OPTIONS
    serviceName : service name of this node provides
    host : the dst node's host or ip
    port : the dst node's port
    pingFrequency : the frequency of ping (s)
    [instanceName] : uniquely identifies of this node , default {System.currentTimeMillis}

$>
```