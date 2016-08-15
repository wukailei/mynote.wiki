mage cluster
集群模型:
lb  注重负载均衡
ha  注重可用性
hp 处理复杂的问题
load balance（LB)
rr round robin 轮询
wrr 加权轮询 如果服务器之间的性能不同  性能好的加权要大一些 能者多劳
rsync 文件复制 支持远程 比如有多个服务器需要保持文件相同  一台服务器上更新了内容通过inotify 通知其他服务器去主服务器上面复制更新的文件
这时候当访问量很大的时候 调度可能就成为了瓶颈  这时 比如点击新浪 新闻  微博 这时候可能就已经跳转到不同的服务器上面了  做一些小的集群 同时也应该设置备用的调度 并实时向standby的调度发送自己的heartbeat 信息   
负载均衡:
硬件:
F5 big ip
cirix netscaler
A10
软件:
四层(tcp ip)负载均衡设备  LVS
七层 反向代理 应用层  ngins （http smtp pop3 imap协议）haproxy (http(main) tcp   mysql smtp)
LVS:Linux virtual server  不提供真正的服务 只提供转发  调度 分发 Lvs本身是工作在内核上面的 工作在input链上 lvs和iptables不能同时使用
ipvsadm 管理集群服务的命令行工具 
ipvs 内核
http:80 /https:443
clientip->vip(virtual ip)>dip(direct ip)->realip(real server ip)
LVS cluster type:
NAT:地址转换(接受请求并反回结果)(集群借点跟director必须在同一个ip网络中  
rip通常是私有ip 仅用于各集群借点间的通信
director位于client和real server之间 并负责处理进出的所有通信  
real server 网关必须指向dip 
支持端口映射
real server可以使用任意操作系统
director可能成为系统的瓶颈
)
DR:直接路由(接受转发请求，有realserver直接返回响应结果)
集群节点跟director必须在同一个物理网络中
rip 可以使用公网地址,实现便捷的远程管理和监控
director仅负责处理入站请求  相应豹纹由realserver直接发往客户端
realserevr 不能将网管指向DIP
drecter不支持端口映射
能接受的请求比nat多很多
TUN:隧道
各集群几点可以跨越互联网
rip必须是公网地址
director仅处理入站请求 请求由realserver直接发往客户端
realserver网管不能指向director
支持支持隧道功能的os才能用于realserver
不支持端口映射
nat最简单  dr最常用   tun不常用
lvs调度方法:
固定调度  静态:(不考虑服务器现有的请求状况  假设有1000各请求  分别发至两台realserver 每台500各请求
一段时间过后 server1活动请求不变 而server2活动请求为10 这时又来了n各请求还是会平均的非配给两台server
结果就是server1繁忙 server2比较空闲  这时静态的调度 )
rr   轮询
wrr weight rr  加权 考略到服务器的性能不同 
sh source hash源地址哈希 来自同一个客户端请求发送至同一个realserver (一定时间范围内)  
DH destination hash  把同一个ip地址的请求发给同一个server 哈希的是目标地址 和sh类似
动态调度
lc 最少连接  least connection
根据每个realserver的活动连接和非活动连接数 来分配后续的请求 充分考虑每个服务器当前的连接状态
wlc  加权最少连接  考虑权重
(active session*256+inactive)/weight
sed 最短期望延迟 可能权重大的比较忙 而权重小的则比较空闲
改进wlc
(active+1)*256/weight
nq  永不排队 never queue 不会让某台服务器闲着
改进了的sed
lblc:基于本地的最少连接:(wlc):DH+考虑cache连接数(动态DH)同一个请求发给同一个server
lblcr:基于本地带复制功能的最少连接 

默认的方法是wlc

LVS实例:
NAT start:
client-->director[vip(172.16.100.1),dip(192.168.10.7)]-->realserver1(10.8)
   2(10.9)
grep -i "ip_vs" /boot/config-2.6.18-53.el5  查看内核是否有ipvs功能
yum install ipvsadm

ipvsadm  
管理集群服务 
添加:A -t(tcp) -u(udp)|f(防火墙标记) server-address(ip:port)[f serer-addressmarketnumber] -s 调度模式 nat dr tun
修改 -E
删除-D -t|u|f serveradress
ipvsadm -A -t 172.16.100.1:80 -s rr 
管理集群服务中的realserver
添加 -a -tuf server-address [g|i|m] -w weight
service-address 事先定义好的集群服务
-r 某realserver的地址 在nat模型中可使用ip:port实现端口映射
-g DR模型(默认)  -i tun    -m   nat
-w 指定权重  
修改  e 
删除 d 
-utf server-address -r server-address 
ipvsadm -a -t 172.16.100.1:80 -r 192.168.10.8 -m 
查看
-L[n数字格式显示主机地址和端口] -l 
stats统计数据
--rate  速率
--timeout 显示tcp tcpfin udp的会话超时时长
-c 显示当前ipvs 的连接状态
删除所有集群服务
-C 清空ipvs规则
保存规则 
-S
ipvsadm -S > file
载入此前定义的规则
ipvsadm -R <file 
service ipvsadm save| restore 也可以的
注意:各个节点事件偏差不应该超出1秒钟
ntp network time protocol
ntpdate server  

