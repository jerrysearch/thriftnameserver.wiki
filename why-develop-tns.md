&ensp;&ensp;&ensp;&ensp;Thrift很好用，用于微服务对服务端、客户端都比较友好，但Thrift只提供了RPC框架，对于用在分布式的复杂环境中，需要自己处理负载均衡、高可用、平滑扩展等问题

## why need heartbeat

&ensp;&ensp;&ensp;&ensp;在分布式系统中，需要跨网络检测某个服务的健康状态。

&ensp;&ensp;&ensp;&ensp;在场景A连接B中，通常要经过路由器，不论是几层交换的路由器都有路由表，这个表可不是无限大，对于每个A到B都会建立一个对应关系存到路由表中，所以不可能只add不delete，那什么时候删除呢？A到B正常关闭当然可以delete，但要是异常呢？在这种情况下，出于自身保护，路由器认为单位时间内通道无数据，就会主动delete。所以在A到B的场景中，如果单位时间内A到B的通道无数据传输，路由器就会认为是异常，把通道干掉，我擦，这时你的系统就crash了，game over ！所以一般网络程序都需要心跳，一是为了保持通道，二是为了检测目标服务是否可用。Tcp的ack也可以用来做心跳，可以避免通道被干掉！但无法保证目标服务可用（为什么？接着往下看)。

## heartbeat with haproxy and nginx

&ensp;&ensp;&ensp;&ensp;haproxy、nginx基于Tcp协议的ack机制（ack是Tcp的标准协议,Linux发行版都支持ack)，就是client定时发送ack到server，server目的端口的文件描述符如果处于打开状态就会回ack，注意这个ack由内核完成，和用户进程毫无关系！

&ensp;&ensp;&ensp;&ensp;为什么说和用户进程没关系有漏洞！Tcp是个流式传输协议，A到B场景中，通道就像水管，数据就是水管中的水。A发送数据到B，B收到数据后，先被内核进程放到对应的读buffer（非无限大），B ack给A，此时A认为B状态为健康（不等于B上的server处理成功，因为这时server可能还没处理）。

## heartbeat with zookeeper

&ensp;&ensp;&ensp;&ensp;采用zookeeper方案，被检测服务或进程通过在zookeeper上创建临时node，来对外报告自己的状态，若在session周期后，zookeeper没收到心跳信息，zookeeper会删除其创建的临时node。通过此种方案检测进程可以通过watch临时node来判断被检测进程状态。

## be unfit for Thrift

&ensp;&ensp;&ensp;&ensp;在Thrift中，一个数据的处理需要独占一个线程，进入到读buffer的数据需要被用户进程处理，假如用户进程处理不过来了或不能处理了，数据就会一直在buffer中，得不到处理，最终导致滑动窗口为0。

&ensp;&ensp;&ensp;&ensp;若采用haproxy、nginx方案，只要端口处于监听状态，检测状态即为健康，若Thrift线程被占用无法释放，此时被检测的Thrift服务是不可用的，但是检测方认为可用。

&ensp;&ensp;&ensp;&ensp;若采用zookeeper方案，如果被检测进程中，用于上报状态到zookeeper的线程，和用于处理Thrift请求的线程不是同一个，可能会出现上报状态到zookeeper没问题，但是处理Thrift请求有问题，此时被检测的Thrift服务是不可用的，但是检测方认为可用。

## heartbeat in Thrift

 &ensp;&ensp;&ensp;&ensp;综上，采用以上两种方案均无法真实反映Thrift服务的健康状态。如果想检测Thrift服务状态，必须进入到Thrift处理请求的线程。

