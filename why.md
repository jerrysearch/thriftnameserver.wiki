## 重复造轮子的事情不干
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rpc很好用，用于微服务对服务端、客户端都非常友好，但最出名的thrift也只提供了rpc框架，对于用在分布式的复杂环境中，需要自己处理负载均衡、高可靠、平滑扩展等问题

## 为什么haproxy、nginx、zookeeper方案不适合
<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;先说说为什么网络程序解决可靠唯一途径是心跳。在场景A连接B中，通常要经过路由器，不论是几层交换的路由器都有路由表，这个表可不是无限大，对于每个A到B都会建立一个对应关系存到路由表中，所以不可能只add不delete，那什么时候删除呢？A到B正常关闭当然可以delete，但要是异常呢？在这种情况下，出于自身保护，路由器认为单位时间内通道无数据，就会主动delete。所以在A到B的场景中，如果单位时间内A到B的通道无数据传输，路由器就会认为是异常，把通道干掉，我擦，这时你的系统就crash了，game over ！所以一般网络程序都需要心跳，一是为了保持通道，二是为了检测目标服务是否可用。tcp的ack也可以用来做心跳，虽然一个ack包只有tcp header，但这也是数据啊，可以避免通道被干掉！但无法保证目标服务可用（为什么？接着往下看）
<br/><br/>
  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;haproxy、nginx基于tcp协议的ack机制（ack是tcp的标准协议,Linux发行版都支持ack)，就是client定时发送ack到server，server目的端口的文件描述符如果处于打开状态就会回ack，注意这个ack由内核完成，和用户进程毫无关系！
<br/><br/>
  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;为什么说和用户进程没关系有漏洞（还记得推送服务的bug吗）？tcp是个流式协议，A到B场景中，通道就像水管，数据就是水管中的水，A发送数据到B，B得接收啊，Linux内核会为每个socket文件描述符创建一个读buffer和一个写buffer，A到B的数据，先会被内核进程放到对应的读buffer（非无限大），数据被B ack给A，A就认为数据发送成功（不等于B上的server处理成功，因为这时server可能还没处理）进入到读buffer的数据需要被用户进程处理，假如用户进程处理不过来了或不能处理了，数据就会一直在buffer中，这时A再发数据到B就会被阻塞住（大bug），然后就timeout了（推送bug就是这个原因）。综上，tcp的ack机制无法根本解决高可靠问题，zookeeper方案也不行，此处省略一万字。。。。

## 心跳机制药到病除
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;数据包必须到用户进程。心跳机制，通常A发数据到B，要B的server给一个回应，这样A就认为B的server还活着，通道OK！


###### 用文字描述好难