realserver 1 /2 
install httpd telnet-server
配置ip:192.168.10.8  255.255.255.0 gw:指向DIP  192.168.10.7
ntpdate ip 同步下时间
echo "realserver1" ? /var/www/html/index/html/index.html/index.html 
setenforce 0 
iptables -F 
curl http://localhost
realserver1 2 网络都调成host-only 
director 一个桥接 一个host-only 
director ]#ping rs1/rs2 
         ]#curl http://192.168.10.8 
ipvsadm -A -t 172.16.100.1:80 -s rr 
ipvsadm -a -t 172.16.100.1:80 -r 192.168.10.8 -m 
                                            9
ipvsadm -Ln
cat /proc/sys/net/ipv4/ip_forward
0 
转发要打开的
echo 1 > /proc/sys/net/ipv4/ip_forward 
or etc sysctl
sysctl -p 
ipvsadm -E -t 172.16.100.1:80 -s wrr 
ipvsadm -e -t 172.16.100.1:80 -r 192.168.10.8 -m -w 3
                                            9       1
service ipvsadm save 
ipvsadm -S > /etc/sysconfig/ipvsadm.web 
ipvsadm -C 清空ipvs规则
ipvsadm -R< file 
ipvsadm -c   -L  connection 

DR模型:
VIP:MAC(DVIP)
arptables
kernel params:
arp_annoyynce 定义将自己地址向外通告时的通告级别
0 默认  尽可能响应  将本机任何接口上的任何地址向外通告
1 试图仅向目标网络通告与其网络匹配的地址
2  仅将与本地接口上地址匹配的网络通告
arp_ignore  定义接收到arp请求时的响应级别
0 默认 只要本地配置的有相应地址就给予相应 
1 仅在请求的目标地址配置请求到达的接口上的时候才给予响应

配置DR模型LVS集群:
director :
eth0: dip 172.16.100.2 
eth0:0 vip 172.16.100.1 
route add -host 172.16.100.1 dev eth0:0 

rs1: eth0 rip1 172.16.100.7 / 8 
lo:0vip 172.16.100.1 
ifconfig 172.16.100.1/16 
rs1  桥接
cd /proc/sys/net/ipv4/conf/all/
   eth0
   lo
  sysctl -w net.ipv4.conf.eth0.arp_announce=2 
                          all 
echo 1 > /proc/sys/net/ipv4/conf/[eth0,all]/arp_ignore 
ifconfig lo:0 172.16.100.1/16 
echo 2 > /proc/sys/net/ipv4/conf/[all,eth0]/arp_announce
     1                                     /arp_ignore 
ifconfig lo:0 172.16.100.1/16 

ifconfig lo:0 172.16.100.1 broadcast 172.16.100.1 netmask  255.255.255.255 
route add -host 172.16.100.1 dev lo:0  

director]#
curl http://172.16.100.7 
director]#ipvsadm -C 
ipvsadm -A -t 172.16.100.1:80 -s wlc 
ipvsadm -a -t 172.16.100.1:80 -r 172.16.100.7 -g -w 2 
                                            8       1 
ipvsadm -Ln 



DR类型中，Director和RealServer的配置脚本示例：

Director脚本:
#!/bin/bash
#
# LVS script for VS/DR
# chkconfig: - 90 10
#
. /etc/rc.d/init.d/functions
#
VIP=172.16.100.1
DIP=172.16.100.2
RIP1=172.16.100.7
RIP2=172.16.100.8
PORT=80
RSWEIGHT1=2
RSWEIGHT2=5

#
case "$1" in
start)           

  /sbin/ifconfig eth0:1 $VIP broadcast $VIP netmask 255.255.255.255 up
  /sbin/route add -host $VIP dev eth0:0

# Since this is the Director we must be able to forward packets
  echo 1 > /proc/sys/net/ipv4/ip_forward

# Clear all iptables rules.
  /sbin/iptables -F

# Reset iptables counters.
  /sbin/iptables -Z

# Clear all ipvsadm rules/services.
  /sbin/ipvsadm -C

# Add an IP virtual service for VIP 192.168.0.219 port 80
# In this recipe, we will use the round-robin scheduling method. 
# In production, however, you should use a weighted, dynamic scheduling method. 
  /sbin/ipvsadm -A -t $VIP:80 -s wlc

# Now direct packets for this VIP to
# the real server IP (RIP) inside the cluster
  /sbin/ipvsadm -a -t $VIP:80 -r $RIP1 -g -w $RSWEIGHT1
  /sbin/ipvsadm -a -t $VIP:80 -r $RIP2 -g -w $RSWEIGHT2

  /bin/touch /var/lock/subsys/ipvsadm &> /dev/null
;; 

stop)
# Stop forwarding packets
  echo 0 > /proc/sys/net/ipv4/ip_forward

# Reset ipvsadm
  /sbin/ipvsadm -C

# Bring down the VIP interface
  /sbin/ifconfig eth0:0 down
  /sbin/route del $VIP

  /bin/rm -f /var/lock/subsys/ipvsadm

  echo "ipvs is stopped..."
;;

status)
  if [ ! -e /var/lock/subsys/ipvsadm ]; then
    echo "ipvsadm is stopped ..."
  else
    echo "ipvs is running ..."
    ipvsadm -L -n
  fi
;;
*)
  echo "Usage: $0 {start|stop|status}"
;;
esac


RealServer脚本:

#!/bin/bash
#
# Script to start LVS DR real server.
# chkconfig: - 90 10
# description: LVS DR real server
#
.  /etc/rc.d/init.d/functions

VIP=172.16.100.1

host=`/bin/hostname`

case "$1" in
start)
       # Start LVS-DR real server on this machine.
        /sbin/ifconfig lo down
        /sbin/ifconfig lo up
        echo 1 > /proc/sys/net/ipv4/conf/lo/arp_ignore
        echo 2 > /proc/sys/net/ipv4/conf/lo/arp_announce
        echo 1 > /proc/sys/net/ipv4/conf/all/arp_ignore
        echo 2 > /proc/sys/net/ipv4/conf/all/arp_announce

        /sbin/ifconfig lo:0 $VIP broadcast $VIP netmask 255.255.255.255 up
        /sbin/route add -host $VIP dev lo:0

;;
stop)

        # Stop LVS-DR real server loopback device(s).
        /sbin/ifconfig lo:0 down
        echo 0 > /proc/sys/net/ipv4/conf/lo/arp_ignore
        echo 0 > /proc/sys/net/ipv4/conf/lo/arp_announce
        echo 0 > /proc/sys/net/ipv4/conf/all/arp_ignore
        echo 0 > /proc/sys/net/ipv4/conf/all/arp_announce

;;
status)

        # Status of LVS-DR real server.
        islothere=`/sbin/ifconfig lo:0 | grep $VIP`
        isrothere=`netstat -rn | grep "lo:0" | grep $VIP`
        if [ ! "$islothere" -o ! "isrothere" ];then
            # Either the route or the lo:0 device
            # not found.
            echo "LVS-DR real server Stopped."
        else
            echo "LVS-DR real server Running."
        fi
;;
*)
            # Invalid entry.
            echo "$0: Usage: $0 {start|status|stop}"
            exit 1
;;
esac

curl命令选项：
--cacert <file> CA证书 (SSL)
--capath <directory> CA目录 (made using c_rehash) to verify peer against (SSL)
--compressed 要求返回是压缩的形势 (using deflate or gzip)
--connect-timeout <seconds> 设置最大请求时间
-H/--header <line>自定义头信息传递给服务器
-i/--include 输出时包括protocol头信息
-I/--head 只显示文档信息
--interface <interface> 使用指定网络接口/地址
-s/--silent静音模式。不输出任何东西
-u/--user <user[:password]>设置服务器的用户和密码
-p/--proxytunnel 使用HTTP代理


RS健康状态检查脚本示例第一版：
#!/bin/bash
#
VIP=192.168.10.3
CPORT=80
FAIL_BACK=127.0.0.1
FBSTATUS=0
RS=("192.168.10.7" "192.168.10.8")
RSTATUS=("1" "1")
RW=("2" "1")
RPORT=80
TYPE=g

add() {
  ipvsadm -a -t $VIP:$CPORT -r $1:$RPORT -$TYPE -w $2
  [ $? -eq 0 ] && return 0 || return 1
}

del() {
  ipvsadm -d -t $VIP:$CPORT -r $1:$RPORT
  [ $? -eq 0 ] && return 0 || return 1
}

while :; do
  let COUNT=0
  for I in ${RS[*]}; do
    if curl --connect-timeout 1 http://$I &> /dev/null; then
      if [ ${RSTATUS[$COUNT]} -eq 0 ]; then
         add $I ${RW[$COUNT]}
         [ $? -eq 0 ] && RSTATUS[$COUNT]=1
      fi
    else
      if [ ${RSTATUS[$COUNT]} -eq 1 ]; then
         del $I
         [ $? -eq 0 ] && RSTATUS[$COUNT]=0
      fi
    fi
    let COUNT++
  done
  sleep 5
done


RS健康状态检查脚本示例第二版：
#!/bin/bash
#
VIP=192.168.10.3
CPORT=80
FAIL_BACK=127.0.0.1
RS=("192.168.10.7" "192.168.10.8")
declare -a RSSTATUS
RW=("2" "1")
RPORT=80
TYPE=g
CHKLOOP=3
LOG=/var/log/ipvsmonitor.log

addrs() {
  ipvsadm -a -t $VIP:$CPORT -r $1:$RPORT -$TYPE -w $2
  [ $? -eq 0 ] && return 0 || return 1
}

delrs() {
  ipvsadm -d -t $VIP:$CPORT -r $1:$RPORT 
  [ $? -eq 0 ] && return 0 || return 1
}

checkrs() {
  local I=1
  while [ $I -le $CHKLOOP ]; do 
    if curl --connect-timeout 1 http://$1 &> /dev/null; then
      return 0
    fi
    let I++
  done
  return 1
}

initstatus() {
  local I
  local COUNT=0;
  for I in ${RS[*]}; do
    if ipvsadm -L -n | grep "$I:$RPORT" && > /dev/null ; then
      RSSTATUS[$COUNT]=1
    else 
      RSSTATUS[$COUNT]=0
    fi
  let COUNT++
  done
}

initstatus
while :; do
  let COUNT=0
  for I in ${RS[*]}; do
    if checkrs $I; then
      if [ ${RSSTATUS[$COUNT]} -eq 0 ]; then
         addrs $I ${RW[$COUNT]}
         [ $? -eq 0 ] && RSSTATUS[$COUNT]=1 && echo "`date +'%F %H:%M:%S'`, $I is back." >> $LOG
      fi
    else
      if [ ${RSSTATUS[$COUNT]} -eq 1 ]; then
         delrs $I
         [ $? -eq 0 ] && RSSTATUS[$COUNT]=0 && echo "`date +'%F %H:%M:%S'`, $I is gone." >> $LOG
      fi
    fi
    let COUNT++
  done 
  sleep 5
done

heartbeat:
node 1:172.16.100.6
vip 172.16.100.1
node2 :172.16.100.7
hostname node1.mageedu.com
etc sysconfig network 
etc hosts
双击互信
ssh-keygen -t rsa -f ~/.ssh/id_rsa -P''
ssh-copy-id -i .ssh/id_rsa.pub root@172.16.100.7
主机解析:
配置etc hosts
iptables -L
时间同步:
ntpdate 172.16.0.1
epel fedora 提供的各种软件包
linux-ha.org
heartbeat  !
            -devel
            -gui  !
            -ldirectord
            -pils  !
            -stonith !
!要装的
依赖包:perl-mailTools......& libnet-1.1.4-3....
yum --nogpgcheck localinstall perl-MailTools....rpm
rpm -ql heartbeat
cd  /etc/ha.d/
三个主要配置文件:
密钥文件:600权限 authkeys
heartbeat服务配置文件  ha.cf
资源管理配置文件 haresources
cp -p(保持原有属性) /usr/share/doc/heartbeat-2.1.4/{authkeys,ha.cf,haresources} ./
vi authkeys
auth 1 加密方式
1 md5 aecae881dbb680f180e91ecfbdac0a8c
dd if=/dev/random count=1 bs=512 | md5sum
vi ha.cf
logfile启用 和logfacility 不能同时启用 这个是syslog设施
keepalive  2  
#deadtime 30
#warntime 10 
bcast 广播
mcast 组播
ucast  单播
bcast eth0 
auto_failback on 

node node1.mageedu.com
node node2.mageedu.com  (一定要和uname -n  一致)
ping 172.16.0.1

vi haresources
#/usr/lib/heartbeat
yum install httpd
httpd start  正常
httpd stop
chkconfig httpd off
vi haresources
最后添加:node1.mageedu.comIPaddr::172.16.100.1/16/eth0 httpd
scp -p authkeys harecources ha.cf node2:/etc/ha.d/
service heartbeat start 
ssh node2 'service heartbeat start'
tail -f /var/log/messages

http://172.16.100.1
cd /usr/lib/heartbeat
sh hb_standby  node1 变为standby  主节点切换到Node2

filesystem:
再开一台机器:
mkdir -p /web/htdocs
vi /etc/exports
/web/htdocs 172.16.0.0/16(ro)
service nfs start

node1 ssh node2 'service heartbeat stop'
service heartbeat stop
mount 172.16.100.10:/web/htdocs /mnt
umount /mnt
vi haresources
node1.mageedu.com IPaddr::172.16.100.1/16/eth0  Filesystem::172.16.100.10:/web/htdocs::/var/www/html::nfs  httpd
scp harecources node2:....
service heartbeat start
node2 start
tail -f /var/log/messages

