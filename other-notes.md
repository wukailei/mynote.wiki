
文本处理及正则表达式
sort -t: +2 -n  /etc/passwd  按照第三列排序 -r反向排序
查找只包含shrek的行：
grep '\<shrek\>' /etc/passwd
du | sort -n -r | head -n 3 | cut -f2
cut -d: -f2-4 -c1-5
grep -A5 -B5 shrek /etc/passwd A after B before 显示包含shrek子都的上下5行
grep -v -l -R -c -A2 -B2
wc -l -w -c 行单词字符
cut -d: -f7 /etc/passwd | sort | uniq
diff a.txt b.txt
2a3
>ttt
第二行后面加了一行内容为ttt
4c5 第一个文件的第四行第二个文件的第五行
<2322 第一个文件内容
---
>1234566 第二个文件内容

grep 's.*k' a 查找a文件中包含s.......k的行
grep 'shrek$' a 查找以shrek结尾的行
grep '.*shrek$' a
grep '^shrek' a 以shrek开头
\<s..k\> 单词已s开头已k结尾中间有两个字符

\<aaa 单词以aaa 开头
a\{18\} a重复18次
grep '.\{40,\}' /usr/share/dict/words
查看文件中单词长度超过40的单词
grep '^i.\{18\}n$' /usr/share/dict/words
查看以i开头n结尾中间有18个字符的单词 i18n
. 任意一个字符 a* .*
\. \*
grep -v '^#' /ect/squid/squid.conf | grep -v '^$'
grep '^[abc]' /etc/passwd  以a 或者b或者c开头的

grep '^[a-z]' /etc/passwd
grep '^[^a-t]' /etc/passwd
a* 0 1 2 3 4个a
a?表示一个或0个单独的a

ls /bin/*sh

shell脚本编程

echo -en "\\033[0;32m" 改变界面显示的颜色绿色 rese
如果开头没有#!bash 会自动以$SHELL 变量的shell执行

/bin/sh /bin/bash 一样的有一个软连接

vi a
#!/bin/sh
echo $1 \$1
echo $2 \$2
echo $3 \$3
echo $# \$\# 
echo $? \$\?
echo $$ \$\$
$#共有几个参数
$? 0成功执行

read -p "please input your name:" -t 30 AAA
echo "hello $AAA"

printf  "\t hello shrek \t hi \n"

如果脚本里设置了一个变量
vi b
export bbb=shrek

sh b  这个时候再echo $bbb 值为空的因为执行脚本的时候会进入到一个子shell中
如果要在当前的shell下执行 . ./b or . /tmp/b
./b 其实就是执行当前路劲下的b脚本
unset i

./b 要求文件具有可执行权限  sh b 不需要

bash -v ./b 显示执行的过程
还是看不出来
bash -vx ./b

#!/bin/bash
usage(){
echo "sh $0 yourname"
}
if [ $# -eq 1 ]
then
yourname=$1
echo "hello $youranem "
else
usage
fi

pgrep java  相当于 ps -ef | grep java | grep -v "grep" | awk '{print $2}'

#!/bin/sh
AAA=`pgrep httpd`
[ -z $AAA ] && echo 'httpd is not running!' && exit
for i in $AAA
done
kill -9 $i
done
echo httpd is killed

for file in `find ./app_conf -type f`
do
 sed -i 's#/home/123#/home234#g' $file
done
echo "done"

for aaa in `seq 1 100`
do
echo -n "$aaa "
sleep 1
done

#!/bin/sh
while true
do
read AAA
if [ $AAA = "ddd" ]
then
break
fi
done

sed -e 's/root/shrek/g' /etc/passwd >  /tmp/a

sed -n -e '/shrek/p' /etc/passwd
         '/\<shrek\>/p' /etc/passwd  包含shrek单词的

sed -e '/bash/d' /etc/passwd

sed -n -e '/\<shrek\>/s/bahs/nologin/p' /etc/passwd

sed -e '/^#/d' -e '/^$/d' /etc/passwd

sed -e '/bash/s/shrek/root/g' /etc/passwd 查找bash的行并替换shrek为root

sed -e 's/mike/todd/g' -e 's/good/better/g' file

sed -e 's/mike/todd/g;s/good/better/g' file

vi sss
s/shrek/root/g
s/bash/nologin/g

sed -f sss /etc/passwd 相当于sed -e 's/mike/todd/g' -e 's/good/better/g' file

chkconfig --list | awk '$1=="httpd"{print $5}'

chkconfig --list | awk 'BEGIN{iii=0} {if（$5=="3:on"）iii=iii+1}END{print iii}'

awk -F: 'BEGIN{iii=0}{if ($7="/sbin/nologin") iii=iii+1}END{print iii}' /etc/passwd


awk -F: '{print $1 "uid is " $3 }' /etc/passwd

hostname
/etc/hosts
/etc/sysconfig/network

uname -a
last
lastlog
/var/log/messages 系统报错日志
/var/log/dmesg 核心启动日志
/var/log/maillog 邮件系统日志
/var/log/boot.log 系统引导过程日志
/var/log/syslog 记录警告信息
/var/log/wtmp 永久记录用户登录时间
/var/log/xferlog 记录ftp会话
/var/log/secure 安全信息
/var/log/cron 记录守护进程派生子进程

top
?帮助 M按内存排序 k kill r调整进程优先级  >< 上下翻页
ps aux -ef
kill -l
killall -9 httpd
skill -9 pts/2
skill -9 shrek
pkill -u shrek
pstree
进程的状态
s sleeping
t stop
r run
D deep sleeping
z 僵尸进程
nice进程优先级 -20--19 高-低
nice -n -10 updatedb &
默认优先级0
renice  -10 pid

init进程的pid 是1 是所有进程的父进程pstree

vi &
vi &
vi &
jobs
kill %1 or ps -ef | grep vi
fg %3 拉回前台
bg %3 放回后台
ctrl +Z 放到后台暂停 bg %1 再后台继续运行

nohup updatedb &  退出当前回话后任然继续执行

find / -name ssss &

Printf “%-5s  %-10s %-4s\n” No Name Mark
-     左对齐  5 个字符串
-     %-4.2f\n  f浮点  .2 两位小数
[msig_main_dev@xen11-142 tst]$ echo  "1\t2\t3"
1\t2\t3
[msig_main_dev@xen11-142 tst]$ echo -e "1\t2\t3"
1       2       3
[msig_main_dev@xen11-142 tst]$ echo -e "\e[1;31m this is red text \e[0m"
this is red text
\e[1;31m 将颜色设置为红色  \e[0m 将颜色重新置回
30黑 31 红  0 重置 32绿 33 黄 34蓝 35洋红 36青 37白

[msig_main_dev@xen11-142 ~]$ more a
#!/bin/bash
num1=$1
num2=$2
let sum=num1+num2
echo $sum
Let直接执行算术操作  变量前不需要再加$
let num1++
[msig_main_dev@xen11-142 ~]$ echo "3*1.3" | bc
3.9
[msig_main_dev@xen11-142 ~]$ cat a
#!/bin/bash
no=5
resualt=`echo "$no*1.5" | bc`
echo $resualt

[msig_main_dev@xen11-142 ~]$ echo "scale=2;3/8" | bc
.37
Scale 两位小数点
[msig_main_dev@xen11-142 ~]$ cat << EOF > c
> 123
> EOF
[msig_main_dev@xen11-142 ~]$ cat a
a[0]="test1"
a[1]="test2"
a[2]="test3"
a[3]="test4"
a[4]="test5"
a[5]="test6"
echo ${a[1]}
b=5
echo ${a[$b]}
echo ${a[*]}
echo ${#a[*]}
[msig_main_dev@xen11-142 ~]$ sh a
test2
test6
test1 test2 test3 test4 test5 test6
6
[msig_main_dev@xen11-142 ~]$ cat a
declare -a hehe
hehe=([1]="apple" [2]="orange")
echo ${!hehe[*]}
echo ${hehe[*]}
[msig_main_dev@xen11-142 ~]$ sh a
1 2
apple orange

[msig_main_dev@xen11-142 ~]$ cat a
#!/bin/bash
echo -e "pls input your password:"
stty -echo
read passwd
stty echo
echo ""
echo "read"
echo $passwd

-echo  禁止将输出发送到终端  即输入密码的时候不会显示

#!/bin/bash
haha(){
for i in `seq $1 $2`
do
echo $i
sleep 1
done
}
haha 1 10

[msig_main_dev@xen11-142 ~]$ echo {1..10}
1 2 3 4 5 6 7 8 9 10
[msig_main_dev@xen11-142 ~]$ echo {a..z}
a b c d e f g h i j k l m n o p q r s t u v w x y z

script  -t 2> time.log  -a output.session
time.log 记录时间  output.session 记录命令记录exit退出
scriptreplay  time.log output.session

终端1
[msig_main_dev@xen11-142 ~]$ mkfifo scriptfifo
终端2
[msig_main_dev@xen11-142 ~]$ cat scriptfifo
终端1
[msig_main_dev@xen11-142 ~]$ script -f scriptfifo
终端1的所有命令会显示在终端2 exit退出
多行变单行：
[msig_main_dev@xen11-142 ~]$ cat a
1 2 3 4
5 6 7 8
9 0
[msig_main_dev@xen11-142 ~]$ cat a | xargs
1 2 3 4 5 6 7 8 9 0

每行两个参数
[msig_main_dev@xen11-142 ~]$ cat a
1 2 3 4
5 6 7 8
9 0
[msig_main_dev@xen11-142 ~]$ cat a  | xargs -n 2
1 2
3 4
5 6
7 8
9 0
指定分隔符：
[msig_main_dev@xen11-142 ~]$ echo "splitxsplitxsplitxsplit" | xargs -d x -n 2
split split
split split

去除多个空格：
[msig_main_dev@xen11-142 ~]$ cat a
1    2     3       4
5 6 7 8
9 0
[msig_main_dev@xen11-142 ~]$ cat a  | tr -s ' '
Mount –o loop .iso /mnt/
[0-9]{3}=[0-9][0-9][0-9]
[0-9]{2,}匹配两个或者更多的数字
[0-9]{2,5}匹配两位到五位之间的任意一个数
匹配一个ip地址
[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1-3}.\[0-9]{1-3}
Grep  -E 支持正则表达式 也可使用egrep
[msig_main_dev@xen11-142 ~]$ grep -E [0-9]+ a
1    2     3       4
5 6 7 8
9 0
[msig_main_dev@xen11-142 ~]$ egrep [0-9]+ a
1    2     3       4
5 6 7 8
9 0
匹配一个或多个数字
[msig_main_dev@xen11-142 ~]$ echo this is a line. | grep -o -E "[a-z]+\."
line.
-o 只输出匹配的内容
-c 匹配字符串的行数
[msig_main_dev@xen11-142 ~]$ echo -e "123\nabc\n56" | grep -c [0-9]
2
-e 匹配多个样式
Grep –e “haha” –e “hehe”
搜索时排除readme
--exclude
排除目录 –exclude-dir
--include
[msig_main_dev@xen11-142 tst]$ echo this is a test | sed 's/\w\+/[&]/g'
[this] [is] [a] [test]
\w\+匹配每个单词 & 对应之前匹配到得单词
[msig_main_dev@xen11-142 tst]$ echo seven ENGLISH | sed 's/\([a-z]\+\) \([A-Z]\+\)/\2 \1/g'
ENGLISH seven
([a-z]\+\) 匹配对应的第一个单词 用\1引用他
[msig_main_dev@xen11-142 ~]$ more b
while read i
do
echo $i
done < a
[msig_main_dev@xen11-142 ~]$ cat a
1
2
3
[msig_main_dev@xen11-142 ~]$ cat b
a
b
c
[msig_main_dev@xen11-142 ~]$ paste a b -d:
1:a
2:b
3:c





[msig_main_dev@xen11-142 tst]$ /sbin/ip addr show eth0
Awk
以下是人名和分数：
张三   88
陈涛 78
陈涛 90
李四 77
王五 88
王五 99
张三 80
李四  90

要求输出每个人对应的分数，如下：
张三：88；80
陈涛：78；90
李四：77；90
王五：88；99
awk '{a[$1]=a[$1]" "$2}END{for(i in a)print i,a[i]}'
awk '{if(a[$1]==$1)print $1,b[$1],$2}{a[$1]=$1;b[$1]=$2}'  1
每四行并为一行
cat test.txt | xargs -n4
[msig_main_dev@xen11-142 tst]$ cat 1
张三   88
陈涛 78
陈涛 90
李四 77
王五 88
王五 99
张三 80
李四  90
[msig_main_dev@xen11-142 tst]$ awk '{count++;}END{print "line number is",count }' 1
[msig_main_dev@xen11-142 tst]$ cat /etc/passwd | awk -F: '$1 == "root"{print $1}'
Root
[msig_main_dev@xen11-142 tst]$ cat /etc/passwd | awk -F: '$5 ~ /root/ {print $1}'
Root
[msig_main_dev@xen11-142 tst]$ cat b
wwwww
aaa
[msig_main_dev@xen11-142 tst]$ cat b | awk '!/aaa/ {print }'
Wwwww
( $1 == "foo" ) && ( $2 == "bar" ) { print }
统计空行
[msig_main_dev@xen11-142 tst]$ cat a | awk 'BEGIN{x=0}/^$/{x=x+1}END{print "blank row number is :" ,x}'
blank row number is : 6

FS="\t+"以上示例中，我们使用特殊 "+" 规则表达式字符，它表示“一个或多个前一字符”。
FS="foo[0-9][0-9][0-9]"
NF 列数
NR行数
{max=($1 >max ?$1:max); print $1,"Now max is "max}' file
取得文件第一个域的最大值
[msig_main_dev@xen11-142 tst]$ cat a
1
2
3
4
5
6
7
8
[msig_main_dev@xen11-142 tst]$ cat a | awk '{max=$1>max?$1:max}END{print "max value is",max}'
max value is 8
12、awk '/tom/ {count++;}
END {print "tom was found "count" times"}' file END
表示在所有输入行处理完后进行处理。
awk '{ print FILENAME,$0 }' file1 file2 file3>fileall
把file1、file2、file3的文件内容全部写到fileall中，格式为打印文件并前置文件名
awk 'BEGIN {"date"|getline d; print d}'
通过管道把date的执行结果送给getline，并赋给变量d，然后打印。
17、awk 'BEGIN {system("echo \"Input your name:\\c\""); getline d;print "\nYour name is",d,"\b!\n"}'
[msig_main_dev@xen11-142 tst]$ awk 'BEGIN{echo "your name";getline d;print "name is", d}'
hahahha
name is hahahha
通过getline命令交互输入name，并显示出来。
$ awk -F ":" '/^root/,/^daemon/{print $0}' passwd
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
匹配以root开头的行到以daemon开头的行，如果没有以daemon开头的行则将打印到文件末尾
$ awk -F ":" '{if($3==0){print "yes"} else {print "no"}}' passwd
$ awk -F ":" '$1~/root/{for (i=1; i < NF; i++) print i,$i}' passwd

$ awk -F ":" '{gsub(/root/, "david"); print}' passwd
david:x:0:0:david:/david:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
使用awk的内建函数，将root替换为david
[msig_main_dev@xen11-142 tst]$ awk '{OFS="-"}{print $1,$2}' a
1-2
While read lien
Do
Echo $line | awk
Done < file
mpstat - 多处理器使用率

mpstat命令可以显示所有可用处理器的使用情况，处理器编号从0开始。mpstat -P ALL显示每个处理器的平均使用率。

# mpstat -P ALL
10: pmap - 进程的内存使用

pmap命令可以显示进程的内存映射，使用这个命令可以找出造成内存瓶颈的原因。

# pmap -d PID

显示PID为47394进程的内存信息。

# pmap -d 47394

Nagios - 服务器及网络监控
Nagios 是一款非常流行的系统及网络监控软件。你可以轻松监控所有的主机、网络设备及服务。它能在发生故障和重新恢复后发送警讯。FAN是"Fully Automated Nagios"的缩写。FAN的目标就是由Nagios社群提供Nagios的安装。为了使安装Nagios服务器更加容易，FAN提供一个标准ISO格式的光盘镜像。此发行版中还会包含一组增强用户使用体验的工具。
Cacti - 基于Web的监控工具
Cacti是一套完成的网络图形化解决方案，基于RRDTool的资料存储和图形化功能。Cacti提供一个快速的轮询器、进阶的图形化模板、多种数据采集方法和用户管理功能。这些功能都拥有非常友好易用的界面，确保可以部署在一个包含数百台设备的复杂网络中。它提供关于网络、CPU、内存、已登录用户、Apache、DNS等信息。关于怎样在CentOS / RHEL安装配置Cacti，详见:http://www.cyberciti.biz/faq/fedora-rhel-install-cacti-monitoring-rrd-software/
Zibbix
Sql中使用union有时会出现断行
报磁盘满了 但是df –h看了没有满  df –I 看看inode是否满了  可能创建的文件太多了 删除一些文件就好了
删除了一个大文件后磁盘空间没有释放 lsof | grep delete 是否还有程序占用这个文件 可以重启占用的进程或者echo > .file
[msig_main_dev@xen11-142 /]$ ulimit -n
65536
[msig_main_dev@xen11-142 /]$
查看系统可以打开的最大文件数
1．命令格式：
touch [选项]... 文件...
2．命令参数：
-a   或--time=atime或--time=access或--time=use  只更改存取时间。
-c   或--no-create  不建立任何文档。
-d  使用指定的日期时间，而非现在的时间。
-f  此参数将忽略不予处理，仅负责解决BSD版本touch指令的兼容性问题。
-m   或--time=mtime或--time=modify  只更改变动时间。
-r  把指定文档或目录的日期时间，统统设成和参考文档或目录的日期时间相同。
-t  使用指定的日期时间，而非现在的时间。
3．命令功能：

[msig_main_dev@xen11-142 kailei]$ sum=1+2
[msig_main_dev@xen11-142 kailei]$ echo $sum
1+2
[msig_main_dev@xen11-142 kailei]$ declare -i sum=1+2
[msig_main_dev@xen11-142 kailei]$ echo $sum
3
[msig_main_dev@xen11-142 kailei]$
[msig_main_dev@xen11-142 kailei]$ expr 2+3
2+3
[msig_main_dev@xen11-142 kailei]$ expr 2 + 3
5
drwxr-xr-x  2 oracle2 dba        4096 Dec  3 14:59 syndata


grep -E 使用扩展正则表达式 grep -E 可取代传统的egrep
-F 匹配固定的字符串
-i 忽略大小写
-l 列出匹配的文件名称
-q quite 匹配的行不会显示为标准输出
-s 不显示错误信息通常和-q 并用
-v 现在不匹配的行

tol.toy  tol和toy之前有一个字符
tol.*toy 中间没有或者有多个字符

rpm -ivh  -e --nodeps httpd
i install v view h 进度条  -e 删除   --nodeps 忽略依赖

rpm -ivh --aid --aid 解决依赖关系 redhat4之前之后是yum
rpm -ivh --force  覆盖安装
rpm -ivh --nodeps

rpm -ivh a.rmp b.rmp c.rpm
rpm -ivh *.rpm

rpm -qa | grep httpd  q查询 a all
查看安装了哪些包
rpm -Uvh ...rpm  升级安装软件已经安装的升级没有安装的先按安装
    -F 没有安装不会先安装 -Fvh *.rpm

rpm -q httpd-manual
    -ql 列出安装包里的所有文件
    -qi i info  包的详细信息

fdisk -l /dev/sda1






Linux traceroute
windows tracert

cut -c1-3 /etc/passwd 截取第一个到第三个字符
cut -d ":" -f 1,3 student.txt
cat /etc/passwd | greo /bin/bash | grep -v root |cut -d ":" -f 1
中间不能使空格作为分隔符
 sed -i/-n/-e '2p/a/i/d/c' .txt
-i 直接修改文件
-n 只显示处理过的行通常与 '2p' 一起使用
-e 后面接多个命令‘s/gao//g ; s/chao//g’.txt
a 行后插入
i 行前插入
p 显示
c 替换行
s 替换字符串

awk
awk '条件1 {动作1} 条件2{动作2}' .txt
awk '{printf $2 "\t" $6 "\n"}' .txt
print 最后不用加"\n" 换行  printf 要的(不自动加换行)
输出文件的第二和第六列
df -h | awk '{print $1 "\t" $5}'
df -h | grep sda5 | awk '{printf $5}' | cut -d "%" -f 1
awk 'BEGIN{print "tst!!"} {print $2 "\t" $5}' .txt
BEGIN 在打印列之前先显示tst!!
awk 'BEGIN{FS=":"}{print $1 "\t" $3}' /ect/passwd
FS 指定分隔符
相反的END在所有都执行结束后再执行END
awk 'BEGIN{print "123"} END{print "222"} {print $2}' .txt
cat student.txt | grep -v name | awk '$6>87 {printf $2 "\n"}'

sort -f 忽略大小写 -n 以数值排序 -r 发向 -t 制定分隔符
sort -n -t ":" -k 3,3 /etc/passwd  以第三个字段排序

wc -l 统计行数 -w 统计单词数 -m  字符
df -h | wc -l
test -e /root/txt
echo $?
返回值0 上次命令执行正确
[ -e /rott/txt ]
判断文件是否存在
[ -d /root ] && echo "yes" || echo "no" 如果root 使目录返回Yes  否则返回no

[ -f /ect/passwd ] && echo "yes" || echo "no"

-r 判断文件是否存在并且是否有读权限 -w -x
不区分所有者所属组其他使哪个有读权限
-nt  两个文件修改时间哪个新

-ot 旧
 -ef 判断两个文件inode号是否一致

-eq
-ne
-gt
-lt 判断数值
-ge
-le
[ 23 -gt 22 ] && echo yes || echo no

-z 字符串是否为空
-n 判断字符串是否为非空
字符串1==字符串2
字符串1!=字符串2

name=sc
[ -z "$name" ] && echo yes || echo no

aa=abc
bb=abc
[ "$aa" = "$bb" ] echo yes || echo no

判断1 -a 判断2 同时成立为真
-o 或
! 非

aa=11
[ -n "$aa" -a "$aa" -gt 23 ] && echo "yes" || echo no

if [ 条件判断是 ];then
程序
fi
if [ 条件判断是]
then
程序
fi

#!/bin/bash
#统计跟分区使用率
rate=$(df -h | grep "/dev/sda3" |awk '{print $5}' | cut -d "%" -f 1)
if [ $rate -ge 80 ]
then
 echo "Warning! /dev/sda3 is full!!"
fi

if [ 条件判断是 ]
then
 条件成立，执行的程序
else
 条件不成立，执行另一个程序
fi

备份

date +%y%m%d 只显示年月日
date=$(date +%y%m%d)
size=$(du -sh /var/lib/mysql)

#!/bin/bash

date=$(date +%y%m%d)
size=$(du -sh /etc)
if  [ -d /tmp/dbback ]
 then
      echo "date is : $date" >  /tmp/dbback/db.txt
      echo "size is : $size " >> /tmp/dbback/db.txt
      cd /tmp/dbback
      tar zcvf etc_$date.tgz /etc db.txt &> /dev/null
      rm -rf /emp/dbback/db.tx
else 
      mkdir /tmp/dbback
      echo "date is : $date" >  /tmp/dbback/db.txt
      echo "size is : $size " >> /tmp/dbback/db.txt
      cd /tmp/dbback
      tar zcvf etc_$date.tgz /etc db.txt &> /dev/null
      rm -rf /emp/dbback/db.txt
fi

查看apache是否正常启动：
#!/bin/bash

port=$(nmap -sT 192.268.1.156 | grep tcp | grep http | awk '{printf $21}')
if [ "$port" == "open" ]
 then
 echo "$(date) httpd is ok !"  >> /tmp/httpd_acc.log
else
  /etc/rc.d/init.d/httpd restart &/dev/null
 echo "$(date)httpd reboot!!" >>/tmp/httpd_err.txt
fi

#！/bin/bash

read -p "pls input a filename : " file

if [ -z "$file" ]
 判断file 变量是否为空
then
echo "Error ,pls input a filenam "
exit 1     #如果什么都没输入然后echo $? 显示的返回值就是1
elif [ ! -e "$file" ]
判断文件是否存在
then
 echo "file doesnot exist!"
exit2
elif [ -f "$file" ]
判断文件是否为普通文件
 then
echo "$file is a regulare file"
elif [ -d "$file" ]
判断file是否是目录
then
echo "$file is a directory"
else
echo "$file is an other file"
fi

case $变量 in

"值1"）
如果变量值等于值1，执行程序1
；；
"值2")
 执行程序2
；；

*）
如果都不是以上的值执行此程序
;;
esac


#!/bin/bash
read -p "pls input yes or no :" -t 10 (等待10s) answer
case $anser in
"yes")
 echo "your input is yes"
;;
"no")
 echo "your input is no"
*)
echo "unkown input"
;;
esac

#!/bin/bash
echo 'if you want to go to shanghai ,pls choose "1"'
echo 'if you want to go to beijing ,pls choose "2"'
echo 'if you want to go to wuxi ,pls choose "3"'
read -p "your choose is ?" -t 10 choose
case $choose in
"1")
echo "your are going to shanghai now"
;;
"2")
echo "you are going to beijing now"
;;
"3")
echo "your are going to wuxi now"
;;
*)
echo "........"
esac



for 循环

for 变量in 值1值2值3
do
程序
done

#!/bin/bash
for time in morning noon afternoon evening
do
echo "this time is $time"
done

for i in 1 2 3 4 5 6
do
echo "$i"
done
循环管输出 1 2 3 4 5 6
分别讲1-6复赋值给i


批量解压缩包

#!/bin/bash
ls *.tgz > ls.log
for i in $(cat ls.log)
do
tar zxvf $i &> /dev/null
done

ls *.tgz >ls.log
y=1
for i in $(cat ls.log)
do
echo $y
y=$(($y+1))
done

1+...100
#!/bin/bash
s=0
for ((i=1;i<=100;i=i+1))
do
s=$(($s+$i))
done
echo "the sum of 1+2+...+100 is $s"

批量添加用户
#!/bin/bash
read -p "pls input username:" -t 10 name
read -p "pls input number of users:" -t 10 num
read -p "pls input passwd ofr users:" -t 10 pass
if [ ! -z "$name"  -a ! -z $num -a ! -z $pass]
then
y=$(echo $num | sed 's/[0-9]//g')
if [ -z $num ]
then
for ((i=1;i<=$num;i=i+1))
do useradd $name$num
echo $pass | passwd --stdin $name$i
done
fi
fi

while [ 条件判断是 ]
do
程序
done

#!/bin/bash
i=1
s=0
while [ $i -le 100]
do
s=$(($s+$i))
i=$(($i+1))
done
echo "the sum is : $s"

until与while相反
#！/bin/bash
i=1
s=0
until [ $i -gt 100 ]
循环知道变量的值大于100 就停止循环
do
s=$(($i+$s))
i=$(($i+1))
done
echo "the sum is $s"

:512
set nu
set nonu
$ 行尾 0 行首
：set ic 不区分大小写
:set noic 区分大小写
%s/old/new/g
2,5s/old/new/g

write kailei
写内容
ctrl + D
wall hello 向所有用户发送

ping -c 5 ip -c ping的次数

traceroute www.baidu.com

cat 123.txt | tee -a cpoy1 cpoy2 copy3
echo 123 | tee - 重复输出字符串一次 -- 两次

crontab -e
* * * * * 任务
分小时日月星期 0和7代表星期天
crontab -l 查看
-r 停止


 禁止root 登录:
1 修改/etc/ssh/sshd_config
    查找“#PermitRootLogin yes”，将前面的“#”去掉，短尾“Yes”改为“No 保存退出 
2  重启ssh服务
3 用普通用户登录 su 到root

禁止所有用户su 到root用户

为了更进一步加强系统的安全性，有必要建立一个管理员的组，只允许这个组的用户来执行“su -”命令登录为root用户，而让其他组的用户即使执行“su -”、输入了正确的root密码，也无法登录为root用户。在UNIX和Linux下，这个组的名称通常为“wheel”。
1:添加一个用户
[root@Linuxidc.com ~]# useradd dongee
[root@Linuxidc.com ~]# passwd dongee
2:把dongee用户加入Wheel组：
[root@Linuxidc.com ~]# usermod -g wheel dongee←将一般用户dongee加在管理员组wheel组中
3:修改/etc/pam.d/su配置
[root@Linuxidc.com ~]# vi /etc/pam.d/su ←打开这个配置文件
#auth            required        pam_wheel.so use_uid←找到此行，去掉行首的“#”
4:修改/etc/login.defs文件
[root@Linuxidc.com ~]# echo “SU_WHEEL_ONLY yes” >> /etc/login.defs←添加语句到行末以上操作完成后，可以再建立一个新用户，然后用这个新建的用户测试会发现，没有加入到wheel组的用户，执行“su -”命令，即使输入了正确的root密码，也无法登录为root用户。
任何普通用户不能切换到root
1、vi /etc/pam.d/su
2、在auth       required     /lib/security/$ISA/pam_stack.so service=system-auth前加一句：
auth       required     /lib/security/$ISA/pam_deny.so
注意，改了马上就会生效。
Sed

sed:
# 将每一行前面的空格，制表符删除
sed 's/^[ \t]*//' file_name

# 将每一行末尾的空格，制表符删除
sed 's/[ \t]*$//' file_name 

# 将每一行中的开头和结尾的空白字符删除
sed 's/^[ \t]*//;s/[ \t]*$//' file_name

# 在每一行开头处插入5个空格
sed 's/^/     /'

# 只在行中出现字串“baz”的情况下将“foo”替换成“bar”
sed '/baz/s/foo/bar/g'

# 将“foo”替换成“bar”，并且只在行中未出现字串“baz”的情况下替换
sed '/baz/!s/foo/bar/g'

# 不管是“scarlet”“ruby”还是“puce”，一律换成“red”
sed 's/scarlet/red/g;s/ruby/red/g;s/puce/red/g'  #对多数的sed都有效

#删除空白行
sed '/^$/d;G'

# 只显示匹配正则表达式的行（模拟“grep”）
sed -n '/regexp/p'               # 方法1
sed '/regexp/!d'                 # 方法2

# 只显示“不”匹配正则表达式的行（模拟“grep -v”）
sed -n '/regexp/!p'              # 方法1，与前面的命令相对应
sed '/regexp/d'                  # 方法2，类似的语法

# 显示包含65个或以上字符的行
sed -n '/^.\{65\}/p'

# 显示包含65个以下字符的行
sed -n '/^.\{65\}/!p'            # 方法1，与上面的脚本相对应
sed '/^.\{65\}/d'                # 方法2，更简便一点的方法

截取/转化字符
echo "200604211031"|cut -c9-12 得到1031
cat test.ok |tr 'arp' 'rpm' 把arp转为rpm

sed -n '/west/,/east/p' datafile 指定在模式west和east之间的行，打印
sed -n '5,/^northeast/p' datafile 打印从第5行到第一个以northeast开头的行之间的所有行

多重编辑e
sed -e '1,3d' -e 's/Mike/Jones/' datafile
删除1到3行，然后再替换Mike为Jones(先全部执行完第一重编辑，再进行第二重编辑)

显示 passwd内容，将2~5行删除显示
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2,5d'

在第二行后面一行加上Hello China 字符串
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2a Hello China!'
     1    root:x:0:0:root:/root:/bin/bash
     2    daemon:x:1:1:daemon:/usr/sbin:/bin/sh
Hello China!

在第二行后面一行加上两行字，例如 "this is first line!" "this is second line!"
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2a This is first line! \         //使用续航符\后按回车输入后续行
> This is second line!'     // 以' 再回车结束
     1    root:x:0:0:root:/root:/bin/bash
     2    daemon:x:1:1:daemon:/usr/sbin:/bin/sh
This is first line!
This is second line!
     3    bin:x:2:2:bin:/bin:/bin/sh

将2～5行内容替换成我是大好人！
woody@xiaoc:~/tmp$ cat -n /etc/passwd | sed '2,5c 我是大好人!'
     1    root:x:0:0:root:/root:/bin/bash
我是大好人!
     6    games:x:5:60:games:/usr/games:/bin/sh

只显示5~7行, 注意p 与-n 配合使用！
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed -n '5,7p'
     5    sync:x:4:65534:sync:/bin:/bin/sync
     6    games:x:5:60:games:/usr/games:/bin/sh
     7    man:x:6:12:man:/var/cache/man:/bin/sh

使用ifconfig 列出IP, 我们只想要 eth0的 IP地址
可以这样，先用grep 取出有IP的那一行，然后用sed去掉（替换成空） IP前面和后面的内容。
woody@xiaoc:~/tmp$ ifconfig eth0
eth0      Link encap:Ethernet HWaddr 00:16:36:02:41:aa
          inet addr:172.30.171.35 Bcast:172.30.171.255 Mask:255.255.255.0
woody@xiaoc:~/tmp$ ifconfig eth0 | grep inet |sed 's/^.*addr://g' | sed 's/Bcast.*$//g'
172.30.171.35
woody@xiaoc:~/tmp$
'^.*addr:' 表示从开头到addr:的字符串，将它替换为空， 'Bcast.*$' 表示从Bcast到结尾的串，替换为空，
则剩下IP了！

在/etc/manpath.config中，将有MAN的设置取出，但不要说明内容。
woody@xiaoc:~/tmp$ cat /etc/manpath.config |grep 'MAN'|sed 's/#.*$//g'|sed '/^$/d'
注意#不一定出现在行首。因此 /#.*$/ 表示 #和后面的数据直到行尾，即一行注释，将他们替换成空
/^$/ 表示空行，后接d 表示删除空行。
注意删除空行不能用替换方法，因为空行替换成空后，还是有换行符在那一行
DNS的配置


DNS基本配置：

第一步：安装软件：
[root@localhost ~]# rpm -ivh /misc/cd/Server/bind-9.3.4-10.P1.el5.i386.rpm
DNS服务器的主程序。
[root@localhost ~]# rpm –ivh /misc/cd/Server/bind-chroot-9.3.4-10.P1.el5.i386.rpm
将bind目录关在一个目录里面在。
[root@localhost ~]# rpm -ivh /misc/cd/Server/bind-utils-9.3.4-10.P1.el5.i386.rpm
DNS服务的工具包。
[root@localhost ~]# rpm -ivh /misc/cd/Server/caching-nameserver-9.3.4-10.P1.el5.i386.rpm
DNS缓存。

第二步:编辑配置文件:
[root@localhost ~]# vi /var/named/chroot/etc/named.caching-nameserver.conf

修改如下内容：(一个IP，三个any。)
        listen-on port 53 { 192.168.100.200; };      //修改为本机IP地址。
        allow-query     { any; };                       //允许所有人查询。
        match-clients      { any; };                   //允许任意客房端。
        match-destinations { any; };                   //允许任意目标。

编辑区域文件：
[root@localhost ~]# vi /var/named/chroot/etc/named.rfc1912.zones

新建一个正向rhel.com区域：
zone "rhel.com" IN {
        type master;               //设置主从。
        file "rhel.com.zone";   //配置文件的名称。
        allow-update { none; };
};

编辑区域配置文件：

[root@localhost ~]# cd /var/named/chroot/var/named/
[root@localhost named]# cp -p localhost.zone rhel.com.zone       //一定要加-p这个参数，否则发现不能解析，-p是复制后不更改文件的权限。
[root@localhost named]# vi rhel.com.zone

$TTL    86400
@               IN SOA  @       root (
                                        42              ; serial (d. adams)
                                        3H              ; refresh
                                        15M             ; retry
                                        1W              ; expiry
                                        1D )            ; minimum

                IN NS           @
                IN A            127.0.0.1
                IN AAAA         ::1
www            IN A            192.168.100.200
mail             IN A            192.168.1.1

配置文件详解：

$TTL    86400   表示默认的TTL值。（单位：秒）
@               IN SOA  @       root (
第一个@表示区域，第二个@表示主机名，SOA是主从认证、授权方面的记录，root是管理员邮箱，如果管理员邮箱是root@rhel.com，在这里可以写成root，如果写全就是root.rhel.com，因为@在这里表示本机的意思，所以就以.代替。
SOA的五个参数的含义：
42          // serial，这是一个序列号，主从之间更新的依据。
3H          // refresh，更新时间，从服务器多久主动请求更新一次。
15M              // retry，重试时间，当从服务器更新失败后，多久再更新。
1W         // expiry，失效时间，当从服务器多长时间没有成功更新时，就不再更新。
1D          // minimum，相当于TTL值。

这几个参数的大小限制如下：
serial<=2^32=4294967296
refresh>=retry*2
refresh+retry<expiry
expiry>=retry*10
expiry>=7 day

IN NS    @                       //NS记录，后面跟域名服务器的名称。@代表本机。前面的@可以省略。
www   IN A   192.168.100.200    //主机记录。

新建一个反向rhel.com区域：
[root@localhost ~]# vi /var/named/chroot/etc/named.rfc1912.zones
zone "100.168.192.in-addr.arpa" IN {
        type master;
        file "in-addr.rhel.com.zone";
        allow-update { none; };
};

[root@localhost ~]# cd /var/named/chroot/var/named/
[root@localhost named]# cp -p named.local in-addr.rhel.com.zone
[root@localhost named]# vi in-addr.rhel.com.zone

$TTL    86400
@       IN      SOA     localhost. root.localhost.  (
                                      1997022700 ; Serial
                                      28800      ; Refresh
                                      14400      ; Retry
                                      3600000    ; Expire
                                      86400 )    ; Minimum
          IN      NS      localhost.

这里和正向区域的配置基本一样，只是多了一条PTR记录。
PTR的格式：前面是对应的IP地址，后面是主机名。

第三步：配置完成，重启服务。
[root@localhost named]# service named restart

第四步：测试：

在windows下：

D:\Users\chenbin>nslookup
默认服务器:  UnKnown
Address:  202.43.150.244

> server 192.168.100.200              //更改DNS服务器
DNS request timed out.
    timeout was 2 seconds.
默认服务器:  [192.168.100.200]
Address:  192.168.100.200

> www.rhel.com
服务器:  [192.168.100.200]
Address:  192.168.100.200
名称:    www.rhel.com
Address:  192.168.100.200

> mail.rhel.com
服务器:  [192.168.100.200]
Address:  192.168.100.200
名称:    mail.rhel.com
Address:  192.168.1.1

已经成功解析。或者这样测试：nslookup mail.rhel.com。但这样不能指定DNS服务器的地址（或者是我不知道而已）。

清除DNS缓存：
D:\Users\chenbin>ipconfig /flushdns
Windows IP 配置
已成功刷新 DNS 解析缓存。

在linux下：
首先，设置DNS服务器地址：
[root@linux3 ~]# vi /etc/resolv.conf
nameserver 192.168.100.200  //添加DNS SERVER地址。

使用nslookup测试：
[root@linux3 ~]# nslookup
> mail.rhel.com
Server:         192.168.100.200
Address:        192.168.100.200#53

Name:   mail.rhel.com
Address: 192.168.1.1
同样也可以使用 server命令更改dns地址。
> server 192.168.100.1
Default server: 192.168.100.1
Address: 192.168.100.1#53

使用dig测试：
[root@linux3 ~]# dig mail.rhel.com

; <<>> DiG 9.3.4-P1 <<>> mail.rhel.com
;; global options:  printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 27292
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; QUESTION SECTION:
;mail.rhel.com.                 IN      A

;; ANSWER SECTION:
mail.rhel.com.          86400   IN      A       192.168.1.1

;; AUTHORITY SECTION:
rhel.com.               86400   IN      NS      rhel.com.

;; ADDITIONAL SECTION:
rhel.com.               86400   IN      A       127.0.0.1
rhel.com.               86400   IN      AAAA    ::1

;; Query time: 16 msec
;; SERVER: 192.168.100.200#53(192.168.100.200)
;; WHEN: Wed Apr  7 07:09:28 2010
;; MSG SIZE  rcvd: 105

使用host命令：
[root@linux3 ~]# host mail.rhel.com
mail.rhel.com has address 192.168.1.1

[root@linux3 ~]# host 192.168.100.200
200.100.168.192.in-addr.arpa domain name pointer www.rhel.com.

Linux下单个磁盘最多可以有15个分区。3个主分区 + 1个扩展分区 + 11个逻辑分区。

[msig_r2_fat@xen12-140 ~]$ echo -e "a\tb\tc\nd\te\tf"
a       b       c
d       e       f

echo 会换行输出，echo –n 不会

[msig_r2_fat@xen12-140 ~]$ uptime
 17:23:47 up 51 days,  7:24,  1 user,  load average: 0.00, 0.00, 0.00

手工释放linux缓存——/proc/sys/vm/drop_caches

[root@testserver ~]# sync 将内存中修改的内容保存到磁盘上
[root@testserver ~]# cat /proc/sys/vm/drop_caches
0
[root@testserver ~]# echo 3 > /proc/sys/vm/drop_caches

如果一个文件夹里面的文件太多rm删除不掉
可以用如下方法：
find ./ -type f -exec rm {} \;
find ./ -type f -delete

zip

zip 1.zip file
-r 目录的情况下递归

删除压缩文件test1.zip中test.MYI文件
[root@mysql test]# zip -d test1.zip test.MYI

删除打包文件目录下的文件
[root@mysql test]# zip -d test2.zip test2/ln.log

向压缩文件中test1.zip中添加test. MYI文件
[root@mysql test]# zip -m test1.zip test. MYI

压缩文件时排除某个文件
[root@mysql test]# zip test3.zip tests/* -x tests/ln.log

ls *.zip | xargs unzip

fdisk -l
n-p-t-8e 分区格式要为8e
mkfs
mkfs -t ext3 /dev
mkfs.ext3 /dev
partprobe 是分区生效不用重启
pvcreate /dev/sdb1
pvdisplay
vgcreate VolGroup00 /dev/sdb1
lvcreate -L 100M -n lvData VolGroup00
mkfs -t ext3 /dev/VolGroup00/lvData
mkdir tst
mount /dev/VolGroup00/lvData如果要自动挂载的话写入fstab
扩容当前分区
fdisk /devsdb
n -l -t 8e w
partprobe
mkfs -t ext3 /dev/sdb5
pvcreate /dev/sdb5
vgextend VolGroup00 /dev/sdb5
lvextend -L 150M /dev/VolGroup00/lvData如果要自动挂载的话
resize2fs /dev/VolGroup00/lvData

[root@hn ~]# lvresize -L +200M /dev/vg1000/lvol0 

网络配置
/etc/sysconfig/network-scripts/ifcfg-eth0
运行级别：
/etc/inittab
0关机
1单用户模式
2多用户无网络
3多用户有网络
4未使用
5图形界面
6重启
runlevel查看运行级别
init 3 切换到运行级别3

linux绑定多个ip：
在/etc/sysconfig/network-scripts目录里面创建一个名为ifcfg-eth0:0的文件，
内容样例为：
DEVICE="eth0:0"
IPADDR="211.100.10.119"
NETMASK="255.255.255.0"
ONBOOT="yes"
重启网卡：
ifdown eth0:1
ifup eth0:1
ifconfig eth0 down
临时生效：
ifconfig eth0:1 192.168.0.3 broadcast 192.168.0.255 netmask 255.255.255.0

修改主机名
hostname name
修改/etc/sysconfig/network中的hostname为【修改后的主机名】
修改/etc/hosts文件中的【原来主机名】为【修改后的主机名】
重启系统

ssh无密码登陆：
/home/msig_r2_fat/.ssh
ssh-keygen -t rsa
scp id_rsa.pub miao@192.168.1.112:/home/miao/.ssh/192.168.1.110
cat 192.168.1.110 >> authorized_keys

锁定和解锁用户：
1、
passwd -l lynn  lock
passwd -u lynn unlock
2、
改/etc/passwd
lynn:x:500:500::/home/lynn:/sbin/nologin

kill 用户：
1、
who am i
pkill -kill -t pts/2
2、
ps -ef | grep pts/0
kill -9 pid

修改命令提示符：
[msig_r2_fat@xen12-140 base_domain]$ echo $PS1
[\u@\h \W]\$

[msig_r2_fat@xen12-140 ~]$ more test
Subject:hello world
From: www.taobao.com
To: kailei.wu@ebaotech.com,huifang.cheng@ebaotech.com,min.shi@ebaotech.com
ignore this mail just test
[msig_r2_fat@xen12-140 ~]$ sendmail -t < test

[msig_main_dev@xen11-142 ~]$ mail -s "123" kailei.wu@ebaotech.com << EOF
> 123
> 123
> EOF
-s subject

sort -u 唯一-r 反向排序-n 数字排序-t 分隔符
sort -t: -k2 sort.sh


带有最常用选项的tr命令格式为：
tr -c -d -s ["string1_to_translate_from"] ["string2_to_translate_to"] < input-file
这里：
-c 用字符串1中字符集的补集替换此字符集，要求字符集为ASCII。
-d 删除字符串1中所有输入字符。
-s 删除所有重复出现字符序列，只保留第一个；即将重复出现字符串压缩为一个字符串。
input-file是转换文件名。虽然可以使用其他格式输入，但这种格式最常用。
2、字符范围
指定字符串1或字符串2的内容时，只能使用单字符或字符串范围或列表。
[a-z] a-z内的字符组成的字符串。
[A-Z] A-Z内的字符组成的字符串。
[0-9] 数字串。
octal 一个三位的八进制数，对应有效的ASCII字符。
[O*n] 表示字符O重复出现指定次数n。因此[O*2]匹配OO的字符串。
tr中特定控制字符的不同表达方式
速记符含义八进制方式
a Ctrl-G  铃声07
b Ctrl-H  退格符10
f Ctrl-L  走行换页14
n Ctrl-J  新行12
r Ctrl-M  回车15
t Ctrl-I  tab键11

将文件file中出现的"abc"替换为"xyz"

# cat file | tr "abc" "xyz" > new_file

【注意】这里，凡是在file中出现的"a"字母，都替换成"x"字母，"b"字母替换为"y"字母，"c"字母替换为"z"字母。而不是将字符串"abc"替换为字符串"xyz"。

2、使用tr命令“统一”字母大小写
（小写 --> 大写）
# cat file | tr [a-z] [A-Z] > new_file
（大写 --> 小写）
# cat file | tr [A-Z] [a-z] > new_file

3、把文件中的数字0-9替换为a-j

# cat file | tr [0-9] [a-j] > new_file

4、删除文件file中出现的"Snail"字符

# cat file | tr -d "Snail" > new_file

【注意】这里，凡是在file文件中出现的'S','n','a','i','l'字符都会被删除！而不是紧紧删除出现的"Snail”字符串。

5、删除文件file中出现的换行'n'、制表't'字符

# cat file | tr -d "nt" > new_file

不可见字符都得用转义字符来表示的，这个都是统一的。

6、删除“连续着的”重复字母，只保留第一个

# cat file | tr -s [a-zA-Z] > new_file

7、删除空行

# cat file | tr -s "n" > new_file

8、删除Windows文件“造成”的'^M'字符

# cat file | tr -d "r" > new_file
或者
# cat file | tr -s "r" "n" > new_file

【注意】这里-s后面是两个参数"r"和"n"，用后者替换前者

9、用空格符40替换制表符11

# cat file | tr -s "11" "40" > new_file

10、把路径变量中的冒号":"，替换成换行符"n"

# echo $PATH | tr -s ":" "n"

[msig_r2_fat@xen12-140 ~]$ echo "1,3,2,5,6,4,9,7,8,9,8,7,6,5" | tr "," "\n" | sort -n | uniq
date -s 05/10/2009
date -s 10:18:00
date -s "2008-08-08 12:00:00"

at:
三天后的下午 5 点锺执行 /bin/ls
命令：
at 5pm+3 days
at 17:20 tomorrow
atq
atrm 7

[msig_main_dev@xen11-142 base_domain]$ at now +1 minutes
at> mail -s "test" kailei.wu@ebaotech.com
at> test
at> <EOT>
job 2 at 2015-01-27 11:38

[msig_r2_fat@xen12-140 ~]$ stat -c "%s" 123
501
s size (byte)
[msig_r2_fat@xen12-140 ~]$ du -sh 123
4.0K    123

[msig_r2_fat@xen12-140 ~]$ grep -2 Subject 123
if [ "$rate" -gt 70 ]
then
  echo "Subject: disk is almost full" > kailei.txt
  echo "From: msig_r2_fat" >>kailei.txt
  echo "To: kailei.wu@ebaotech.com" >> kailei.txt
[msig_r2_fat@xen12-140 ~]$ grep -A1 -B1 Subject 123
then
  echo "Subject: disk is almost full" > kailei.txt
  echo "From: msig_r2_fat" >>kailei.txt

  -q，--quiet
取消显示，只返回退出状态。0则表示找到了匹配的行

[msig_r2_fat@xen12-140 ~]$ grep -n  Subject 123
5:  echo "Subject: disk is almost full" > kailei.txt

linux 用户磁盘配额

文件权限：
t ：
t权限只针对目录生效
它表示只能让所属主以及root可以删除（重命名/移动）该目录下的文件。比如/tmp目录本来就是任何用户都可以读写，如果别人可以任意删除（重命名/移动）自己的文件，那岂不是很危险。所以这个t权限就是为了解决这个麻烦的
s setuid setgid 以root用户执行相应的命令如passwd
这个s权限，是为了让一般使用者临时具有该文件所属主/组的执行权限。就比如/usr/bin/passwd在执行它的时候需要去修改/etc/passwd和/etc/shadow等文件，这些文件除了root外，其他用户都没有写权限，但是又为了能让普通用户修改自己的密码，只能时临时让他们具有root的权限。所以这个s权限就是用来完成这个特殊任务的。s权限只能应用在二进制的可执行文件上
i：不可修改权限  例：chattr u+i filename 则filename文件就不可修改，无论任何人，如果需要修改需要先删除i权限，用chattr -i filename就可以了。查看文件是否设置了i权限用lsattr filename。

a：只追加权限，对于日志系统很好用，这个权限让目标文件只能追加，不能删除，而且不能通过编辑器追加。可以使用chattr +a设置追加权限。

setuid：该位是让普通用户可以以root用户的角色运行只有root帐号才能运行的程序或命令

setgid: 该权限只对目录有效. 目录被设置该位后, 任何用户在此目录下创建的文件都具有和该目录所属的组相同的组.

sticky bit: 该位可以理解为防删除位. 一个文件是否可以被某用户删除, 主要取决于该文件所属的组是否对该用户具有写权限. 如果没有写权限, 则这个目录下的所有文件都不能被删除, 同时也不能添加新的文件. 如果希望用户能够添加文件但同时不能删除文件, 则可以对文件使用sticky bit位

操作这些标志与操作文件权限的命令是一样的, 都是 chmod. 有两种方法来操作,

1) chmod u+s temp -- 为temp文件加上setuid标志. (setuid 只对文件有效)

chmod g+s tempdir -- 为tempdir目录加上setgid标志 (setgid 只对目录有效)

chmod o+t temp -- 为temp文件加上sticky标志 (sticky只对文件有效)

uid gid t 4 2 1

umask
002
--- --- -w-
777
rwx rwx rwx

遮罩 755


切割文件:
指定文件行数:
split -l 300 large_file.txt new_file_prefix
指定分割后文件大小
split -b 10m server.log waynelog
合并几个文件：
cat small_files* > large_file

Cpu个数
cat /proc/cpuinfo  || top ?1 || sar 1 10
linux操作系统版本：
cat /etc/issue
/etc/redhat-release

查找文件：
find . -name 'config.properties*'

zip -r 压缩后的名文件名

Linux压缩保留源文件的方法：
gzip –c filename > filename.gz
Linux解压缩保留源文件的方法：
gunzip –c filename.gz > filename


ls -il 列出inode
# find -inum 804180 -exec rm {} \;
可以用来删除带有特殊字符的文件
find -newer ordinary_file
find ~ -size +100M 大于一百
                    -100M 小于100
                      100M  等于一百
忽略大小写                      
# find -iname "MyCProgram.c"
$ find logs -type  f -mtime +5 -exec rm {} \;
find / -type f -print | xargs file
find / -type  f -print | xargs grep "device"

grep -A1 -B1
grep -1  匹配行上下一行
杀掉mysql进程
ps aux|grep mysql|grep -v grep|awk '{print $2}'|xargs kill -9
pgrep mysql |xargs kill -9 
取IP地址：
ifconfig eth0|sed -n '2p'|awk '{print $2}'|cut -c 6-30

修改了/etc/profile，那么编辑结束后执行source profile 或执行点命令 ./profile,PATH的值就会立即生效了


批量添加用户：

vim useradd.sh
#!/bin/bash
groupadd vbirdgroup
for username in vbird1 2 3 4 5
do
useradd -G vbirdgroup $username
echo "password" | passwd --stdin $username
done

partprobe
pvcreate /dev/sda9
vgextend server /dev/sda9
lvresize -L 6.88G /dev/server/myhome
resize2fs /dev/server/myhome
netstat -tulnp
setfacl -m u:student:rx /home/vbirdgroup
getfacl /homevbirdgroup
nic network interface card
局域网  lan local area network
广域网 wan  wide area network
osi七层协议 open system interconnection
底层硬件  高层应用程序每一层只认识对方同一层次的数据
应用层
表示层
会话层
传输层
网络层
数据链路层
物理层
tcp/ip简化为四层
应用层
传输层
网络层
网络接口层
广域网使用的设备
传统电话拨号连接通过 ppp协议 point-to-point protocol
整合服务数字网络 isdn
非对称数字用户环路 adsl 使用pppoe 协议
电缆调制解调器 cable modem
局域网络使用的设备以太网
目前以太网上最常见的接头是RJ-45
以太网传输协议 csma/cd
以太网传输主要就是网卡对网卡之间的数据传递每张以太网卡出厂时就会赋予一个独一无二的卡号
就是所谓的mac media access control  csma/cd ieee 802.3的标准
csma/cd 发送出去的数据帧就是mac
mtu maximumtransmission unit最大传输单元
以太网卡标准定义1500bytes
BOOTPROTO=DHCP
ifconfig
ifdown ifup
route 查看配置路由表
ip
ifconfig eth0 up|down
ifconfig eth0 mtu/netmask/broadcast
ifconfig eth0:0 192.168.1.1 在实体网卡上再仿真一个网络接口也就是在一张网卡上面设置多个ip
ifconfig eth0:0 down
查看路由状态
routr -n
route
-n 显示出ip 只适用于routr 显示主机名
destination                   flag
192.168.1.0  小网络           U  路由是启动的
192.168.0.0  大网络           G 需要通过外部的主机来传递数据包
0.0.0.0  默认路由
route
-n 不要使用通信协议或主机名  直接使用ip 或 port number
-ee 显示更详细的信息
-net 表示后面接的路由为一个网络
add del 路由的相关参数
-host 表示后面的为连接到单部主机的路由
netmask
gw gateway
dev 指定由那块网卡连接出去后接eth0等
路由的增加与删除
route del -net 169.254.0.0 netmask 255.255.0.0dev eth0
删除169.254.0.0/16这个网络删除的时候需要将路由表上面出现的信息都写入
包括netmask dev等
route add -net 192.168.100.0 netmask 255.255.255.0 dev eth0
增加一条路由注意这个路由必须要能够与你的网络互通如下会显示错误
route add -net 192.168.200.0 netmask 255.255.255.0 gw 192.168.200.254 因为我的主机内仅有192.168.1.11这个ip
所以不能直接与192.168.200.254这个网段直接使用Mac连接
0.0.0.0 192.168.1.254 0.0.0.0 UG 0 0 0 eth0
            gw
通过eth0 将数据包发给192.168.1.254那台gateway主机
route add default gw 192.168.1.250 增加默认路由  只要有一个默认路由就够了
同样那个192.168.1.250的ip也要能和你的elan沟通才行
ip link 可以设置与设备有关的相关参数包括mtu 以及网络接口的mac 当然也可以up down 某个网络接口
iP -s link show 单纯的查看该设备的相关信息
ip link set device 动作参数
show 仅显示设备的相关属性 -s 显示更多统计数据
set eth0 eth1 等
动作|参数 up |down address name mtu
显示本机所有接口信息
ip link show
ip -s link show eth0
ip link set eth0 up| down
ip link set eth0 mtu 1000
修改网卡名称 mac等参数
ip link set eth0 name vbird 会显示device busy 因为该设备是启动的
ip link set eth0 down
ip link set eth0 name vbird
ip link show
如果网卡支持硬件地址mac更改：
ip link set eth0 address aa:aa:aa:aa:aa:aa
ip link show eth0
ip link 与osi七层协议的第二层数据链路层有关 ip address 与第三层网络层有关主要是设置于ip
有关的各项参数包括netmask broadcast
ip address show 查看ip参数
ip address add | del ip 参数 dev 设备名相关参数
添加一个接口名称为eth0:vbird
ip address add 192.168.50.50/24 broadcast + \
dev eth0 label eth0:vbird
ip address show eth0
broad
cast + 也可以写成broadcast 192.168.50.255
将上面的接口删除
ip address del 192.168.50.50/24 dev eth0
关于路由的相关设定
ip route show
ip route add|del ip via gateway dev eth0
via从哪个gateway出去不一定需要
显示当前的路由信息
ip route show
添加路由主要是本机直接可沟通的网络
ip route add 192.168.5.0/24 dev eth0
ip route show
增加可以通往外部的路由需要通过router
ip route add 192.168.10.0/24 via 192.168.5.100 dev eth0
ip route show
添加默认路由
ip route add default via 192.168.1.254 dev eth0 只要一个默认路由
删除路由 ip route del 192.168.10.0/24
dhcp 不一定要编辑配置文件中的bootproto  也可以通过 dhclient eth0  指令尝试获取ip
ping -c 3 168.95.1.1
两主机间各节点分析 traceroute
traceroute -n tw.yahoo.com  检查本机值yahoo去的各节点的连接状态
* * * 可能有防火墙设备等情况发生导致
-n 不必对主机名进行分析单纯用ip 速度快
netstat -utlnp
host www.yahoo.com 显示雅虎的Ip
nslookup用途与Host基本上是一样都是向/etc/resolv.conf查询
nslookup www.google.com 找出谷歌的ip
找出168.95.1.1的主机名
nslookup 168.95.1.1
检测本地主机的110这个端口是否正确启动
telnet localhost 110
ftp ftp.ksu.edu.tw
文字接口数据包捕获器 tcpdump
以ip与Portnumber 获取eth0这个网卡上的数据包
tcpdump -i eth0 -nn port 21
默认路由 default gateway

SSH
~/.ssh/known_hosts
服务器提供的公钥与自己的私钥都放在/etc/ssh/ssh_host*
rm /etc/ssh/ssh_host* 删除密钥文件
/etc/init.d/sshd restart
ssh -f -o 参数项目 -p 非标准端口账号@ip 命令
-f 需要配合后面的命令不登陆远程主机直接发送一个命令过去而已
-o connectTimeout=秒数连接等待的秒数
strictHostKeyChecking=yes|no|ask 默认是ask 如果要让公钥主动加入known_hosts可以设置为no
-p 如果sshd服务启动在非标准的端口需要使用此选项
ssh 127.0.0.1 登陆本机
使用student账号登陆本机
ssh student@127.0.0.1
登陆对方主机执行命令过后立刻离开
ssh student@127.0.0.1 find / &>~/find1.log 但此时会发现画面卡主了因为命令尚未运行完因此会在等待中
让对方主机自己运行该命令自己立刻回到本地主机继续工作
ssh -f student@127.0.0.1 find / &>~/find1.log
ssh -f root@ip shutdown -h now
删除known_hosts后重新使用root连接到本机且自动加上公钥记录
rm ~/.ssh/known_hosts
ssh -o StrictHostKeyChecking=no root@localhost
sftp student@localhost
文件异地直接复制scp
scp -pr -l 速率账号@主机：file 目录下载
scp -pr -l速率 file 账号@主机：目录名上传
-p 保留文件原有的权限信息
-r 复制目录
-l 限制传输速率
将本机的/etc/host* 全部复制到127.0.0.1上面的student用户主目录内
scp /etc/host* student@127.0.0.1:~
将127.0.0.1这台主机的/etc/bashrc复制到本机的/tmp下面
scp student@127.0.0.1:/etc/bashrc /tmp
/etc/ssh/sshd_config
制作不用密码可立即登录的ssh用户
1、客户端建立两把钥匙  ssh-keygen
2、客户端放置好私钥文件将私钥放在客户端的用户主目录中也就是$HOME/.ssh/
3、将公钥放到服务器端的正确目录与文件中
server部分为www.centos.vbird 这台192.168.100.254 欲使用的账号的dmtsai
clinet部分为clientlinux.centos.vbird 192.168.100.10使用账号vbirdtsai
加密默认以RSA算法处理
ssh-keygen -t rsa|dsa 选择加密算法
~/.ssh/目录权限必须为700
私钥文件权限必须是600
将公钥文件数据上传到服务器上
scp ~/.ssh/id_rsa.pub dmtsai@192.168.100.254:~
将公钥放到服务器端正确的目录与文件名
服务器端：
建立~/.ssh文件注意权限为700
ls -ld .ssh
没有此目录
mkdir .ssh;chmod 700 .ssh
ls -ld .ssh
cat id_rsa.pub >> .ssh/authorized_keys
chmod 644 .ssh/authorized_keys 文件权限要是644
安全设置：
服务器软件本身：/etc/ssh/sshd_config
vim /etc/ssh/sshd_config
PermitRootLogin no
DenyGroups nossh
DenyUsers testssh

tcp wrapper /etc/hosts.allow /etc/hosts.deny
如果只想让本机以及lan内的主机能够登陆的话：
vim /etc/hosts.allow
sshd:127.0.0.1 192.168.1.0/255.255.255.0 192.168.100.0/255.255.255.0
vim /etc/hosts.deny
sshd : ALL
在非标准端口启动ssh 22
vim /etc/ssh/sshd_config
Port 22
Poer 23 要有两个port的设置
ssh -p 23 root@localhost
以rsync进行同步镜像备份：有三种工作方式：
在本机上直接运行用法几乎和cp一样  rsync -av /etc/tmp 将/etc的数据备份到/tmp
server/client :
rsync -av -e ssh user@server:/etc /tmp
通过rsync提供的服务来传输主机需要启动873端口
server端启动rsync /etc/xinetd.d/rsync
编辑配置文件 /etcrsyncd.conf
client端：rsync -av user@hostname::/dir/path /local/path
将/etc的数据备份到/tmp下面
rsync -av /etc /tmp
再次传输时会进行比对仅有差异的文件会被复制
rsync -av -e ssh student@192.168.100.10:~ /tmp

DHCP
查看自己的mac
ifconfig | grep HW
查看别人的mac可用ping 配合arp
ping -c 3 192.168.1.254
arp -n
rpm -ql dhcp
/etc/dhcp/dhcpd.conf
/var/lib/dhcp/dhcpd.leases 租约文件
设置dhcp监听的网络接口
vim /etc/sysconfig/dhcpd
DHCPDARGS="eth0"
dhcpd 使用的端口是67 启动结果会在/var/log/messages显示相关信息
启动后查看一下端口的变化
/etc/init.d/dhcpd start
chkconfig dhcpd on
netstat -utlnp | grep dhcp
tail -n 30 /var/log/messages
vim /etc/sysconfig/network-scripts/ifcfg-eth0
BOOTPROTO=dhcp
/etc/init.d/network restart
ipconfig /all
ipconfig /renew
使用ether-wake
1 bios中设置网络唤醒功能
2 主机接上网线电源
3 mac
安装net-tools这个软件
ether-wake -i eth1 11:22:33:44:55:66
查看更多功能 ether-wake -u

NFS network file system
RPC远程过程调用 port 111
NFS根据客户端的用户的uid gid尝试读取服务器端的文件系统
服务器端客户端刚好有相同的账号和用户组
此时玉户可以直接以dmtsai的身份访问服务器提供的文件服务
nfs server 501这个uid账号为vbird
server端uid 501的用户为vbird 客户端的是dmtsai 可以访问服务器端的vbird这个用户的文件
因为两者具有相同的uid
server端没有501的uid时会被压缩成匿名用户一般会把65534作为其id
默认情况下root的身份会被主动压缩称为匿名用户
server端配置
rpc主程序 rpcbind 之前的版本中该软件称为portmap
nfs-utils
主配置文件
/etc/exports
vim /etc/exports
/tmp 192.168.100.0/24(ro) localhost(rw) *.ev.ncku.edu.tw(ro,sync)
ro read only
sync 数据会同步写入内存与硬盘中 async暂存内存中并非直接写入硬盘root_squash 压缩成匿名用户
all_squash 所有用户压缩成匿名用户
anonuid 匿名用户的uid gid
root还具有root权限
vim /etc/exports
/tmp *(rw,no_root_squash)
ip或网段只能用192.168.100.0/24的形式不可以使用192.268.100.* 主机名可以使用通配符
/etc/init.d/rpcbind start
/etc/init.d/nfs start
查看ipc服务注册状态
rpcinfo -p localhost
-p 针对ip 显示所有port与program的信息
-t 检查tcp数据包所在的软件版本
-u     udp
针对nfs这个程序检查相关软件的版本信息仅查看tcp数据包
rpcinfo -t localhost nfs
showmount -ae hostname|ip
-a 显示当前主机与客户端的nfs连接共享的状态
-e 显示某台主机的/etc/exports 所共享的目录数据
显示出刚才设置好的共享目录信息
showmount -e localhost
如果有其他客户端挂载了你的nfs文件系统那么该客户端与文件系统信息会被记录到/var/lib/nfs/xtab里面
如果修改了配置文件不需要重新启动nfs 可以通过exportfs
exportfs
-a 全部挂载或卸载
-r 重新挂载
-u 卸载某一个目录
-v 将共享目录显示到屏幕上
重新挂载一次配置文件的设置
exportfs -arv
将已经共享的目录全部卸载
exportfs -auv
这时showmount -e localhost 看不到任何资源
关闭Nfs服务器
先关闭rpcbind 和 nfs 两个daemon
如果不能正常关闭可以netstat -utlp 找出pid 然后kill -9 或者showmount -a localhost or /var/lib/nfs/rmtab
找出正在用的客户端联系
客户端：
假设客户端在192.168.100.10 这台机器上服务器是在192.168.100.254
/etc/init.d/rpcbind start
showmount -e 192.168.100.254
mkdir -p /home/nfs/public
mount -t nfs 192.168.100.254:/home/public /home/nfs/public
设置开机挂载
/etc/rc.d/rc.local
mount -t nfs ...
autofs服务在客户端上面会持续的检测某个指定的目录并预先设置当使用到该目录下的某个子目录时将会去的来自服务器端的nfs文件系统资源
并自动进行挂载的操作使用的时候自动挂载使用完毕后自动卸载
建立主配置文件/etc/auto.master 并指定检测的特定目录
vim /etc/auto.master
/home/nfsfile /etc/auto.nfs
/home/nfsfile 目录不需要实现存在因为autofs会主动建立该目录建立了反而可能出问题
建立/etc/auto.nfs的挂载信息与服务器对应资源
vim /etc/auto.nfs
public -rw,bg,soft.... 192.168.100.254:/home/public
本地目录挂在参数       服务器提供目录信息
参数部分只要最前面加-就可以了
/home/nfsfile/public不需要事先建立
实际操作查看
/etc/init.d/autofs stop
/etc/init.d/autofs start
ll -d /home/nfsfile
发现这个目录容量是0 因为是autofs自动建立的
cd /home/nfsfile/public
mount | grep nfsfile
df /home/nfsfile/public


NIS network information services
为了快速的传递数据所以要将文件制作成为数据库文件
/etc/passwd
/etc/group
/etc/hosts
/etc/services
/etc/protocols
/etc/rpc
/var/yp/ypservers
以防访问量过大导致其他用户无法登陆可以采用 master/slave 架构
mster nis 提供系统管理者制作的数据库 slave 复制来自mater的数据
server端设置
yp-tools 提供Nis相关查询命令功能
ypbind 客户端
ypserv server端
rpcbind rpc软件
/etc/ypserv.conf主要配置文件
/etc/hosts 记录服务器主机名和ip对应
/etc/sysconfig/network 指定nis名
/var/yp/Makefile 建立数据库操作控制文件
/usr/sbin/ypserv nis主要服务
/usr/sbin/rpc.yppasswdd 客户端直接修改服务器上的密码
/usr/lib64/yp/ypinit 建立数据库的命令
/usr/bin/yppasswd 修改服务器上的密码
nis 域名为vbirdnis
整个内部信任网络为192.168.100.0/24
nis master server ip 192.168.100.254 主机名为www.centos.vbird
nis client ip 192.168.100.10 主机名为clintlinux.centos.vbird
设置域名服务器端和客户端指定相同的nis域名才行
vim /etc/sysconfig/network
nisdomain=vbirdnis
ypserv_args="-p 1011" 设置nis每次启动在固定的端口
nisdomainname=
主要配置文件
/etc/ypserv.conf
192.168.100.0/255.255.255.0 ：* ：* ：none
主机名                         nis域名可用数据库安全限制
/etc/hosts
192.168.100.254 www.centos.vbird
192.168.100.10 clinetlinux.centos.vbird
制作数据库
/usr/lib64/yp/ypinit -m
rpcinfo -p localhost   
client端先查找自己/etc/passwd /etc/group 然后再查找nis server 数据库 nis clinet最好能够
将本身的账号面膜删除仅剩下系统账号
nis client 端所需软件
ypbind
yp-tools
/etc/sysconfig/network nis域名
/etc/hosts nis服务器的ip与主机名对应
/etc/yp.conf
/etc/sysconfig/authconfig 规范账号登陆时的允许认证机制
/etc/pam.d/system-auth pam模块加入nis支持
/etc/nsswitch.conf 先找/etc/passwd还是nis数据库
/usr/bin/yppasswd 更改nis server所制作数据库的密码
/usr/bin/ypchsh 更改shell
/usr/bin/ypchfn 更改一些用户的信息
利用yptest验证数据库
ypwhich检查数据库数量
单纯使用ypwhich时显示的是客户端的domain名称  加入-x参数显示客户端与服务端之间沟通的数据库有哪些
ypwhich -x
利用ypcat读取数据库内容
ypcat -h nisserver 数据库名称
数据库名称即在/var/yp/vbirdnis/内的文件名如passwd.byname
ypcat passwd.byname
用户参数修改 yppasswd ypchfn ypchsh


dos2UNIX UNIX2dos -k 保留原有的时间格式

-n old new 保留原文件输出到新文件
转换语系编码
iconv --list
iconv -f 原编码 -t 新编码 filename -o newfile
f fromm  t to  -o 保留原文件

/etc/shells
/bin/*sh
history的历史命令存放在~/.bash_history

alias lm='ls -al'
type cd 查看cd是否是bash内置命令
PATH="$PATH":/home/bin
"$LANG" ->en_US
'$LANG' ->$LANG
unset 取消变量设置值
变量名不能以数字开头
等号左右不能有空格
uname -r 内核版本号
env  & set
echo $? 传回上一个命令的结果  如果是0 表示成功执行该命令
非零代表没有执行成功

locale -a 查询支持的所有语系
/etc/sysconfig/i18n 语系配置文件
read yourname 键盘输入
read -p "pls keyin your name :" -t 30 named ;
-t等待的秒数  不会一直等待用户
declare & typeset 申明变量
不加参数与set一样显示所有变量
declare -a 定义变量为数组类型
-i 整形
-x 定义为环境变量
-r readonly
sum=100+200+300
echo $sum ->100+200+300
declare -i sum=100+200+300
echo $sum ->600
declare -x sum
export | grep sum
declare +x sum  取消
declare -p sum 列出变量的类型
ulimit 限制用户系统资源
ulimit -a 只要是0 表示没限制
ulimit -f 10240限制用户只能创建10M一下的文件
ulimit -a
file size 10M
dd if=/dev/zer0 of=123 bs=1M count=20
file size limit exceede
删除修改变量的值
path=${PATH}
echo ${path#/*kerberos/bin:}
#表示从内容的最前面开始删除至*kerberos/bin: 为止
删除最短的数据
echo ${path#/*:}  因为#只是删除最短的数据所以只删除第一个路径
echo ${path##/*:}
##删除最长的只剩：最后一个path
%从后面开始删除

替换
echo ${path/sbin/SBIN}
替换第一个
echo ${path//sbin/SBIN} 替换所有符合的内容

username=${username-root}
测试如果变量username有值则不变如果没有值则变量设为root
如果变量的空而不是没设置
username=${username:-root}  即可

echo $HISTSIZE history记录多少历史命令
登陆信息
/etc/issue  登陆前的欢迎信息
/etc/motd  登陆后的提示信息

/etc/sysconfig/i18n  语系
/etc/profile  login shell 才会读 tty1-tty6 登陆时要输入用户名密码称为login shell
non-login shell 图形界面打开终端不需要再输入密码
~/.bash_profile
~/.bash_login
~/.profilee
按顺序读取  只会读一个文件
source ~/.bashrc 修改环境配置文件后  执行  这样就不用注销重新登陆了
. ~/bashrc  也可以
stty setting tty
设置一些按键的内容
stty erase ^h
cat > catfile <<"eof"
>123
>123
>eof 结束

partprobe

mount -o remount,usrquota,grpquota /home
mount | grep home
vi /etc/fstab
default,usrquota,grpquota
quotacheck -avug
quotaon -avug
edquota -u/g/t/p
单一用户quota报表
quota -uvs username
quota -gvs username
warn quota

tar -jcvf /...tar.bz2 --newer-mtime=''2013/1/1'' /etc
dump -0uf /root.boot/dump /boot
0 备份登记0 完全备份
u 记录本次dump的时间记录 /etc/dumpdateS
-f 指定备份目录
dump -S /dev/hdc1 查看备份需要多少空间
dump -W 查看分区的备份情况
目录不能使用-u参数只能全备
dump -0jf /root/etc.dump.bz2 /etc
恢复：
restore -tf /root/boot.dump 查看备份的文件
restore -C -f /root/boot.dump 查看文件系统与备份文件的差异
新建分区后执行partprobe 生效
retore -r -f /root/boot.dump 还原整个文件系统 
-i 进入交互模式可还原部分文件
help add delte extract cd ls
extract 开始解压缩
1
n
quit
制作iso镜像
mkisofs -r -v -o /tmp/system.img /root /home /etc
-r 支持linux文件呢系统
-v 显示过程
-o 后面接文件
mount -o loop /tmp/system.img /mnt

dd if=/dev/zero of=/tmp/wkl bs=1M count=512 创建一个512的文件
dd也可以备份：
dd if=/etc/passwd of=/tmp/passwd.bak  将/etc/passwd 被分到passwd.bak中
恢复  dd if=/tmp/passwd.bak of=/etc/passwd

cpio -ocvB > file|device 备份
cpio -icvdu < file|device 还原
cpio -icvt <file| device 查看
find /boot | cpio -ocvB > /tmp/boot.cpio
cpio -icvdu < /tmp/boot.cpio
cpio也可以备份设备文件


vim test.txt
ctrl +z 后台运行 
ls -al 可以看到.man.config.swp
kill -9 %1
终止vim
vim R 恢复

330
last 显示最近登录系统的用户
last | cut -f1 -d ' ' | sort | uniq -c
cat /etc/passwd | sort -t ':' -k 3
uniq -i 忽略大小写
-c 计数
wc -l 行 -w 字数 -m 字符
双向重定向
tee
tee -a file
追加到文件中
ls -l /home | tee ~/homefile 将ls的数据存入homefile中
tr 替换 -d 删除字符
last | tr '[a-z]' '[A-Z]' 将小写字符转换成大写
cat /etc/passwd | tr -d ':' 在输出信息中删除:
col -x 将tab键转换成空格键
cat -A 显示所有特殊按键
cat /etc/man.config | col -x | cat -A | more
join 将两个文件中相同的那行加在一起
head -n 3 /etc/passwd /etc/shadow
root:x:0:0：root:/roo:/bin/bash

root:$加密密码:14120:0:99999:7:::
join -t ':' /etc/passwd /etc/shadow
 root:x:0:0：root:/roo:/bin/bash:$加密密码:14120:0:99999:7:::
-i 忽略大小写
-1 第一个文件用哪个字段来分析
-2 第二个文件用哪个字段分析
head -n 3 /etcc/passwd /etc/group
root:x:0:0：root:/root:/bin/bash

root:x:0:root

join -t ':' -1 4 /etc/passwd -2 3 /etc/group
0:root:x:0:root:/root:/bin/bash:root:x:root

paste 将两个文件同一行放在一起中间以tab 隔开
paste /etc/passwd /etc/shadow
expand 将tab转换成空格键
-t 后面接数字代表多少个字符
grep '^MANPATH' /etc/man.config |head -n 3 | expand -t 6 - |cat -A
unexpand 将空格转换成tab
split 将大文件切割成多个小文件
-b 想要切割成的文件大小
-l 以行数进行切割
split -bl file prefix 切割后文件名的开头
split -b 300k /etc/termcap termcap
将小文件合成一个大文件
cat termcao* >> termcaobacl
ls- al / | split -l 10 - lsroot
- 指的是ls 出来的内容没有特定的文件名
cat /etc/group | paste /etc/passwd /etc/shadow - | head -n 3
先将/etc/group的内容读出来然后与其他两个文件粘贴在一起显示出前3行

cut -d ':' -f1 /etc/passwd | head -n 3 | xargs finger
finger 取得相关账号的说明 xargs finger 将账号的名称变成finger后面的参数
-p 询问用户是否操作
将passwd中所有的账号以finger查阅但一次仅查阅5个账号参数-n
cut -d':' -f1 /etc/passwd | xargs -p -n 5 finger
-e'lp' 查到lp账号时结束
cut -d':' -f1 /etc/passwd | xargs -p -e'lp' finger
有命令不支持管道命令时可以使用xargs
find /sbin -perm +7000 | ls -l  ls不支持管道命令
可以：
find /sbin -perm +7000 | xargs ls -l
tar -cvf - /home | tar -xvf -   前一个命令的输出作为后一个命令的输入；
正则表达式：
grep vi sed awk 等工具程序支持正则表达式
不同语系对正则表达式的影响：
如英文大小写编码顺序：
LANG = C ABCDabcd
LANG=zh_CN aAbBcCdD
grep
 -A3 后面加数字为after 除了列出该行之外后续的n行业列出来
-B before
--color=auto 可将正确的选取数据列出颜色
在~/.bashrc 加上一行 alias grep = 'grep --color=auto' 再source ~/.bashrc 立即生效
分区立即生效partprobe
350f
dmesg 列出内核信息
在文本中查找特定的字符串
grep -n 'the' 123.txt
-v 不包括
-i 不区分大小写
-n 显示行号
如果要查找 test 和taste 可以发现有共同的t?st 存在
grep -n 't[ae]st' 123.txt
grep -n '[^g]oo' 123.txt 查找字符串包括oo 但是前面没有g的
grep -n '[^a-z]oo' 123.txt 查找oo前面没有小写字母的字符串
列出以the 开头的字符串 grep -n '^the' 123.txt
列出开头为小写的行 grep -n '^[a-z]' 123.txt
列出开头不是英文字母的 grep -n '^[^a-zA-Z]' 123.txt
列出以小数点结尾的行  grep -n '\.$' 123.txt
找出空白行  grep -n '^$' 123.txt
去除空白行和注释行 grep -v '^$' /etc/syslog.conf | grep -v '^#'
正则表达式中的 . 表示一定有一个任意字符的意思
* 表示重复前一个0到无穷次的意思
查找 g??d 的字符串  grep -n 'g..d' 123.txt
grep -n 'o*' 123.txt 表示0个或多个o 因此所有数据都会打印出来
oo* 凡是含有o oo ooo oooo 都会列出来
需要至少两个o以上的字符串是 ooo*
.* 代表0个或多个任意字符

找到两个o的字符串 grep -n 'o\{2\}' 123.txt
找出g后面接2到5个o grep -n 'go\{2,5\}g' 123.txt
找到2个o以上 grep -n 'go\{2,\}g' 123.txt
nl 显示文件
将/etc/passwd 内容累出来并打印行号同事删除2到5行
n1 /etc/passwd | sed '2,5d'
只删除第二行  nl /etc/passwd | sed '2d'
删除第三行到最后一行 n1 /etc/passwd | sed '3,$d'
在第二行后即第三行加上 drink tea
n1 /etc/passwd | sed '2a drink tea'
第二行前
nl /etc/passwd | se '2i drink tea'
增加两行以上
n1 /etc/passwd |sed '2a drink tea or ...\
drink beer?'
将2-5行内容替换成 no 2-5number
n1 /etc/passwd | sed '2,5c no 2-5 number'
列出5-7行
nl /etc/passwd | sed -n '5,7p'
sed 's/要被替换的字符/新的字符串/g'
利用sed将文件内的每行结尾的.换成！
sed -i 's/\.$/\!/g' 123.txt    -i直接修改文件内容而不是由屏幕显示
sed -i '$a #this is a test' 123.txt   在文件的最后一行加入#this is a test
删除空白行与注释行
grep -v '^$' 123.txt | grep -v '^#'   ---->扩展正则表达式可以写成 grep -v '^$|^#' 123.txt
printf 格式化打印
printf '%s\t %s\t %s\t %s\t %s\t \n' $ (cat printf.txt)  %s不固定长度的字符串 \t tab
固定字符串长度 printf '%10s %5i %5i %5i %8.2f \n' $ (cat printf.txt |
grep -v Name)
i 整数  s 字符串  f 小数  8位 2位小数
awk
last -n 5 | awk '{print $1 "\t" $3}'   显示第一列和第三列以tab隔开
NF 每行拥有的字段总数
NR 目前处理第几行数据
FS 目前的分隔符
cat  /etc/passwd | awk 'begin {FS=":"} $3 < 10 {print $1 "\t" $3}'

diff 行为单位文本文件
cat /etc/passwd | sed -e '4d' -e '6c no six line ' > passwd.new
sed后面接超过两个以上的动作时，每个动作前面加-e
diff -bBi from-file to-file
-b 忽略一行中的多个空白区别
-B 忽略空白行的区别】
-i 忽略大小写
diff passwd.old passwd.new
4d3  左边的第四行被删除
6c5左边的第六航被替换成右边文件的第五行
cmp 比较二进制文件以字节为单位
patch  将旧文件升级成新文件
diff -Naur passwd.old passwd.new > passwd.patch
path -pN <patch_file <==更新
patch -R -pN < file <==还原
-p后面的N表示取消几层目录的意思
patch -p0 <passwd.patch 更新旧数据
patch -R -p0 <passwd.patch  恢复旧文件的内容
-p0 新旧文件在同一个目录下面不需要减去目录
pr /etc/man.config 文件打印准备加入标题等。
/var/log/message
shell script
#!/bin/bash
read -p "pls input your firstname:" firstname
read -p "pls input your lastname:" lastname
echo -e "your fullname is : $firstname $lastname"
echo $((13%3))
绝对路径相对路劲 bash sh 执行脚本都会使用新的bash环境来执行也就是说是在子进程的bash内执行当子进程结束后变量和操作不会传回父进程中
sh sh02.sh
结束后echo $firstname $lastname 这两个变量在父进程的bash是不存在的
利用source执行脚本在父进程中执行
379
检查/dmtsai 是否存在
test -e /dmtsai 执行完成后并不显示结果
test -e /dmtsai && echo "exist" || echo "not exsit"
-e 是否存在
-f 是否存在且为文件
-的是否存在且为目录
test -r filename 检查文件是否有读权限
test file1 -nt file2
-nt newer than
-ot older than
整数之间判定
test n1-eq n2
eq 相等
ne 不相等
gt 大于
lt 小与
ge 大于等于
le 小于等于
判定字符串数据
test -z string 字符串是否为空
test -n string 字符串是否不是空的
test string1=str2
            !=
test -r filename -a -x filename
-o or
-a  and
! 非
还有一个判断符就是[]
[ -z "$HOME" ] ; echo $?
read -p "pls input (y/n):" yn
[ "$yn" == "Y" -o "$yn" == "y" ] && echo "ok,continue" && exit 0
383
scripname opt1 opt2 opt3 opt4
$0         $1   $2   $3   $4
$# 后接的参数个数
$@ 代表“$1”“$2”“$3”“$4”每个变量是独立的
echo "the script name is ==> $0"
echo "total parameter number is ==> $#"
[ "$#" -lt 2 ] && echo "the number of parameter is less than 2 . stop here." && exit 0
echo "your whole parameter is ==>' $@'"
echo "the first parameter is $1"
echo "the 2nd parameter is $2"
shift 移动变量后面可以接数字表示拿掉最前面的几个参数的意思
echo "total para nukber is $#"
echo "your whole para is '$@'"
shfit
echo "total para nukber is $#"
echo "your whole para is '$@'"
shift 3
echo "total para nukber is $#"
echo "your whole para is '$@'"
sh script one two three four five six
6
1-6
5
2-6
2
5-6
if [];then
fi
read -p "pls input (y/n):" yn
if ["$yn" == "Y"] || ["$yn" == "y"];then
echo "ok,continue"
exit 0
fi
read -p "pls input (y/n):" yn
if ["$yn" == "Y"] || ["$yn" == "y"];then
echo "ok,continue"
elif ["$yn" == "N"] || ["$yn" == "n"];then
echo "oh, interrupt"
else
echo "i do not know what your choice is"
fi
port
www 80
sh 22
ftp 21
mail 25
rpc 111
case $1 in
"hello")
echo "hello, how are you ?"
;;
"")
echo "you must input para"
;;
*)
echo ""
;;
esac
function fname(){
}
function printit(){
echo "your choice is $1"  这个$1与shell script中的$1 不一样参考下面命令的执行
echo "this program will print your selection !"
case $1 in
"one")
 printit 1 这个1就是函数中的$1
;;
esac
如果输入sh script one 就会出现your choice is 1
循环
while [condition]
do
done
until[condition]
don
done
s=0
i=0
while [ "$i" != "100"]
do
  $i = $(($i + 1))
  $s = $(($i+$S))
done
echo "the result of '1+2+...+100' is ==>$s"
for animal in dog cat elephant
do
echo "there are ${animal}s.."
done
read -p "pls input a number, i will count for 1+2+...+your_input:" nu
s=0
for ((i=1;i<=$nu;i=i+1))
do
s=$(($i+$s))
done
echo "the result is $s"
查看script有没有语法错误
sh -nvx script.sh
-n 不执行只是查询有无语法问题
-v 显示脚本内容
-x显示脚本执行过程
xiaobai uid 503
文件的所有者是xiaobai
root vi /etc/passwd
将uid 503随便改成2000
再看文件的所有者是503 因为xiaobai 对应503 改了以后找不到对应的用户所以会显示503
uid 0 root
1-499 系统账号
500-65535可登陆账号
查看用户所属组
有效用户组和初始用户组
groups 列出的第一个组就是当前你的有效用户组新创建的文件属于这个组
切换有效用户组
newgrp users
usermod gpasswd
/var/spool/mail
passwd -l  lock
-u unlock
echo "123456" | passwd --stdin username
passwd nologin  shadow ! passwd -l 使用户无法登陆
passwd -l 就是在shadow 中密码加上!
passwd -S 显示密码的状态
更详细显示密码参数与
change -l username
新建一个用户使得第一次登陆系统必须进行修改密码才能使用
useradd wkl
echo "123456" | passwd --stdin wkl
change -d 0 wkl
usermod -L -U 与 passwd -l -u 相同
usermod -c "test" username -c 账号说明
用户密码在2009/12/31失效
usermod -e "2009-12-31" username
新建用户家目录
cp -a /etc/skel /home/wkl
chown -R wkl:wkl /home/wkl
chmod 700 /home/wkl
userdel -r username 连同用户的家目录一起删除
finger username 查看用户相关信息
chfn change finger
chsh -ls
-l 列出可用的shell 其实就是/etc/shells的内容
-s 设置修改自己的shell
chsh -s /bin/csh;grep vbird /etc/passwd
id 查看自己的相关id 信息
也可以判断系统上有无某个账号
useradd -r 新建系统用户
groupadd -g 指定gid -r 新建系统用户组
group -g 修改gid -n 修改组名
groupdel
gpasswd -A 添加用户组管理员
M 将某些账号加入这个用户组中
r 删除组密码
R 让组的密码栏失效
gpasswd -a add -d del user groupname
useradd -s /sbin/nologin usernmae
ACL access control list 提供传统的owner group other read write exe之外的具体权限设置
可以针对user group mask
启动acl
mount
dumpe2fs -h /dev/hda2
mount -o remount,acl /
vi /etc/fstab
label=/2 / ext3 default,acl 1 1
getfacl 取得某个文件或者目录的acl设置项目
setfacl 设置某个文件或者目录的acl规定
针对用户设定：
setfacl -m u:vbird:rx filename
setfacl -m u::rwx filename 没有用户代表设置文件所有者的权限
查看权限
getfacl filename
针对用户组设置
setfacl -m g:mygroup:rx filename
mask 有效权限用户或者用户组设置的权限必须存在mask的权限设置范围之内
setfacl -m m:r filename
getfacl filename
user:vbird:r-x 有效权限r  vbird+mask 均存在的只有r
子目录继承acl权限设置
setfacl -m d:u:myuser1:rx /srv/projecta
d default
-b 删除所有acl属性
-x 删除后续的acl参数不可与-m合用
-k 删除默认的acl参数
-R 递归设置acl
执行root才能执行的命令执行完毕立即返回
su - -c "head -n 3 /etc/shadow"
sudo /etc/sudoers
sudo -u sshd touch /tmp/mysshd 以sshd身份在/tmp下面新建文件
visudo
root        all=(all) all
用户账户    登陆者的来源主机名可切换的身份可执行的命令
sudo tail -n 1 /etc/shadow
需要输入自己的密码
用户组：
visudo
%groupname all=(all) all
usermod -a -G groupname username
不用输入密码
visudo %groupname all=(all) nopasswd:all
visudo
myuser1 all=(root) /user/bin/passwd
用户myuser1 可以切换成root用户来修改其他用户的密码
但是这样的话可以把root的密码也改了
visudo
myuser1 all=(root) !/usr/bin/passwd,/usr/bin/passwd [A-Za-z]*,!/usr/bin/passwd root
!表示不可执行
别名设置
User_Alias ADMPW = pro1,pro2,pro3,myuser1,myuser2
Cmnd_Alias ADMPWDCOM = !/usr/bin/passwd,/usr/bin/passwd[A-Za-z]*,!/usr/bin/passwd root
ADMPW ALL=(root) ADMPWDCOM
用自己的密码来变成root
visudo
User_Alias ADMPW = pro1,pro2,pro3,myuser1,myuser2
ADMPW ALL=(root) /bin/su -
sudo su -
vi /etc/nologin.txt
this account is system account or mail account.
pls do not use this account to login my linux server.
/etc/passwd shell 改成/sbin/nologin
su - myuser1
就会显示/etc/nologin.txt的内容

PAM 提供了一连串的验证机制
使用passwd命令时如果随便输入字典上面找的到的字符串，passwd就会回报错误信息就是pam的pam_cracklib.so 模块功能
执行passwd后这支程序调用pam的流程是
1 用户开始执行passwd这只程序并输入密码
2 passwd调用pam模块进行验证
3 pam 莫魁岸会到/etc/pam.d/中寻找与passwd同名的配置文件
4 依据/etc/pam.d/passwd内的设置引用相关的pam模块逐步进行验证分析
5 将验证结果传回passwd程序
6 passwd根据结果决定下一个操作重新输入密码或者是通过验证
cat /etc/pam.d/passwd
auth       include system-auto
account     include system-auto
password     include system-auto
验证类型     控制标准  pam模块与参数
验证类型有四种
auth account session passowrd
vbird 只能新建100M的文件且大于90M就会警告
vi /etc/security/limits.conf
vbird soft fsize 90000
vbird hard fsize 100000
ulimit -a
限制pro1用户组每次仅能有一个用户登录系统
vi /etc/security/limits.conf
@pro1 hard maxlogins 1
日志 /var/log/secure /var/log/messages
w who 查看当前系统登录的用户
每个账号最近登录的时间
lastlog  读取/var/log/lastlog
last
who
write vbird pts/2
ctrl+D 结束
mesg n 不接收任何信息 root的信息还会显示
root:mesg n  其他用户无法写信息给root
mesg y
wall 广播所有人收到
wall "this is a test "
mail邮件  /var/spool/mail
mail username@localhost -s "邮件标题"
输入小数点结束
mail vbird -s "nice to see you " < filename
查看邮件 mail & 输入？查阅命令
d 删除
s save
x 不做任何操作离开mail
q 读过的信件离开mail时会移动到~/mbox
/var/spool/mail/vbird 信箱
/home/vbird/mbox 收信箱
mail -f /home/vbird/mbox
pwck 检查/etc/passwd配置文件信息
grpck
pwconv将/etc/passwd内的账号与密码移动到/etc/shadow中
pwunconv将/etc/shadow 内的密码数据写回/etc/passwd中并删除/etc/shadow文件
更新用户密码
echo "username:passwd" | chpasswd -m
默认使用des加密方法 chpasswd -m 使用md5加密方法
也可以使用 echo "passowrd" | passwd --stdin username
手工创建账号
vi /etc/group
grpconv
vi /etc/passwd
pwconv
passwd username
cp -a /etc/skel /home/username
chown -R : /home/username
chmod 700 /home/username
批量添加用户
vi 123.txt
usernames = $(cat 1.txt)
for username in $usernames
do
useradd $username
echo "username" | passwd --stdin $username
change -d 0 $username 第一次登陆强制修改密码
done
quota
mount -o remount,usrquota,grpquota /home
mount | grep home
重新挂载系统会更新/etc/mtab
vi /etc/fstab
default,usrquota,grpquota
umount /home
mount -a
mount | grep home
quotacheck -avug
ll -d /home/a*
/home/aquota.group
/home/aquota.user
quotaon -avug
edquota -u username -g groupname -t 修改宽限时间
-p 范本账号 -u 新账号
quota 单一用户的报表
quota -uvs username
quota -gvs groupname
整个文件系统的报表
repquota -auvs
warnquota 对超出限额的发出警告
mail 查看
邮件信息在/etc/warnquota.conf中
直接在命令中设置quota的值
setquota -u|g name block(soft) block(hard) inode(soft) inode(hard) 文件系统
磁盘列阵
4个作为raid 1个备用
mdadm --create --auto=yes /dev/md0 --level=5 --raid-devices=4 --spare-devices=1 /dev/hda{6,7,8,9,10}
mdadm --detail /dev/md0
mkfs -t ext3 /dev/md0
mount /dev/md0 /mnt
mdadm --manage /dev/md[0-9] --add device --remove device --fail device
--fail 将后面的设备设置为出错的状态
mdadm --manage /dev/md0 --fail /dev/hda8
mdadm --detail /dev/md0
新建新的分区
mdadm --manage /dev/md0 --add /dev/hda11 --remove /dev/hda8
mdadm --detail /dev/md0
mdadm --detail /dev/md0 | grep -i uuid
vi /etc/mdadm.conf
ARRAY /dev/md0 UUID=.....
vi /etc/fstab
/dev/md0 /mnt ext3 defaults 1 2
umount /dev/md0;mount -a
472
关闭软件raid
umount /dev/md0
vi /etc/fstab
直接关闭/dev/md0
mdadm --stop /dev/md0
cat /proc/mdstat
vi /etc/mdadm.conf

LVM
pvcreate
pvscan
pvdisplay
pvremove
pvcreate /dev/hda{6,7,8,9}
vgcreate -s 16M vbirdvg /dev/hda{6,7,8}
vgextend vbirdvg /dev/hda9
lvcreate -L 1234M -n vbirdlv vbirdvg
mkfs -t ext3 /dev/vbirdvg/vbirdlv
放大lv容量
pvcreate /dev/hda10
vgextend vbirdvg /dev/hda10
lvresizem -L + 1000M /dev/vbirdvg/vbirdlv
dumpe2fs /dev/vbirdvg/vbirdlv
resize2fs /dev//vbirdvg/vbirdls
缩小Pv容量
pvdisplay
pvscan
resize2fs /dev/vbirdvg/vbirdlv 6900M 这时会显示不支持在线直接进行缩小文件系统
umount /mnt/lvm
resize2fs /dev/vbirdvg/vbirdlv 6900M
这时会要求先进行磁盘检查
e2fsck -f /dev/vbirdvg/vbirdlv
resize2fs /dev/vbirdvg/vbirdlv 6900M
lvresize -l -89 /dev/vbirdvg/vbirdlv
pvmove /dev/hda6 /dev/hda10
vgreduce vbirdvg /dev/hda6
pvremove /dev/hda6
vgcreate vgscan vgdislpay vgextend vgreduce vgremove
lvcreate lvscan lvdisplay  lvextend lvreduce lvremove lvresize
lvm 还有一个功能是系统快照
利用lvcreate新建系统快照区取名为vbirdss 给予60个PE
lvcreate -l 60 -s -n vbirdss /dev/vbirdvg/vbirdlv
at crontab
/etc/init.d/atd restart
chkconfig atd on
at /ect/at.allow /etc/at.deny
先寻找/etc/at.allow 只有卸载这个文件中的用户才能使用at 如果at.allow不存在就寻找at.deny 文件中的用户不能使用不在文件中的用户可以使用
如果两个文件都不在那么只有root可以使用at命令
再过5分钟将/root/.bashrc 寄给root
at now + 5 minutes
/bin/mail root -s "testing at job " < /root/.bashrc
ctrl + d
at 23:00 2009-03-17
/bin/sync
/sbin/shutdown -h now
在/tmp中执行at now 输入mail root -s "test" < .bashrc 显示的是/tmp/.bashrc
atq atrm
batch 系统有空时才进行的后台任务
batch 23:00 2009-3-17
sync
shutdown -h now
batch 也使用atq atrm 来管理
/etc/cron.allow
/etc/cron.deny
crontab 工作会记录到/var/spool/cron/username
日志文件 /var/log/cron
每天12:00发邮件给自己
 0 12 * * * mail username -s "testing" <filename
分小时日月星期
/5 每个n单位间隔
可唤醒停机期间的工作任务用于并非24小时一直开机的系统  anacron 检测停机期间应该执行但没有进行的crontab任务
ctrl + z放到后台暂停
jobs 查看
fg %jobnumber 拉回前台继续执行
bg %jobnumber 放到后台继续进行
kill -9 %jobnumber
命令放到后台进行如果以远程连接的方式登录主机在工作尚未结束的情况下面脱机了工作将会被终端掉
这时可以使用at命令还有就是nohup 可以让你在脱机或注销后还能让工作继续进行
nohup 命令与参数 & 放到后台进行
ps aux ps -ef  top动态
仅查看自己的bash相关进程 ps -l
僵尸进程最后会接上 <defunct>
top 每次更新进程信息时间为5s 但是可以通过-d 3s 来进行修改
自己bash pid 可由$$变量取得
pstree 查到进程相关性
init进程pid 为1
nice 优先级 -20 19
nice -n -5 vi &
renice 找出自己的bashpid 并将优先级调整到10
ps -l
renice 10 18625
free 查看内存使用情况
free -m  显示目前系统的内存容量
查看系统内核相关信息 uname
输出系统基本信息 uname -a
uptime 查看系统启动时间与工作负载
netstat 跟踪网络
分析内核产生的信息
输出所有内核开机时的信息 dmesg | more
dmesg | grep -i hd 查找开机时候硬盘相关信息
网卡信息 dmesg | grep -i eth
检测系统资源变化检测cup 内存磁盘输入输出状态
统计目前主机cpu状态每秒1次共3次
vmstat 1 3
系统上面所有磁盘的读写状态
vmstat -d
查询整个系统的suid sgid文件 find / -perm +6000
/proc/* 内存中的数据都写入到这边个目录下面
init 进程的pid是1 相关信息都写入/proc/1/*中


通过文件找出正在使用该文件的程序fuser 比如卸载时系统显示device is busy 表示某个进程在使用该文件系统可以使用fuser来跟踪
找出目前所在目录的使用pid /所属账号权限
fuser -uv .
找到所有使用到/proc这个文件系统的进程
fuser -uv /proc 不会显示任何数据因为没有进程会使用/proc这个目录会被使用到的是/proc下面的文件所以应该 fuser -muv /proc
找到/var下面属于fifo类型的文件并且找出访问该文件的进程
find /var -type p
fuser -uv /var/gdm/.gdmfifo
试图删除该pid 且询问是否删除
fuser -ki /var/gdm/.gdmfifo
反过来列出被进程代开的文件名 lsof
列出目前系统上所有已经被打开的文件和设备
lsof
-a 同时成立才显示结果
-U 列出系统的socket文件类型
-u 后接username 列出该用户相关进程打开的文件
+d 后接目录找出该目录下已经被打开的文件
列出root所有进程打开的socket文件 lsof -u root -a -U
列出目前系统上面所有被启动的周边设备
lsof +d /dev
显示出属于root的bash这个进程所打开的文件
lsof -u root | grep bash
pidof 找出某个正在执行的进程的pid
pidof -sx program_name
勒出目前系统上init以及syslogd这两个进程的pid
pidof init syslogd
dac 自主访问控制
selinux mac 委托访问控制
selinux 通过mac方式管控进程控制主体是进程而不是用户
selinux 提供两个主要策略 targeted 针对网络服务的显示比较多针对本机限制比较少是默认策略
strict 完整的selinux 限制限制方面较为严格
selinux支持3中模式
enforcing 强制模式
permissive 宽容模式会有警告信息但不会实际显示可用于调试
disable 关闭selinux
查看当前的selinux模式
getenforce
查看selinux策略
sestatus
selinux配置文件 vi /etc/selinux/config
查看内核有无关闭selinux vi /boot/grub/menu/lst
kernel /vmlinux-2.6.18-92.e15 ro root=LABEL=/1 rhgb quiet selinux=0 如果要启动selinux 则不可以出现selinux=0的字样在kernel后面
selinux enforcing permissive 模式转换
setenforce 0 转换成permissive模式 1 转换成enforcing 模式
首页放在echo "this is my first web page" > /var/www/html/index.html
在浏览器输入http://127.0.0.1
getsebool -a
setsebool -P 直接写入配置文件
setsebool -P httpd_enable_homedirs=0
standalone daemon super daemon xinetd
atd  d 表示daemon
查看服务器端口 /etc/services
/etc/init.d/* 启动脚本
/etc/sysconfig/* 各服务初始化环境配置文件
/etc/xinetd.conf /etc/xinetd.d/* super daemon 配置文件
/etc/* 各服务各自的配置文件
/var/lib/* 个服务产生的数据库
/var/run/* 各服务的程序的pid记录处
super daemon管理服务的启动
如果要启动rsync这个服务
先修改配置文件
vim /etc/xinetd.d/rstnc
disable=no
/etc/init.d/xinetd restart
grep 'rsync' /etc/services 查看启动的端口号
netstat -tnlp | grep 873 启动的并非rsync 而是xinetd 因为它要控制rsync
super daemon的配置文件 /etc/xinetd.conf
任何一xinetd管理的服务器都可以通过/etc/hosts.allow /etc/hosts.deny 来设置防火墙
或者该服务的程序支持tcp wrappers 函数功能时那么防火墙设置就能够以这两个文件来处理
测试shhd httpd 这两个程序有无支持tcp wrappers的功能
lld $ (which sshd httpd)
重点在于软件有没有支持libwrap.so那个函数库
配置语法：
<服务即程序名称> : <ip or 主机名> ： <操作>
vim /etc/host.deny
rsync : 127.0.0.100 127.0.0.200 :deny
allow优先
第一个或第二个字段特殊参数：
all 代表全部的program_name 或者ip都接受的意思
local 代表来自本机的意思
unknown 代表不知道ip或者是domain或是服务时
known 代表为可解析的ip domain等信息时
tcp wrappers 特殊功能
首先确认是否安装了tcp_wrappers、spawn 可以利用后续的shell来进行额外的工作且具有变量的功能主要变量内容为%h hostname %a address %d daemon
twist 立刻以后续的命令进行且执行完后终止该次连接的请求
vim /etc/hosts.deny
rsync : all : spawn (echo "security notice from host $(/bin/hostname)";\
echo; /usr/sbin/safe_finger @%h | \
/bin/mail -s "%d-%h security" root & \
:twist (/bin/echo -e "\n\nWARNING connection not allowed.\n\n")
找出目前系统开启的网络服务有哪些
netstat -utlp
找出所有的监听网络的服务 netstat -lnp查看你所有服务的状态 service --status-all
chkconfig ntsysvchkconfig --list --level on / off
ntsysv --level
设置自己的系统服务
chkconfig --add --del service name
/var/log/cron
/var/log/dmesg 记录系统开始时内核检测过程所产生的信息
/var/log/lastlog 可以记录系统上面所有账号最近登录系统是的相关信息
/var/log/maillog /var/log/mail/* 记录邮件往来信息
/var/log/messages 系统发生的错误信息
/var/log/secure 只要涉及输入账号密码的如那件  登录信息都会记录到这个文件
/var/log/wtmp /var/log/faillog 记录正确错误登录系统的账户信息
/var/log/httpd/* /var/log/news/* /var/log/samba/* 网络服务日志信息
syslogd 服务统一管理日志文件
记载内核信息的日志文件服务 klogd
logrotate 日志文件轮替处理日志文件容量与更新的问题
syslog的配置文件 /etc/syslog.conf mail.info info 只是一些自己信息说明 . 表示比后面那个等级高的信息含该等级 /var/log/maillog 存放日志信息的路径
等级排列：
info
notice
warning
err
crit
alert
emerg
由低到高
news.*;cron.* /var/log/cronnews
news.=warn;cron.=warn  /var/log/cronnews.warn    .=指定等级
messages这个文件需要记录所有信息除了cron mail news相关信息
*.*;news,cron,mail.none /var/log/messages
*.*;news.none;cron.none;mail.none /var/log/messages
lsattr chattr
i root都不能删除而且不能新增数据
a 只能被增加不能被删除
chattr +a /var/log/messages
lsattr /var/log/messages
日志文件服务器
server端
/etc/sysconfig/syslog
将sysylogd_options="-m 0" 改为 syslogd_options="-m 0 -r"
/etc/init.d/syslogd restart
netstat -lunp | grep syslog 端口514
client端
vim /etc/syslog.conf
*.* @192.168.1.100  所有日志记录都传送到这个日志主机
日志文件的轮替 logrotate 参数文件  /etc/logrotate.conf 主要的配置文件
/etc/logrotate.d/ 目录该目录里面的文件都会被主动读入主要配置文件中进行
logrotate -vf logfile
v 启动显示模式会显示logrotate运行的过程
f 不论是否符合配置文件的数据强制每个日志文件都进行rotate操作
logrotate -v /etc/logrotate.conf
自定义日志文件的轮替功能
chattr +a /var/log/admin.log
开始新建logrotate 配置文件增加一个文件在/etc/logrotate.d内就对了
vi /etc/logrotate.d/admin
/var/log/admin.log{
monthly 每个月进行一次
size=10M 文件容量大于10M则开始处置
rotate 5 保留5个
compress 进行压缩
sharedscripts
prerotate
 /usr/bin/chattr -a  /var/log/admin.log
endscript
sharedscripts
postrotate
/usr/bin/killall -HUP syslogd
/usr/bin/chattr +a /var/log/admin.log
endscript
}
logrotate -v /etc/logrotate.conf
日志分析程序
logwatch
启动流程
加载bios的硬件信息并进行自我测试并依据设置取得第一个可启动的设备
读取并执行第一个启动设备内的mbr的boot loader 即是grub spdisk等程序
依据bootloader的设置加载kernel kernel会开始检测硬件加载驱动程序
启动Init进程取得相应的runlevel
根据运行级别启动相应服务
执行/etc/rc.d/rc.local
启动终端程序启动登陆进程用户登陆
内核文件存放在 /boot/vmlinuz
ls --format=single-column -F /boot
先装windows再装Linux windows会把linux的loader覆盖掉 windows的loader默认不具有可控制权转交的功能因此不能使用windows的loader来加载linux的Loader 而linux可以
用户自定义开机启动程序
写入/etc/rc.d/rc.local
/etc/rc.d/rc.sysinit 准备系统的环境设置
启动过程会用到的配置文件大多放在/etc/sysconfig/目录下面
/etc/sysconfig/* 下面几个重要的文件
authconfig
设置用户身份认证的机制
clock设置linux主机的时区
il8n 设置语系
keyboard mouse
network 可以设置是否启动网络以及设置主机名还有网关等重要信息
network-scripts 设置网卡
查看当前runlevel runlevel
内核 /boot/vmlinuz 或 /boot/vmlinuz-version
内核解压缩所需RAMDisk /boot/initrd
内核模块 /lib/modules/version/kernel 或 /lib/modules/$(uname-r)/kernel
内核源码 /usr/src/linux 或 /usr/src/kernels
内核版本 /proc/version
系统内核功能 /proc/sys/kernel
加密技术 md5 des
查看目前内核加载了多少模块
lsmod
列出mii这个模块的相关信息
modinfo mii
depmod 解决模块之间的依赖性
 用户自行加载模块
insmod /full/path/module_name param
rmmod module 删除模块
但是自行建立模块不能解决依赖性问题
modprobe cifs  加载cifs模块
Modprobe -r cifs 删除模块
-c 列出目前系统所有模块
modprobe vfat
lsmod | grep vfat
modprobe -r vfat
内核模块额外参数设置 /etc/modprobe.conf
mbr是整个硬盘的第一个sector内的一个块大小446bytes 所以linux将Bootloader 的程序代码执行与设置值加载分为两个阶段
stage1 执行bootloader主程序  安装在mbr
stage2 主程序加载配置文件配置文件都放在/boot/grub 安装在文件系统中
menu.lst->/boot/grub.conf 
grub 对硬盘的识别 (hd0,0) 第一个0 第一个硬盘第二个0 第一个分区
配置文件 /boot/grub/menu.lst
/boot/initrd 虚拟文件系统
1 直接指定内核启动
vim /boot/grub/menu.lst
default=0 默认启动选项使用第一个启动菜单
timeout=5 5秒内未动使用默认菜单启动
splashimage=(ho,0) /grub/splash.xpm.gz 后台图示所在文件
hidedenmenu 隐藏完整菜单界面
title CentOS (2.6.18-92.e15)  第一个菜单的内容
root (hd0,0)
kernel /vmlinuz-2.6.18.92.e15 ro root=label=/1 rhgb quiet
initrd /inited-2.6.18-92.e15.img
利用chain loader 转交控制权
vim /boot/grub/menu.lst
....
title windows partition
root (hd0,0)  设置使用此分区
chainloader +1 +1可以想象成第一个扇区即boot sector


rootnoverify (hd0,0) 不检验此分区
chainloader +1
makeactive 设置此分区为活动的
gru吧还可以隐藏分区
hide (hd0,4)  隐藏这么分区
initrd 提供启动过程中所需要的最重要的内核模块需要Initrd是因为内核模块存放在/lib/modules/$(uname -r)/kernel/中
这些模块必须要根目录被挂载时才能够被读取但是内核本身不具备磁盘的驱动程序时当然无法挂载根目录也就没有办法取得驱动程序
initrd可以将/lib/modules/...内的启动过程当中一定需要的模块打包成一个文件名字就是Initrd 然后在启动时通过主机bios的int13硬件功能将该
文件读出来解压缩并且initrd在内存内会仿真称为根目录由于此虚拟文件系统initial ram disk 主要包含磁盘与文件系统的模块因此
我们内核最后就能认识实际的磁盘能够进行实际根目录的挂载 initrd内所包含的模块都是与启动过程有关的
 主要以文件系统级硬盘模块为主
以mkinitrd创建一个Initrd虚拟磁盘文件
mkinitrd -v  --with=模块名称 initrd文件名内核版本
mkinitrd -v initrd_$(uname -r) $(uname -r)
增加8139too 这个模块的initrd文件
mkinitrd -v --with=8139too initrd_vbirdtest $(uname -r)
将grub 安装在目前系统的mbr下面系统为/dev/hda
grub-install /dev/hda
grub-install --root-directory=/home /dev/hda3
home为独立的/dev/hda3 安装grub 到/dev/hda3
grub
root (hdx,x)选择含有grub目录的那个分区代号
find /boot/grub/stage1 看看能否找到安装信息文件
find /boot/vmlinuz 看看能否找到内核文件
setup (hdx,x) 或setup (hdx)      将grub安装在boot sector 或mbr中
quit 离开
为grub加密码
grub-md5-crypt
vim /boot/grub/menu.lst
password --md5 加密的密码
如果/etc/inittab设置错误导致无法开机可以告诉内核不要执行init 该调用bash
kernel /vmlinuz-2.6.18-92.e15 ro root=LABLE=/ rhgb quiet init=/bin/bash
file /bin/bash

备份
dd if=/dev/sda of=/dev/sdb
使用cpio备份还原
find / -print | cpio -covB > /dev/st0
cpio -iduv < /dev/st0
完整备份
dump -0uf /backupdata/home/dump /home
dump -1uf /backupdata/home.dump.1 /home
tar -zcvf
源码编译安装
tar
./configure --prefix=/opt/fcitx
make 
make install

尚观视频教程
文本处理及正则表达式
sort -t: +2 -n  /etc/passwd  按照第三列排序 -r反向排序
查找只包含shrek的行：
grep '\<shrek\>' /etc/passwd
du | sort -n -r | head -n 3 | cut -f2
cut -d: -f2-4 -c1-5
grep -A5 -B5 shrek /etc/passwd A after B before 显示包含shrek子都的上下5行
grep -v -l -R -c -A2 -B2
wc -l -w -c 行单词字符
cut -d: -f7 /etc/passwd | sort | uniq
diff a.txt b.txt
2a3
>ttt
第二行后面加了一行内容为ttt
4c5 第一个文件的第四行第二个文件的第五行
<2322 第一个文件内容
---
>1234566 第二个文件内容
 
grep 's.*k' a 查找a文件中包含s.......k的行
grep 'shrek$' a 查找以shrek结尾的行
grep '.*shrek$' a
grep '^shrek' a 以shrek开头
\<s..k\> 单词已s开头已k结尾中间有两个字符
 
\<aaa 单词以aaa 开头
a\{18\} a重复18次
grep '.\{40,\}' /usr/share/dict/words
查看文件中单词长度超过40的单词
grep '^i.\{18\}n$' /usr/share/dict/words
查看以i开头n结尾中间有18个字符的单词 i18n
. 任意一个字符 a* .*
\. \*
grep -v '^#' /ect/squid/squid.conf | grep -v '^$'
grep '^[abc]' /etc/passwd  以a 或者b或者c开头的
 
grep '^[a-z]' /etc/passwd
grep '^[^a-t]' /etc/passwd
a* 0 1 2 3 4个a
a?表示一个或0个单独的a
 
ls /bin/*sh
 
shell脚本编程
 
echo -en "\\033[0;32m" 改变界面显示的颜色绿色 rese
如果开头没有#!bash 会自动以$SHELL 变量的shell执行
 
/bin/sh /bin/bash 一样的有一个软连接
 
vi a
#!/bin/sh
echo $1 \$1
echo $2 \$2
echo $3 \$3
echo $# \$\# 
echo $? \$\?
echo $$ \$\$
$#共有几个参数
$? 0成功执行
 
read -p "please input your name:" -t 30 AAA
echo "hello $AAA"
 
printf  "\t hello shrek \t hi \n"
 
如果脚本里设置了一个变量
vi b
export bbb=shrek
 
sh b  这个时候再echo $bbb 值为空的因为执行脚本的时候会进入到一个子shell中
如果要在当前的shell下执行 . ./b or . /tmp/b
./b 其实就是执行当前路劲下的b脚本
unset i
 
./b 要求文件具有可执行权限  sh b 不需要
 
bash -v ./b 显示执行的过程
还是看不出来
bash -vx ./b
 
#!/bin/bash
usage(){
echo "sh $0 yourname"
}
if [ $# -eq 1 ]
then
yourname=$1
echo "hello $youranem "
else
usage
fi
 
pgrep java  相当于 ps -ef | grep java | grep -v "grep" | awk '{print $2}'
 
#!/bin/sh
AAA=`pgrep httpd`
[ -z $AAA ] && echo 'httpd is not running!' && exit
for i in $AAA
done
kill -9 $i
done
echo httpd is killed
 
for file in `find ./app_conf -type f`
do
 sed -i 's#/home/123#/home234#g' $file
done
echo "done"
 
for aaa in `seq 1 100`
do
echo -n "$aaa "
sleep 1
done
 
#!/bin/sh
while true
do
read AAA
if [ $AAA = "ddd" ]
then
break
fi
done
 
sed -e 's/root/shrek/g' /etc/passwd >  /tmp/a
 
sed -n -e '/shrek/p' /etc/passwd
         '/\<shrek\>/p' /etc/passwd  包含shrek单词的
 
sed -e '/bash/d' /etc/passwd
 
sed -n -e '/\<shrek\>/s/bahs/nologin/p' /etc/passwd
 
sed -e '/^#/d' -e '/^$/d' /etc/passwd
 
sed -e '/bash/s/shrek/root/g' /etc/passwd 查找bash的行并替换shrek为root
 
sed -e 's/mike/todd/g' -e 's/good/better/g' file
 
sed -e 's/mike/todd/g;s/good/better/g' file
 
vi sss
s/shrek/root/g
s/bash/nologin/g
 
sed -f sss /etc/passwd 相当于sed -e 's/mike/todd/g' -e 's/good/better/g' file
 
chkconfig --list | awk '$1=="httpd"{print $5}'
 
chkconfig --list | awk 'BEGIN{iii=0} {if（$5=="3:on"）iii=iii+1}END{print iii}'
 
awk -F: 'BEGIN{iii=0}{if ($7="/sbin/nologin") iii=iii+1}END{print iii}' /etc/passwd
 
 
awk -F: '{print $1 "uid is " $3 }' /etc/passwd
 
hostname
/etc/hosts
/etc/sysconfig/network
 
uname -a
last
lastlog
/var/log/messages 系统报错日志
/var/log/dmesg 核心启动日志
/var/log/maillog 邮件系统日志
/var/log/boot.log 系统引导过程日志
/var/log/syslog 记录警告信息
/var/log/wtmp 永久记录用户登录时间
/var/log/xferlog 记录ftp会话
/var/log/secure 安全信息
/var/log/cron 记录守护进程派生子进程
 
top
?帮助 M按内存排序 k kill r调整进程优先级  >< 上下翻页
ps aux -ef
kill -l
killall -9 httpd
skill -9 pts/2
skill -9 shrek
pkill -u shrek
pstree
进程的状态
s sleeping
t stop
r run
D deep sleeping
z 僵尸进程
nice进程优先级 -20--19 高-低
nice -n -10 updatedb &
默认优先级0
renice  -10 pid
 
init进程的pid 是1 是所有进程的父进程pstree
 
vi &
vi &
vi &
jobs
kill %1 or ps -ef | grep vi
fg %3 拉回前台
bg %3 放回后台
ctrl +Z 放到后台暂停 bg %1 再后台继续运行
 
nohup updatedb &  退出当前回话后任然继续执行
 
find / -name ssss &
 


grep -E 使用扩展正则表达式 grep -E 可取代传统的egrep
-F 匹配固定的字符串
-i 忽略大小写
-l 列出匹配的文件名称
-q quite 匹配的行不会显示为标准输出
-s 不显示错误信息通常和-q 并用
-v 现在不匹配的行
 
tol.toy  tol和toy之前有一个字符
tol.*toy 中间没有或者有多个字符
 
rpm -ivh  -e --nodeps httpd
i install v view h 进度条  -e 删除   --nodeps 忽略依赖
 
rpm -ivh --aid --aid 解决依赖关系 redhat4之前之后是yum
rpm -ivh --force  覆盖安装
rpm -ivh --nodeps
 
rpm -ivh a.rmp b.rmp c.rpm
rpm -ivh *.rpm
 
rpm -qa | grep httpd  q查询 a all
查看安装了哪些包
rpm -Uvh ...rpm  升级安装软件已经安装的升级没有安装的先按安装
    -F 没有安装不会先安装 -Fvh *.rpm
 
rpm -q httpd-manual
    -ql 列出安装包里的所有文件
    -qi i info  包的详细信息
 
fdisk -l /dev/sda1
 
 
 
 
 
 
Linux traceroute
windows tracert
 
cut -c1-3 /etc/passwd 截取第一个到第三个字符
cut -d ":" -f 1,3 student.txt
cat /etc/passwd | greo /bin/bash | grep -v root |cut -d ":" -f 1
中间不能使空格作为分隔符
 sed -i/-n/-e '2p/a/i/d/c' .txt
-i 直接修改文件
-n 只显示处理过的行通常与 '2p' 一起使用
-e 后面接多个命令‘s/gao//g ; s/chao//g’.txt
a 行后插入
i 行前插入
p 显示
c 替换行
s 替换字符串
 
awk
awk '条件1 {动作1} 条件2{动作2}' .txt
awk '{printf $2 "\t" $6 "\n"}' .txt
print 最后不用加"\n" 换行  printf 要的(不自动加换行)
输出文件的第二和第六列
df -h | awk '{print $1 "\t" $5}'
df -h | grep sda5 | awk '{printf $5}' | cut -d "%" -f 1
awk 'BEGIN{print "tst!!"} {print $2 "\t" $5}' .txt
BEGIN 在打印列之前先显示tst!!
awk 'BEGIN{FS=":"}{print $1 "\t" $3}' /ect/passwd
FS 指定分隔符
相反的END在所有都执行结束后再执行END
awk 'BEGIN{print "123"} END{print "222"} {print $2}' .txt
cat student.txt | grep -v name | awk '$6>87 {printf $2 "\n"}'
 
sort -f 忽略大小写 -n 以数值排序 -r 发向 -t 制定分隔符
sort -n -t ":" -k 3,3 /etc/passwd  以第三个字段排序
 
wc -l 统计行数 -w 统计单词数 -m  字符
df -h | wc -l
test -e /root/txt
echo $?
返回值0 上次命令执行正确
[ -e /rott/txt ]
判断文件是否存在
[ -d /root ] && echo "yes" || echo "no" 如果root 使目录返回Yes  否则返回no
 
[ -f /ect/passwd ] && echo "yes" || echo "no"
 
-r 判断文件是否存在并且是否有读权限 -w -x
不区分所有者所属组其他使哪个有读权限
-nt  两个文件修改时间哪个新
 
-ot 旧
 -ef 判断两个文件inode号是否一致
 
-eq
-ne
-gt
-lt 判断数值
-ge
-le
[ 23 -gt 22 ] && echo yes || echo no
 
-z 字符串是否为空
-n 判断字符串是否为非空
字符串1==字符串2
字符串1!=字符串2
 
name=sc
[ -z "$name" ] && echo yes || echo no
 
aa=abc
bb=abc
[ "$aa" = "$bb" ] echo yes || echo no
 
判断1 -a 判断2 同时成立为真
-o 或
! 非
 
aa=11
[ -n "$aa" -a "$aa" -gt 23 ] && echo "yes" || echo no
 
if [ 条件判断是 ];then
程序
fi
if [ 条件判断是]
then
程序
fi
 
#!/bin/bash
#统计跟分区使用率
rate=$(df -h | grep "/dev/sda3" |awk '{print $5}' | cut -d "%" -f 1)
if [ $rate -ge 80 ]
then
 echo "Warning! /dev/sda3 is full!!"
fi
 
if [ 条件判断是 ]
then
 条件成立，执行的程序
else
 条件不成立，执行另一个程序
fi
 
备份
 
date +%y%m%d 只显示年月日
date=$(date +%y%m%d)
size=$(du -sh /var/lib/mysql)
 
#!/bin/bash
 
date=$(date +%y%m%d)
size=$(du -sh /etc)
if  [ -d /tmp/dbback ]
 then
      echo "date is : $date" >  /tmp/dbback/db.txt
      echo "size is : $size " >> /tmp/dbback/db.txt
      cd /tmp/dbback
      tar zcvf etc_$date.tgz /etc db.txt &> /dev/null
      rm -rf /emp/dbback/db.tx
else 
      mkdir /tmp/dbback
      echo "date is : $date" >  /tmp/dbback/db.txt
      echo "size is : $size " >> /tmp/dbback/db.txt
      cd /tmp/dbback
      tar zcvf etc_$date.tgz /etc db.txt &> /dev/null
      rm -rf /emp/dbback/db.txt
fi
 
查看apache是否正常启动：
#!/bin/bash
 
port=$(nmap -sT 192.268.1.156 | grep tcp | grep http | awk '{printf $21}')
if [ "$port" == "open" ]
 then
 echo "$(date) httpd is ok !"  >> /tmp/httpd_acc.log
else
  /etc/rc.d/init.d/httpd restart &/dev/null
 echo "$(date)httpd reboot!!" >>/tmp/httpd_err.txt
fi
 
#！/bin/bash
 
read -p "pls input a filename : " file
 
if [ -z "$file" ]
 判断file 变量是否为空
then
echo "Error ,pls input a filenam "
exit 1     #如果什么都没输入然后echo $? 显示的返回值就是1
elif [ ! -e "$file" ]
判断文件是否存在
then
 echo "file doesnot exist!"
exit2
elif [ -f "$file" ]
判断文件是否为普通文件
 then
echo "$file is a regulare file"
elif [ -d "$file" ]
判断file是否是目录
then
echo "$file is a directory"
else
echo "$file is an other file"
fi
 
case $变量 in
 
"值1"）
如果变量值等于值1，执行程序1
；；
"值2")
 执行程序2
；；
 
*）
如果都不是以上的值执行此程序
;;
esac
 
 
#!/bin/bash
read -p "pls input yes or no :" -t 10 (等待10s) answer
case $anser in
"yes")
 echo "your input is yes"
;;
"no")
 echo "your input is no"
*)
echo "unkown input"
;;
esac
 
#!/bin/bash
echo 'if you want to go to shanghai ,pls choose "1"'
echo 'if you want to go to beijing ,pls choose "2"'
echo 'if you want to go to wuxi ,pls choose "3"'
read -p "your choose is ?" -t 10 choose
case $choose in
"1")
echo "your are going to shanghai now"
;;
"2")
echo "you are going to beijing now"
;;
"3")
echo "your are going to wuxi now"
;;
*)
echo "........"
esac
 
 
 
for 循环
 
for 变量in 值1值2值3
do
程序
done
 
#!/bin/bash
for time in morning noon afternoon evening
do
echo "this time is $time"
done
 
for i in 1 2 3 4 5 6
do
echo "$i"
done
循环管输出 1 2 3 4 5 6
分别讲1-6复赋值给i
 
 
批量解压缩包
 
#!/bin/bash
ls *.tgz > ls.log
for i in $(cat ls.log)
do
tar zxvf $i &> /dev/null
done
 
ls *.tgz >ls.log
y=1
for i in $(cat ls.log)
do
echo $y
y=$(($y+1))
done
 
1+...100
#!/bin/bash
s=0
for ((i=1;i<=100;i=i+1))
do
s=$(($s+$i))
done
echo "the sum of 1+2+...+100 is $s"
 
批量添加用户
#!/bin/bash
read -p "pls input username:" -t 10 name
read -p "pls input number of users:" -t 10 num
read -p "pls input passwd ofr users:" -t 10 pass
if [ ! -z "$name"  -a ! -z $num -a ! -z $pass]
then
y=$(echo $num | sed 's/[0-9]//g')
if [ -z $num ]
then
for ((i=1;i<=$num;i=i+1))
do useradd $name$num
echo $pass | passwd --stdin $name$i
done
fi
fi
 
while [ 条件判断是 ]
do
程序
done
 
#!/bin/bash
i=1
s=0
while [ $i -le 100]
do
s=$(($s+$i))
i=$(($i+1))
done
echo "the sum is : $s"
 
until与while相反
#！/bin/bash
i=1
s=0
until [ $i -gt 100 ]
循环知道变量的值大于100 就停止循环
do
s=$(($i+$s))
i=$(($i+1))
done
echo "the sum is $s"
 
:512
set nu
set nonu
$ 行尾 0 行首
：set ic 不区分大小写
:set noic 区分大小写
%s/old/new/g
2,5s/old/new/g
 
write kailei
写内容
ctrl + D
wall hello 向所有用户发送
 
ping -c 5 ip -c ping的次数
 
traceroute www.baidu.com
 
cat 123.txt | tee -a cpoy1 cpoy2 copy3
echo 123 | tee - 重复输出字符串一次 -- 两次
 
crontab -e
* * * * * 任务
分小时日月星期 0和7代表星期天
crontab -l 查看
-r 停止

 禁止root 登录:
1 修改/etc/ssh/sshd_config
    查找“#PermitRootLogin yes”，将前面的“#”去掉，短尾“Yes”改为“No 保存退出 
2  重启ssh服务
3 用普通用户登录 su 到root

禁止所有用户su 到root用户

为了更进一步加强系统的安全性，有必要建立一个管理员的组，只允许这个组的用户来执行“su -”命令登录为root用户，而让其他组的用户即使执行“su -”、输入了正确的root密码，也无法登录为root用户。在UNIX和Linux下，这个组的名称通常为“wheel”。
1:添加一个用户
[root@Linuxidc.com ~]# useradd dongee
[root@Linuxidc.com ~]# passwd dongee
2:把dongee用户加入Wheel组：
[root@Linuxidc.com ~]# usermod -g wheel dongee←将一般用户dongee加在管理员组wheel组中
3:修改/etc/pam.d/su配置
[root@Linuxidc.com ~]# vi /etc/pam.d/su ←打开这个配置文件
#auth            required        pam_wheel.so use_uid←找到此行，去掉行首的“#”
4:修改/etc/login.defs文件
[root@Linuxidc.com ~]# echo “SU_WHEEL_ONLY yes” >> /etc/login.defs←添加语句到行末以上操作完成后，可以再建立一个新用户，然后用这个新建的用户测试会发现，没有加入到wheel组的用户，执行“su -”命令，即使输入了正确的root密码，也无法登录为root用户。
任何普通用户不能切换到root
1、vi /etc/pam.d/su
2、在auth       required     /lib/security/$ISA/pam_stack.so service=system-auth前加一句：
auth       required     /lib/security/$ISA/pam_deny.so
注意，改了马上就会生效。
Sed

sed:
# 将每一行前面的空格，制表符删除
sed 's/^[ \t]*//' file_name
 
# 将每一行末尾的空格，制表符删除
sed 's/[ \t]*$//' file_name 
 
# 将每一行中的开头和结尾的空白字符删除
sed 's/^[ \t]*//;s/[ \t]*$//' file_name
 
# 在每一行开头处插入5个空格
sed 's/^/     /'
 
# 只在行中出现字串“baz”的情况下将“foo”替换成“bar”
sed '/baz/s/foo/bar/g'
 
# 将“foo”替换成“bar”，并且只在行中未出现字串“baz”的情况下替换
sed '/baz/!s/foo/bar/g'
 
# 不管是“scarlet”“ruby”还是“puce”，一律换成“red”
sed 's/scarlet/red/g;s/ruby/red/g;s/puce/red/g'  #对多数的sed都有效
 
#删除空白行
sed '/^$/d;G'
 
# 只显示匹配正则表达式的行（模拟“grep”）
sed -n '/regexp/p'               # 方法1
sed '/regexp/!d'                 # 方法2
 
# 只显示“不”匹配正则表达式的行（模拟“grep -v”）
sed -n '/regexp/!p'              # 方法1，与前面的命令相对应
sed '/regexp/d'                  # 方法2，类似的语法
 
# 显示包含65个或以上字符的行
sed -n '/^.\{65\}/p'
 
# 显示包含65个以下字符的行
sed -n '/^.\{65\}/!p'            # 方法1，与上面的脚本相对应
sed '/^.\{65\}/d'                # 方法2，更简便一点的方法
 
截取/转化字符
echo "200604211031"|cut -c9-12 得到1031
cat test.ok |tr 'arp' 'rpm' 把arp转为rpm
 
sed -n '/west/,/east/p' datafile 指定在模式west和east之间的行，打印
sed -n '5,/^northeast/p' datafile 打印从第5行到第一个以northeast开头的行之间的所有行
 
多重编辑e
sed -e '1,3d' -e 's/Mike/Jones/' datafile
删除1到3行，然后再替换Mike为Jones(先全部执行完第一重编辑，再进行第二重编辑)

显示 passwd内容，将2~5行删除显示
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2,5d'
 
在第二行后面一行加上Hello China 字符串
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2a Hello China!'
     1    root:x:0:0:root:/root:/bin/bash
     2    daemon:x:1:1:daemon:/usr/sbin:/bin/sh
Hello China!
 
在第二行后面一行加上两行字，例如 "this is first line!" "this is second line!"
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed '2a This is first line! \         //使用续航符\后按回车输入后续行
> This is second line!'     // 以' 再回车结束
     1    root:x:0:0:root:/root:/bin/bash
     2    daemon:x:1:1:daemon:/usr/sbin:/bin/sh
This is first line!
This is second line!
     3    bin:x:2:2:bin:/bin:/bin/sh
 
将2～5行内容替换成我是大好人！
woody@xiaoc:~/tmp$ cat -n /etc/passwd | sed '2,5c 我是大好人!'
     1    root:x:0:0:root:/root:/bin/bash
我是大好人!
     6    games:x:5:60:games:/usr/games:/bin/sh
 
只显示5~7行, 注意p 与-n 配合使用！
woody@xiaoc:~/tmp$ cat -n /etc/passwd |sed -n '5,7p'
     5    sync:x:4:65534:sync:/bin:/bin/sync
     6    games:x:5:60:games:/usr/games:/bin/sh
     7    man:x:6:12:man:/var/cache/man:/bin/sh
 
使用ifconfig 列出IP, 我们只想要 eth0的 IP地址
可以这样，先用grep 取出有IP的那一行，然后用sed去掉（替换成空） IP前面和后面的内容。
woody@xiaoc:~/tmp$ ifconfig eth0
eth0      Link encap:Ethernet HWaddr 00:16:36:02:41:aa
          inet addr:172.30.171.35 Bcast:172.30.171.255 Mask:255.255.255.0
woody@xiaoc:~/tmp$ ifconfig eth0 | grep inet |sed 's/^.*addr://g' | sed 's/Bcast.*$//g'
172.30.171.35
woody@xiaoc:~/tmp$
'^.*addr:' 表示从开头到addr:的字符串，将它替换为空， 'Bcast.*$' 表示从Bcast到结尾的串，替换为空，
则剩下IP了！
 
在/etc/manpath.config中，将有MAN的设置取出，但不要说明内容。
woody@xiaoc:~/tmp$ cat /etc/manpath.config |grep 'MAN'|sed 's/#.*$//g'|sed '/^$/d'
注意#不一定出现在行首。因此 /#.*$/ 表示 #和后面的数据直到行尾，即一行注释，将他们替换成空
/^$/ 表示空行，后接d 表示删除空行。
注意删除空行不能用替换方法，因为空行替换成空后，还是有换行符在那一行
DNS的配置

 
DNS基本配置：
 
第一步：安装软件：
[root@localhost ~]# rpm -ivh /misc/cd/Server/bind-9.3.4-10.P1.el5.i386.rpm
DNS服务器的主程序。
[root@localhost ~]# rpm –ivh /misc/cd/Server/bind-chroot-9.3.4-10.P1.el5.i386.rpm
将bind目录关在一个目录里面在。
[root@localhost ~]# rpm -ivh /misc/cd/Server/bind-utils-9.3.4-10.P1.el5.i386.rpm
DNS服务的工具包。
[root@localhost ~]# rpm -ivh /misc/cd/Server/caching-nameserver-9.3.4-10.P1.el5.i386.rpm
DNS缓存。
 
第二步:编辑配置文件:
[root@localhost ~]# vi /var/named/chroot/etc/named.caching-nameserver.conf
 
修改如下内容：(一个IP，三个any。)
        listen-on port 53 { 192.168.100.200; };      //修改为本机IP地址。
        allow-query     { any; };                       //允许所有人查询。
        match-clients      { any; };                   //允许任意客房端。
        match-destinations { any; };                   //允许任意目标。
 
编辑区域文件：
[root@localhost ~]# vi /var/named/chroot/etc/named.rfc1912.zones
 
新建一个正向rhel.com区域：
zone "rhel.com" IN {
        type master;               //设置主从。
        file "rhel.com.zone";   //配置文件的名称。
        allow-update { none; };
};
 
编辑区域配置文件：
 
[root@localhost ~]# cd /var/named/chroot/var/named/
[root@localhost named]# cp -p localhost.zone rhel.com.zone       //一定要加-p这个参数，否则发现不能解析，-p是复制后不更改文件的权限。
[root@localhost named]# vi rhel.com.zone
 
$TTL    86400
@               IN SOA  @       root (
                                        42              ; serial (d. adams)
                                        3H              ; refresh
                                        15M             ; retry
                                        1W              ; expiry
                                        1D )            ; minimum
 
                IN NS           @
                IN A            127.0.0.1
                IN AAAA         ::1
www            IN A            192.168.100.200
mail             IN A            192.168.1.1
 
配置文件详解：
 
$TTL    86400   表示默认的TTL值。（单位：秒）
@               IN SOA  @       root (
第一个@表示区域，第二个@表示主机名，SOA是主从认证、授权方面的记录，root是管理员邮箱，如果管理员邮箱是root@rhel.com，在这里可以写成root，如果写全就是root.rhel.com，因为@在这里表示本机的意思，所以就以.代替。
SOA的五个参数的含义：
42          // serial，这是一个序列号，主从之间更新的依据。
3H          // refresh，更新时间，从服务器多久主动请求更新一次。
15M              // retry，重试时间，当从服务器更新失败后，多久再更新。
1W         // expiry，失效时间，当从服务器多长时间没有成功更新时，就不再更新。
1D          // minimum，相当于TTL值。
 
这几个参数的大小限制如下：
serial<=2^32=4294967296
refresh>=retry*2
refresh+retry<expiry
expiry>=retry*10
expiry>=7 day
 
IN NS    @                       //NS记录，后面跟域名服务器的名称。@代表本机。前面的@可以省略。
www   IN A   192.168.100.200    //主机记录。
 
新建一个反向rhel.com区域：
[root@localhost ~]# vi /var/named/chroot/etc/named.rfc1912.zones
zone "100.168.192.in-addr.arpa" IN {
        type master;
        file "in-addr.rhel.com.zone";
        allow-update { none; };
};
 
[root@localhost ~]# cd /var/named/chroot/var/named/
[root@localhost named]# cp -p named.local in-addr.rhel.com.zone
[root@localhost named]# vi in-addr.rhel.com.zone
 
$TTL    86400
@       IN      SOA     localhost. root.localhost.  (
                                      1997022700 ; Serial
                                      28800      ; Refresh
                                      14400      ; Retry
                                      3600000    ; Expire
                                      86400 )    ; Minimum
          IN      NS      localhost.
 
这里和正向区域的配置基本一样，只是多了一条PTR记录。
PTR的格式：前面是对应的IP地址，后面是主机名。
 
第三步：配置完成，重启服务。
[root@localhost named]# service named restart
 
第四步：测试：
 
在windows下：
 
D:\Users\chenbin>nslookup
默认服务器:  UnKnown
Address:  202.43.150.244
 
> server 192.168.100.200              //更改DNS服务器
DNS request timed out.
    timeout was 2 seconds.
默认服务器:  [192.168.100.200]
Address:  192.168.100.200
 
> www.rhel.com
服务器:  [192.168.100.200]
Address:  192.168.100.200
名称:    www.rhel.com
Address:  192.168.100.200
 
> mail.rhel.com
服务器:  [192.168.100.200]
Address:  192.168.100.200
名称:    mail.rhel.com
Address:  192.168.1.1
 
已经成功解析。或者这样测试：nslookup mail.rhel.com。但这样不能指定DNS服务器的地址（或者是我不知道而已）。
 
清除DNS缓存：
D:\Users\chenbin>ipconfig /flushdns
Windows IP 配置
已成功刷新 DNS 解析缓存。
 
在linux下：
首先，设置DNS服务器地址：
[root@linux3 ~]# vi /etc/resolv.conf
nameserver 192.168.100.200  //添加DNS SERVER地址。
 
使用nslookup测试：
[root@linux3 ~]# nslookup
> mail.rhel.com
Server:         192.168.100.200
Address:        192.168.100.200#53
 
Name:   mail.rhel.com
Address: 192.168.1.1
同样也可以使用 server命令更改dns地址。
> server 192.168.100.1
Default server: 192.168.100.1
Address: 192.168.100.1#53
 
使用dig测试：
[root@linux3 ~]# dig mail.rhel.com
 
; <<>> DiG 9.3.4-P1 <<>> mail.rhel.com
;; global options:  printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 27292
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
 
;; QUESTION SECTION:
;mail.rhel.com.                 IN      A
 
;; ANSWER SECTION:
mail.rhel.com.          86400   IN      A       192.168.1.1
 
;; AUTHORITY SECTION:
rhel.com.               86400   IN      NS      rhel.com.
 
;; ADDITIONAL SECTION:
rhel.com.               86400   IN      A       127.0.0.1
rhel.com.               86400   IN      AAAA    ::1
 
;; Query time: 16 msec
;; SERVER: 192.168.100.200#53(192.168.100.200)
;; WHEN: Wed Apr  7 07:09:28 2010
;; MSG SIZE  rcvd: 105
 
使用host命令：
[root@linux3 ~]# host mail.rhel.com
mail.rhel.com has address 192.168.1.1
 
[root@linux3 ~]# host 192.168.100.200
200.100.168.192.in-addr.arpa domain name pointer www.rhel.com.
 
Linux下单个磁盘最多可以有15个分区。3个主分区 + 1个扩展分区 + 11个逻辑分区。
 
[msig_r2_fat@xen12-140 ~]$ echo -e "a\tb\tc\nd\te\tf"
a       b       c
d       e       f
 
echo 会换行输出，echo –n 不会
 
[msig_r2_fat@xen12-140 ~]$ uptime
 17:23:47 up 51 days,  7:24,  1 user,  load average: 0.00, 0.00, 0.00
 
手工释放linux缓存——/proc/sys/vm/drop_caches
 
[root@testserver ~]# sync 将内存中修改的内容保存到磁盘上
[root@testserver ~]# cat /proc/sys/vm/drop_caches
0
[root@testserver ~]# echo 3 > /proc/sys/vm/drop_caches
 
如果一个文件夹里面的文件太多rm删除不掉
可以用如下方法：
find ./ -type f -exec rm {} \;
find ./ -type f -delete
 
zip
 
zip 1.zip file
-r 目录的情况下递归
 
删除压缩文件test1.zip中test.MYI文件
[root@mysql test]# zip -d test1.zip test.MYI
 
删除打包文件目录下的文件
[root@mysql test]# zip -d test2.zip test2/ln.log
 
向压缩文件中test1.zip中添加test. MYI文件
[root@mysql test]# zip -m test1.zip test. MYI
 
压缩文件时排除某个文件
[root@mysql test]# zip test3.zip tests/* -x tests/ln.log
 
ls *.zip | xargs unzip
 
fdisk -l
n-p-t-8e 分区格式要为8e
mkfs
mkfs -t ext3 /dev
mkfs.ext3 /dev
partprobe 是分区生效不用重启
pvcreate /dev/sdb1
pvdisplay
vgcreate VolGroup00 /dev/sdb1
lvcreate -L 100M -n lvData VolGroup00
mkfs -t ext3 /dev/VolGroup00/lvData
mkdir tst
mount /dev/VolGroup00/lvData如果要自动挂载的话写入fstab
扩容当前分区
fdisk /devsdb
n -l -t 8e w
partprobe
mkfs -t ext3 /dev/sdb5
pvcreate /dev/sdb5
vgextend VolGroup00 /dev/sdb5
lvextend -L 150M /dev/VolGroup00/lvData如果要自动挂载的话
resize2fs /dev/VolGroup00/lvData
 
[root@hn ~]# lvresize -L +200M /dev/vg1000/lvol0 
 
网络配置
/etc/sysconfig/network-scripts/ifcfg-eth0
运行级别：
/etc/inittab
0关机
1单用户模式
2多用户无网络
3多用户有网络
4未使用
5图形界面
6重启
runlevel查看运行级别
init 3 切换到运行级别3
 
linux绑定多个ip：
在/etc/sysconfig/network-scripts目录里面创建一个名为ifcfg-eth0:0的文件，
内容样例为：
DEVICE="eth0:0"
IPADDR="211.100.10.119"
NETMASK="255.255.255.0"
ONBOOT="yes"
重启网卡：
ifdown eth0:1
ifup eth0:1
ifconfig eth0 down
临时生效：
ifconfig eth0:1 192.168.0.3 broadcast 192.168.0.255 netmask 255.255.255.0
 
修改主机名
hostname name
修改/etc/sysconfig/network中的hostname为【修改后的主机名】
修改/etc/hosts文件中的【原来主机名】为【修改后的主机名】
重启系统
 
ssh无密码登陆：
/home/msig_r2_fat/.ssh
ssh-keygen -t rsa
scp id_rsa.pub miao@192.168.1.112:/home/miao/.ssh/192.168.1.110
cat 192.168.1.110 >> authorized_keys
 
锁定和解锁用户：
1、
passwd -l lynn  lock
passwd -u lynn unlock
2、
改/etc/passwd
lynn:x:500:500::/home/lynn:/sbin/nologin
 
kill 用户：
1、
who am i
pkill -kill -t pts/2
2、
ps -ef | grep pts/0
kill -9 pid

修改命令提示符：
[msig_r2_fat@xen12-140 base_domain]$ echo $PS1
[\u@\h \W]\$
 
[msig_r2_fat@xen12-140 ~]$ more test
Subject:hello world
From: www.taobao.com
To: kailei.wu@ebaotech.com,huifang.cheng@ebaotech.com,min.shi@ebaotech.com
ignore this mail just test
[msig_r2_fat@xen12-140 ~]$ sendmail -t < test
 
[msig_main_dev@xen11-142 ~]$ mail -s "123" kailei.wu@ebaotech.com << EOF
> 123
> 123
> EOF
-s subject
 
sort -u 唯一-r 反向排序-n 数字排序-t 分隔符
sort -t: -k2 sort.sh
 
 
带有最常用选项的tr命令格式为：
tr -c -d -s ["string1_to_translate_from"] ["string2_to_translate_to"] < input-file
这里：
-c 用字符串1中字符集的补集替换此字符集，要求字符集为ASCII。
-d 删除字符串1中所有输入字符。
-s 删除所有重复出现字符序列，只保留第一个；即将重复出现字符串压缩为一个字符串。
input-file是转换文件名。虽然可以使用其他格式输入，但这种格式最常用。
2、字符范围
指定字符串1或字符串2的内容时，只能使用单字符或字符串范围或列表。
[a-z] a-z内的字符组成的字符串。
[A-Z] A-Z内的字符组成的字符串。
[0-9] 数字串。
octal 一个三位的八进制数，对应有效的ASCII字符。
[O*n] 表示字符O重复出现指定次数n。因此[O*2]匹配OO的字符串。
tr中特定控制字符的不同表达方式
速记符含义八进制方式
a Ctrl-G  铃声07
b Ctrl-H  退格符10
f Ctrl-L  走行换页14
n Ctrl-J  新行12
r Ctrl-M  回车15
t Ctrl-I  tab键11
 
将文件file中出现的"abc"替换为"xyz"
 
# cat file | tr "abc" "xyz" > new_file
 
【注意】这里，凡是在file中出现的"a"字母，都替换成"x"字母，"b"字母替换为"y"字母，"c"字母替换为"z"字母。而不是将字符串"abc"替换为字符串"xyz"。
 
2、使用tr命令“统一”字母大小写
（小写 --> 大写）
# cat file | tr [a-z] [A-Z] > new_file
（大写 --> 小写）
# cat file | tr [A-Z] [a-z] > new_file
 
3、把文件中的数字0-9替换为a-j
 
# cat file | tr [0-9] [a-j] > new_file
 
4、删除文件file中出现的"Snail"字符
 
# cat file | tr -d "Snail" > new_file
 
【注意】这里，凡是在file文件中出现的'S','n','a','i','l'字符都会被删除！而不是紧紧删除出现的"Snail”字符串。
 
5、删除文件file中出现的换行'n'、制表't'字符
 
# cat file | tr -d "nt" > new_file
 
不可见字符都得用转义字符来表示的，这个都是统一的。
 
6、删除“连续着的”重复字母，只保留第一个
 
# cat file | tr -s [a-zA-Z] > new_file
 
7、删除空行
 
# cat file | tr -s "n" > new_file
 
8、删除Windows文件“造成”的'^M'字符
 
# cat file | tr -d "r" > new_file
或者
# cat file | tr -s "r" "n" > new_file
 
【注意】这里-s后面是两个参数"r"和"n"，用后者替换前者
 
9、用空格符40替换制表符11
 
# cat file | tr -s "11" "40" > new_file
 
10、把路径变量中的冒号":"，替换成换行符"n"
 
# echo $PATH | tr -s ":" "n"
 
[msig_r2_fat@xen12-140 ~]$ echo "1,3,2,5,6,4,9,7,8,9,8,7,6,5" | tr "," "\n" | sort -n | uniq
date -s 05/10/2009
date -s 10:18:00
date -s "2008-08-08 12:00:00"
 
at:
三天后的下午 5 点锺执行 /bin/ls
命令：
at 5pm+3 days
at 17:20 tomorrow
atq
atrm 7
 
[msig_main_dev@xen11-142 base_domain]$ at now +1 minutes
at> mail -s "test" kailei.wu@ebaotech.com
at> test
at> <EOT>
job 2 at 2015-01-27 11:38
 
[msig_r2_fat@xen12-140 ~]$ stat -c "%s" 123
501
s size (byte)
[msig_r2_fat@xen12-140 ~]$ du -sh 123
4.0K    123
 
[msig_r2_fat@xen12-140 ~]$ grep -2 Subject 123
if [ "$rate" -gt 70 ]
then
  echo "Subject: disk is almost full" > kailei.txt
  echo "From: msig_r2_fat" >>kailei.txt
  echo "To: kailei.wu@ebaotech.com" >> kailei.txt
[msig_r2_fat@xen12-140 ~]$ grep -A1 -B1 Subject 123
then
  echo "Subject: disk is almost full" > kailei.txt
  echo "From: msig_r2_fat" >>kailei.txt
 
  -q，--quiet
取消显示，只返回退出状态。0则表示找到了匹配的行
 
[msig_r2_fat@xen12-140 ~]$ grep -n  Subject 123
5:  echo "Subject: disk is almost full" > kailei.txt
 
linux 用户磁盘配额
 
文件权限：
t ：
t权限只针对目录生效
它表示只能让所属主以及root可以删除（重命名/移动）该目录下的文件。比如/tmp目录本来就是任何用户都可以读写，如果别人可以任意删除（重命名/移动）自己的文件，那岂不是很危险。所以这个t权限就是为了解决这个麻烦的
s setuid setgid 以root用户执行相应的命令如passwd
这个s权限，是为了让一般使用者临时具有该文件所属主/组的执行权限。就比如/usr/bin/passwd在执行它的时候需要去修改/etc/passwd和/etc/shadow等文件，这些文件除了root外，其他用户都没有写权限，但是又为了能让普通用户修改自己的密码，只能时临时让他们具有root的权限。所以这个s权限就是用来完成这个特殊任务的。s权限只能应用在二进制的可执行文件上
i：不可修改权限  例：chattr u+i filename 则filename文件就不可修改，无论任何人，如果需要修改需要先删除i权限，用chattr -i filename就可以了。查看文件是否设置了i权限用lsattr filename。
 
a：只追加权限，对于日志系统很好用，这个权限让目标文件只能追加，不能删除，而且不能通过编辑器追加。可以使用chattr +a设置追加权限。
 
setuid：该位是让普通用户可以以root用户的角色运行只有root帐号才能运行的程序或命令
 
setgid: 该权限只对目录有效. 目录被设置该位后, 任何用户在此目录下创建的文件都具有和该目录所属的组相同的组.
 
sticky bit: 该位可以理解为防删除位. 一个文件是否可以被某用户删除, 主要取决于该文件所属的组是否对该用户具有写权限. 如果没有写权限, 则这个目录下的所有文件都不能被删除, 同时也不能添加新的文件. 如果希望用户能够添加文件但同时不能删除文件, 则可以对文件使用sticky bit位
 
操作这些标志与操作文件权限的命令是一样的, 都是 chmod. 有两种方法来操作,
 
1) chmod u+s temp -- 为temp文件加上setuid标志. (setuid 只对文件有效)
 
chmod g+s tempdir -- 为tempdir目录加上setgid标志 (setgid 只对目录有效)
 
chmod o+t temp -- 为temp文件加上sticky标志 (sticky只对文件有效)
 
uid gid t 4 2 1
 
umask
002
--- --- -w-
777
rwx rwx rwx
 
遮罩 755
 
 
切割文件:
指定文件行数:
split -l 300 large_file.txt new_file_prefix
指定分割后文件大小
split -b 10m server.log waynelog
合并几个文件：
cat small_files* > large_file

Cpu个数
cat /proc/cpuinfo  || top ?1 || sar 1 10
linux操作系统版本：
cat /etc/issue
/etc/redhat-release
 
查找文件：
find . -name 'config.properties*'

zip -r 压缩后的名文件名
 
Linux压缩保留源文件的方法：
gzip –c filename > filename.gz
Linux解压缩保留源文件的方法：
gunzip –c filename.gz > filename
 
 
ls -il 列出inode
# find -inum 804180 -exec rm {} \;
可以用来删除带有特殊字符的文件
find -newer ordinary_file
find ~ -size +100M 大于一百
                    -100M 小于100
                      100M  等于一百
忽略大小写                      
# find -iname "MyCProgram.c"
$ find logs -type  f -mtime +5 -exec rm {} \;
find / -type f -print | xargs file
find / -type  f -print | xargs grep "device"
 
grep -A1 -B1
grep -1  匹配行上下一行
杀掉mysql进程
ps aux|grep mysql|grep -v grep|awk '{print $2}'|xargs kill -9
pgrep mysql |xargs kill -9 
取IP地址：
ifconfig eth0|sed -n '2p'|awk '{print $2}'|cut -c 6-30
 
修改了/etc/profile，那么编辑结束后执行source profile 或执行点命令 ./profile,PATH的值就会立即生效了


批量添加用户：

vim useradd.sh
#!/bin/bash
groupadd vbirdgroup
for username in vbird1 2 3 4 5
do
useradd -G vbirdgroup $username
echo "password" | passwd --stdin $username
done

partprobe
pvcreate /dev/sda9
vgextend server /dev/sda9
lvresize -L 6.88G /dev/server/myhome
resize2fs /dev/server/myhome
netstat -tulnp
setfacl -m u:student:rx /home/vbirdgroup
getfacl /homevbirdgroup
nic network interface card
局域网  lan local area network
广域网 wan  wide area network
osi七层协议 open system interconnection
底层硬件  高层应用程序每一层只认识对方同一层次的数据
应用层
表示层
会话层
传输层
网络层
数据链路层
物理层
tcp/ip简化为四层
应用层
传输层
网络层
网络接口层
广域网使用的设备
传统电话拨号连接通过 ppp协议 point-to-point protocol
整合服务数字网络 isdn
非对称数字用户环路 adsl 使用pppoe 协议
电缆调制解调器 cable modem
局域网络使用的设备以太网
目前以太网上最常见的接头是RJ-45
以太网传输协议 csma/cd
以太网传输主要就是网卡对网卡之间的数据传递每张以太网卡出厂时就会赋予一个独一无二的卡号
就是所谓的mac media access control  csma/cd ieee 802.3的标准
csma/cd 发送出去的数据帧就是mac
mtu maximumtransmission unit最大传输单元
以太网卡标准定义1500bytes
BOOTPROTO=DHCP
ifconfig
ifdown ifup
route 查看配置路由表
ip
ifconfig eth0 up|down
ifconfig eth0 mtu/netmask/broadcast
ifconfig eth0:0 192.168.1.1 在实体网卡上再仿真一个网络接口也就是在一张网卡上面设置多个ip
ifconfig eth0:0 down
查看路由状态
routr -n
route
-n 显示出ip 只适用于routr 显示主机名
destination                   flag
192.168.1.0  小网络           U  路由是启动的
192.168.0.0  大网络           G 需要通过外部的主机来传递数据包
0.0.0.0  默认路由
route
-n 不要使用通信协议或主机名  直接使用ip 或 port number
-ee 显示更详细的信息
-net 表示后面接的路由为一个网络
add del 路由的相关参数
-host 表示后面的为连接到单部主机的路由
netmask
gw gateway
dev 指定由那块网卡连接出去后接eth0等
路由的增加与删除
route del -net 169.254.0.0 netmask 255.255.0.0dev eth0
删除169.254.0.0/16这个网络删除的时候需要将路由表上面出现的信息都写入
包括netmask dev等
route add -net 192.168.100.0 netmask 255.255.255.0 dev eth0
增加一条路由注意这个路由必须要能够与你的网络互通如下会显示错误
route add -net 192.168.200.0 netmask 255.255.255.0 gw 192.168.200.254 因为我的主机内仅有192.168.1.11这个ip
所以不能直接与192.168.200.254这个网段直接使用Mac连接
0.0.0.0 192.168.1.254 0.0.0.0 UG 0 0 0 eth0
            gw
通过eth0 将数据包发给192.168.1.254那台gateway主机
route add default gw 192.168.1.250 增加默认路由  只要有一个默认路由就够了
同样那个192.168.1.250的ip也要能和你的elan沟通才行
ip link 可以设置与设备有关的相关参数包括mtu 以及网络接口的mac 当然也可以up down 某个网络接口
iP -s link show 单纯的查看该设备的相关信息
ip link set device 动作参数
show 仅显示设备的相关属性 -s 显示更多统计数据
set eth0 eth1 等
动作|参数 up |down address name mtu
显示本机所有接口信息
ip link show
ip -s link show eth0
ip link set eth0 up| down
ip link set eth0 mtu 1000
修改网卡名称 mac等参数
ip link set eth0 name vbird 会显示device busy 因为该设备是启动的
ip link set eth0 down
ip link set eth0 name vbird
ip link show
如果网卡支持硬件地址mac更改：
ip link set eth0 address aa:aa:aa:aa:aa:aa
ip link show eth0
ip link 与osi七层协议的第二层数据链路层有关 ip address 与第三层网络层有关主要是设置于ip
有关的各项参数包括netmask broadcast
ip address show 查看ip参数
ip address add | del ip 参数 dev 设备名相关参数
添加一个接口名称为eth0:vbird
ip address add 192.168.50.50/24 broadcast + \
dev eth0 label eth0:vbird
ip address show eth0
broad
cast + 也可以写成broadcast 192.168.50.255
将上面的接口删除
ip address del 192.168.50.50/24 dev eth0
关于路由的相关设定
ip route show
ip route add|del ip via gateway dev eth0
via从哪个gateway出去不一定需要
显示当前的路由信息
ip route show
添加路由主要是本机直接可沟通的网络
ip route add 192.168.5.0/24 dev eth0
ip route show
增加可以通往外部的路由需要通过router
ip route add 192.168.10.0/24 via 192.168.5.100 dev eth0
ip route show
添加默认路由
ip route add default via 192.168.1.254 dev eth0 只要一个默认路由
删除路由 ip route del 192.168.10.0/24
dhcp 不一定要编辑配置文件中的bootproto  也可以通过 dhclient eth0  指令尝试获取ip
ping -c 3 168.95.1.1
两主机间各节点分析 traceroute
traceroute -n tw.yahoo.com  检查本机值yahoo去的各节点的连接状态
* * * 可能有防火墙设备等情况发生导致
-n 不必对主机名进行分析单纯用ip 速度快
netstat -utlnp
host www.yahoo.com 显示雅虎的Ip
nslookup用途与Host基本上是一样都是向/etc/resolv.conf查询
nslookup www.google.com 找出谷歌的ip
找出168.95.1.1的主机名
nslookup 168.95.1.1
检测本地主机的110这个端口是否正确启动
telnet localhost 110
ftp ftp.ksu.edu.tw
文字接口数据包捕获器 tcpdump
以ip与Portnumber 获取eth0这个网卡上的数据包
tcpdump -i eth0 -nn port 21
默认路由 default gateway
 
SSH
~/.ssh/known_hosts
服务器提供的公钥与自己的私钥都放在/etc/ssh/ssh_host*
rm /etc/ssh/ssh_host* 删除密钥文件
/etc/init.d/sshd restart
ssh -f -o 参数项目 -p 非标准端口账号@ip 命令
-f 需要配合后面的命令不登陆远程主机直接发送一个命令过去而已
-o connectTimeout=秒数连接等待的秒数
strictHostKeyChecking=yes|no|ask 默认是ask 如果要让公钥主动加入known_hosts可以设置为no
-p 如果sshd服务启动在非标准的端口需要使用此选项
ssh 127.0.0.1 登陆本机
使用student账号登陆本机
ssh student@127.0.0.1
登陆对方主机执行命令过后立刻离开
ssh student@127.0.0.1 find / &>~/find1.log 但此时会发现画面卡主了因为命令尚未运行完因此会在等待中
让对方主机自己运行该命令自己立刻回到本地主机继续工作
ssh -f student@127.0.0.1 find / &>~/find1.log
ssh -f root@ip shutdown -h now
删除known_hosts后重新使用root连接到本机且自动加上公钥记录
rm ~/.ssh/known_hosts
ssh -o StrictHostKeyChecking=no root@localhost
sftp student@localhost
文件异地直接复制scp
scp -pr -l 速率账号@主机：file 目录下载
scp -pr -l速率 file 账号@主机：目录名上传
-p 保留文件原有的权限信息
-r 复制目录
-l 限制传输速率
将本机的/etc/host* 全部复制到127.0.0.1上面的student用户主目录内
scp /etc/host* student@127.0.0.1:~
将127.0.0.1这台主机的/etc/bashrc复制到本机的/tmp下面
scp student@127.0.0.1:/etc/bashrc /tmp
/etc/ssh/sshd_config
制作不用密码可立即登录的ssh用户
1、客户端建立两把钥匙  ssh-keygen
2、客户端放置好私钥文件将私钥放在客户端的用户主目录中也就是$HOME/.ssh/
3、将公钥放到服务器端的正确目录与文件中
server部分为www.centos.vbird 这台192.168.100.254 欲使用的账号的dmtsai
clinet部分为clientlinux.centos.vbird 192.168.100.10使用账号vbirdtsai
加密默认以RSA算法处理
ssh-keygen -t rsa|dsa 选择加密算法
~/.ssh/目录权限必须为700
私钥文件权限必须是600
将公钥文件数据上传到服务器上
scp ~/.ssh/id_rsa.pub dmtsai@192.168.100.254:~
将公钥放到服务器端正确的目录与文件名
服务器端：
建立~/.ssh文件注意权限为700
ls -ld .ssh
没有此目录
mkdir .ssh;chmod 700 .ssh
ls -ld .ssh
cat id_rsa.pub >> .ssh/authorized_keys
chmod 644 .ssh/authorized_keys 文件权限要是644
安全设置：
服务器软件本身：/etc/ssh/sshd_config
vim /etc/ssh/sshd_config
PermitRootLogin no
DenyGroups nossh
DenyUsers testssh
 
tcp wrapper /etc/hosts.allow /etc/hosts.deny
如果只想让本机以及lan内的主机能够登陆的话：
vim /etc/hosts.allow
sshd:127.0.0.1 192.168.1.0/255.255.255.0 192.168.100.0/255.255.255.0
vim /etc/hosts.deny
sshd : ALL
在非标准端口启动ssh 22
vim /etc/ssh/sshd_config
Port 22
Poer 23 要有两个port的设置
ssh -p 23 root@localhost
以rsync进行同步镜像备份：有三种工作方式：
在本机上直接运行用法几乎和cp一样  rsync -av /etc/tmp 将/etc的数据备份到/tmp
server/client :
rsync -av -e ssh user@server:/etc /tmp
通过rsync提供的服务来传输主机需要启动873端口
server端启动rsync /etc/xinetd.d/rsync
编辑配置文件 /etcrsyncd.conf
client端：rsync -av user@hostname::/dir/path /local/path
将/etc的数据备份到/tmp下面
rsync -av /etc /tmp
再次传输时会进行比对仅有差异的文件会被复制
rsync -av -e ssh student@192.168.100.10:~ /tmp
 
DHCP
查看自己的mac
ifconfig | grep HW
查看别人的mac可用ping 配合arp
ping -c 3 192.168.1.254
arp -n
rpm -ql dhcp
/etc/dhcp/dhcpd.conf
/var/lib/dhcp/dhcpd.leases 租约文件
设置dhcp监听的网络接口
vim /etc/sysconfig/dhcpd
DHCPDARGS="eth0"
dhcpd 使用的端口是67 启动结果会在/var/log/messages显示相关信息
启动后查看一下端口的变化
/etc/init.d/dhcpd start
chkconfig dhcpd on
netstat -utlnp | grep dhcp
tail -n 30 /var/log/messages
vim /etc/sysconfig/network-scripts/ifcfg-eth0
BOOTPROTO=dhcp
/etc/init.d/network restart
ipconfig /all
ipconfig /renew
使用ether-wake
1 bios中设置网络唤醒功能
2 主机接上网线电源
3 mac
安装net-tools这个软件
ether-wake -i eth1 11:22:33:44:55:66
查看更多功能 ether-wake -u
 
NFS network file system
RPC远程过程调用 port 111
NFS根据客户端的用户的uid gid尝试读取服务器端的文件系统
服务器端客户端刚好有相同的账号和用户组
此时玉户可以直接以dmtsai的身份访问服务器提供的文件服务
nfs server 501这个uid账号为vbird
server端uid 501的用户为vbird 客户端的是dmtsai 可以访问服务器端的vbird这个用户的文件
因为两者具有相同的uid
server端没有501的uid时会被压缩成匿名用户一般会把65534作为其id
默认情况下root的身份会被主动压缩称为匿名用户
server端配置
rpc主程序 rpcbind 之前的版本中该软件称为portmap
nfs-utils
主配置文件
/etc/exports
vim /etc/exports
/tmp 192.168.100.0/24(ro) localhost(rw) *.ev.ncku.edu.tw(ro,sync)
ro read only
sync 数据会同步写入内存与硬盘中 async暂存内存中并非直接写入硬盘root_squash 压缩成匿名用户
all_squash 所有用户压缩成匿名用户
anonuid 匿名用户的uid gid
root还具有root权限
vim /etc/exports
/tmp *(rw,no_root_squash)
ip或网段只能用192.168.100.0/24的形式不可以使用192.268.100.* 主机名可以使用通配符
/etc/init.d/rpcbind start
/etc/init.d/nfs start
查看ipc服务注册状态
rpcinfo -p localhost
-p 针对ip 显示所有port与program的信息
-t 检查tcp数据包所在的软件版本
-u     udp
针对nfs这个程序检查相关软件的版本信息仅查看tcp数据包
rpcinfo -t localhost nfs
showmount -ae hostname|ip
-a 显示当前主机与客户端的nfs连接共享的状态
-e 显示某台主机的/etc/exports 所共享的目录数据
显示出刚才设置好的共享目录信息
showmount -e localhost
如果有其他客户端挂载了你的nfs文件系统那么该客户端与文件系统信息会被记录到/var/lib/nfs/xtab里面
如果修改了配置文件不需要重新启动nfs 可以通过exportfs
exportfs
-a 全部挂载或卸载
-r 重新挂载
-u 卸载某一个目录
-v 将共享目录显示到屏幕上
重新挂载一次配置文件的设置
exportfs -arv
将已经共享的目录全部卸载
exportfs -auv
这时showmount -e localhost 看不到任何资源
关闭Nfs服务器
先关闭rpcbind 和 nfs 两个daemon
如果不能正常关闭可以netstat -utlp 找出pid 然后kill -9 或者showmount -a localhost or /var/lib/nfs/rmtab
找出正在用的客户端联系
客户端：
假设客户端在192.168.100.10 这台机器上服务器是在192.168.100.254
/etc/init.d/rpcbind start
showmount -e 192.168.100.254
mkdir -p /home/nfs/public
mount -t nfs 192.168.100.254:/home/public /home/nfs/public
设置开机挂载
/etc/rc.d/rc.local
mount -t nfs ...
autofs服务在客户端上面会持续的检测某个指定的目录并预先设置当使用到该目录下的某个子目录时将会去的来自服务器端的nfs文件系统资源
并自动进行挂载的操作使用的时候自动挂载使用完毕后自动卸载
建立主配置文件/etc/auto.master 并指定检测的特定目录
vim /etc/auto.master
/home/nfsfile /etc/auto.nfs
/home/nfsfile 目录不需要实现存在因为autofs会主动建立该目录建立了反而可能出问题
建立/etc/auto.nfs的挂载信息与服务器对应资源
vim /etc/auto.nfs
public -rw,bg,soft.... 192.168.100.254:/home/public
本地目录挂在参数       服务器提供目录信息
参数部分只要最前面加-就可以了
/home/nfsfile/public不需要事先建立
实际操作查看
/etc/init.d/autofs stop
/etc/init.d/autofs start
ll -d /home/nfsfile
发现这个目录容量是0 因为是autofs自动建立的
cd /home/nfsfile/public
mount | grep nfsfile
df /home/nfsfile/public
 
 
NIS network information services
为了快速的传递数据所以要将文件制作成为数据库文件
/etc/passwd
/etc/group
/etc/hosts
/etc/services
/etc/protocols
/etc/rpc
/var/yp/ypservers
以防访问量过大导致其他用户无法登陆可以采用 master/slave 架构
mster nis 提供系统管理者制作的数据库 slave 复制来自mater的数据
server端设置
yp-tools 提供Nis相关查询命令功能
ypbind 客户端
ypserv server端
rpcbind rpc软件
/etc/ypserv.conf主要配置文件
/etc/hosts 记录服务器主机名和ip对应
/etc/sysconfig/network 指定nis名
/var/yp/Makefile 建立数据库操作控制文件
/usr/sbin/ypserv nis主要服务
/usr/sbin/rpc.yppasswdd 客户端直接修改服务器上的密码
/usr/lib64/yp/ypinit 建立数据库的命令
/usr/bin/yppasswd 修改服务器上的密码
nis 域名为vbirdnis
整个内部信任网络为192.168.100.0/24
nis master server ip 192.168.100.254 主机名为www.centos.vbird
nis client ip 192.168.100.10 主机名为clintlinux.centos.vbird
设置域名服务器端和客户端指定相同的nis域名才行
vim /etc/sysconfig/network
nisdomain=vbirdnis
ypserv_args="-p 1011" 设置nis每次启动在固定的端口
nisdomainname=
主要配置文件
/etc/ypserv.conf
192.168.100.0/255.255.255.0 ：* ：* ：none
主机名                         nis域名可用数据库安全限制
/etc/hosts
192.168.100.254 www.centos.vbird
192.168.100.10 clinetlinux.centos.vbird
制作数据库
/usr/lib64/yp/ypinit -m
rpcinfo -p localhost   
client端先查找自己/etc/passwd /etc/group 然后再查找nis server 数据库 nis clinet最好能够
将本身的账号面膜删除仅剩下系统账号
nis client 端所需软件
ypbind
yp-tools
/etc/sysconfig/network nis域名
/etc/hosts nis服务器的ip与主机名对应
/etc/yp.conf
/etc/sysconfig/authconfig 规范账号登陆时的允许认证机制
/etc/pam.d/system-auth pam模块加入nis支持
/etc/nsswitch.conf 先找/etc/passwd还是nis数据库
/usr/bin/yppasswd 更改nis server所制作数据库的密码
/usr/bin/ypchsh 更改shell
/usr/bin/ypchfn 更改一些用户的信息
利用yptest验证数据库
ypwhich检查数据库数量
单纯使用ypwhich时显示的是客户端的domain名称  加入-x参数显示客户端与服务端之间沟通的数据库有哪些
ypwhich -x
利用ypcat读取数据库内容
ypcat -h nisserver 数据库名称
数据库名称即在/var/yp/vbirdnis/内的文件名如passwd.byname
ypcat passwd.byname
用户参数修改 yppasswd ypchfn ypchsh
 
 
 dos2UNIX UNIX2dos -k 保留原有的时间格式

-n old new 保留原文件输出到新文件
转换语系编码
iconv --list
iconv -f 原编码 -t 新编码 filename -o newfile
f fromm  t to  -o 保留原文件
 
/etc/shells
/bin/*sh
history的历史命令存放在~/.bash_history
 
alias lm='ls -al'
type cd 查看cd是否是bash内置命令
PATH="$PATH":/home/bin
"$LANG" ->en_US
'$LANG' ->$LANG
unset 取消变量设置值
变量名不能以数字开头
等号左右不能有空格
uname -r 内核版本号
env  & set
echo $? 传回上一个命令的结果  如果是0 表示成功执行该命令
非零代表没有执行成功
 
locale -a 查询支持的所有语系
/etc/sysconfig/i18n 语系配置文件
read yourname 键盘输入
read -p "pls keyin your name :" -t 30 named ;
-t等待的秒数  不会一直等待用户
declare & typeset 申明变量
不加参数与set一样显示所有变量
declare -a 定义变量为数组类型
-i 整形
-x 定义为环境变量
-r readonly
sum=100+200+300
echo $sum ->100+200+300
declare -i sum=100+200+300
echo $sum ->600
declare -x sum
export | grep sum
declare +x sum  取消
declare -p sum 列出变量的类型
ulimit 限制用户系统资源
ulimit -a 只要是0 表示没限制
ulimit -f 10240限制用户只能创建10M一下的文件
ulimit -a
file size 10M
dd if=/dev/zer0 of=123 bs=1M count=20
file size limit exceede
删除修改变量的值
path=${PATH}
echo ${path#/*kerberos/bin:}
#表示从内容的最前面开始删除至*kerberos/bin: 为止
删除最短的数据
echo ${path#/*:}  因为#只是删除最短的数据所以只删除第一个路径
echo ${path##/*:}
##删除最长的只剩：最后一个path
%从后面开始删除
 
替换
echo ${path/sbin/SBIN}
替换第一个
echo ${path//sbin/SBIN} 替换所有符合的内容
 
username=${username-root}
测试如果变量username有值则不变如果没有值则变量设为root
如果变量的空而不是没设置
username=${username:-root}  即可
 
echo $HISTSIZE history记录多少历史命令
登陆信息
/etc/issue  登陆前的欢迎信息
/etc/motd  登陆后的提示信息
 
/etc/sysconfig/i18n  语系
/etc/profile  login shell 才会读 tty1-tty6 登陆时要输入用户名密码称为login shell
non-login shell 图形界面打开终端不需要再输入密码
~/.bash_profile
~/.bash_login
~/.profilee
按顺序读取  只会读一个文件
source ~/.bashrc 修改环境配置文件后  执行  这样就不用注销重新登陆了
. ~/bashrc  也可以
stty setting tty
设置一些按键的内容
stty erase ^h
cat > catfile <<"eof"
>123
>123
>eof 结束
 
partprobe
 
mount -o remount,usrquota,grpquota /home
mount | grep home
vi /etc/fstab
default,usrquota,grpquota
quotacheck -avug
quotaon -avug
edquota -u/g/t/p
单一用户quota报表
quota -uvs username
quota -gvs username
warn quota
 
tar -jcvf /...tar.bz2 --newer-mtime=''2013/1/1'' /etc
dump -0uf /root.boot/dump /boot
0 备份登记0 完全备份
u 记录本次dump的时间记录 /etc/dumpdateS
-f 指定备份目录
dump -S /dev/hdc1 查看备份需要多少空间
dump -W 查看分区的备份情况
目录不能使用-u参数只能全备
dump -0jf /root/etc.dump.bz2 /etc
恢复：
restore -tf /root/boot.dump 查看备份的文件
restore -C -f /root/boot.dump 查看文件系统与备份文件的差异
新建分区后执行partprobe 生效
retore -r -f /root/boot.dump 还原整个文件系统 
-i 进入交互模式可还原部分文件
help add delte extract cd ls
extract 开始解压缩
1
n
quit
制作iso镜像
mkisofs -r -v -o /tmp/system.img /root /home /etc
-r 支持linux文件呢系统
-v 显示过程
-o 后面接文件
mount -o loop /tmp/system.img /mnt
 
dd if=/dev/zero of=/tmp/wkl bs=1M count=512 创建一个512的文件
dd也可以备份：
dd if=/etc/passwd of=/tmp/passwd.bak  将/etc/passwd 被分到passwd.bak中
恢复  dd if=/tmp/passwd.bak of=/etc/passwd
 
cpio -ocvB > file|device 备份
cpio -icvdu < file|device 还原
cpio -icvt <file| device 查看
find /boot | cpio -ocvB > /tmp/boot.cpio
cpio -icvdu < /tmp/boot.cpio
cpio也可以备份设备文件
 
 
vim test.txt
ctrl +z 后台运行 
ls -al 可以看到.man.config.swp
kill -9 %1
终止vim
vim R 恢复
 
330
last 显示最近登录系统的用户
last | cut -f1 -d ' ' | sort | uniq -c
cat /etc/passwd | sort -t ':' -k 3
uniq -i 忽略大小写
-c 计数
wc -l 行 -w 字数 -m 字符
双向重定向
tee
tee -a file
追加到文件中
ls -l /home | tee ~/homefile 将ls的数据存入homefile中
tr 替换 -d 删除字符
last | tr '[a-z]' '[A-Z]' 将小写字符转换成大写
cat /etc/passwd | tr -d ':' 在输出信息中删除:
col -x 将tab键转换成空格键
cat -A 显示所有特殊按键
cat /etc/man.config | col -x | cat -A | more
join 将两个文件中相同的那行加在一起
head -n 3 /etc/passwd /etc/shadow
root:x:0:0：root:/roo:/bin/bash
 
root:$加密密码:14120:0:99999:7:::
join -t ':' /etc/passwd /etc/shadow
 root:x:0:0：root:/roo:/bin/bash:$加密密码:14120:0:99999:7:::
-i 忽略大小写
-1 第一个文件用哪个字段来分析
-2 第二个文件用哪个字段分析
head -n 3 /etcc/passwd /etc/group
root:x:0:0：root:/root:/bin/bash
 
root:x:0:root
 
join -t ':' -1 4 /etc/passwd -2 3 /etc/group
0:root:x:0:root:/root:/bin/bash:root:x:root
 
paste 将两个文件同一行放在一起中间以tab 隔开
paste /etc/passwd /etc/shadow
expand 将tab转换成空格键
-t 后面接数字代表多少个字符
grep '^MANPATH' /etc/man.config |head -n 3 | expand -t 6 - |cat -A
unexpand 将空格转换成tab
split 将大文件切割成多个小文件
-b 想要切割成的文件大小
-l 以行数进行切割
split -bl file prefix 切割后文件名的开头
split -b 300k /etc/termcap termcap
将小文件合成一个大文件
cat termcao* >> termcaobacl
ls- al / | split -l 10 - lsroot
- 指的是ls 出来的内容没有特定的文件名
cat /etc/group | paste /etc/passwd /etc/shadow - | head -n 3
先将/etc/group的内容读出来然后与其他两个文件粘贴在一起显示出前3行
 
cut -d ':' -f1 /etc/passwd | head -n 3 | xargs finger
finger 取得相关账号的说明 xargs finger 将账号的名称变成finger后面的参数
-p 询问用户是否操作
将passwd中所有的账号以finger查阅但一次仅查阅5个账号参数-n
cut -d':' -f1 /etc/passwd | xargs -p -n 5 finger
-e'lp' 查到lp账号时结束
cut -d':' -f1 /etc/passwd | xargs -p -e'lp' finger
有命令不支持管道命令时可以使用xargs
find /sbin -perm +7000 | ls -l  ls不支持管道命令
可以：
find /sbin -perm +7000 | xargs ls -l
tar -cvf - /home | tar -xvf -   前一个命令的输出作为后一个命令的输入；
正则表达式：
grep vi sed awk 等工具程序支持正则表达式
不同语系对正则表达式的影响：
如英文大小写编码顺序：
LANG = C ABCDabcd
LANG=zh_CN aAbBcCdD
grep
 -A3 后面加数字为after 除了列出该行之外后续的n行业列出来
-B before
--color=auto 可将正确的选取数据列出颜色
在~/.bashrc 加上一行 alias grep = 'grep --color=auto' 再source ~/.bashrc 立即生效
分区立即生效partprobe
350f
dmesg 列出内核信息
在文本中查找特定的字符串
grep -n 'the' 123.txt
-v 不包括
-i 不区分大小写
-n 显示行号
如果要查找 test 和taste 可以发现有共同的t?st 存在
grep -n 't[ae]st' 123.txt
grep -n '[^g]oo' 123.txt 查找字符串包括oo 但是前面没有g的
grep -n '[^a-z]oo' 123.txt 查找oo前面没有小写字母的字符串
列出以the 开头的字符串 grep -n '^the' 123.txt
列出开头为小写的行 grep -n '^[a-z]' 123.txt
列出开头不是英文字母的 grep -n '^[^a-zA-Z]' 123.txt
列出以小数点结尾的行  grep -n '\.$' 123.txt
找出空白行  grep -n '^$' 123.txt
去除空白行和注释行 grep -v '^$' /etc/syslog.conf | grep -v '^#'
正则表达式中的 . 表示一定有一个任意字符的意思
* 表示重复前一个0到无穷次的意思
查找 g??d 的字符串  grep -n 'g..d' 123.txt
grep -n 'o*' 123.txt 表示0个或多个o 因此所有数据都会打印出来
oo* 凡是含有o oo ooo oooo 都会列出来
需要至少两个o以上的字符串是 ooo*
.* 代表0个或多个任意字符
 
找到两个o的字符串 grep -n 'o\{2\}' 123.txt
找出g后面接2到5个o grep -n 'go\{2,5\}g' 123.txt
找到2个o以上 grep -n 'go\{2,\}g' 123.txt
nl 显示文件
将/etc/passwd 内容累出来并打印行号同事删除2到5行
n1 /etc/passwd | sed '2,5d'
只删除第二行  nl /etc/passwd | sed '2d'
删除第三行到最后一行 n1 /etc/passwd | sed '3,$d'
在第二行后即第三行加上 drink tea
n1 /etc/passwd | sed '2a drink tea'
第二行前
nl /etc/passwd | se '2i drink tea'
增加两行以上
n1 /etc/passwd |sed '2a drink tea or ...\
drink beer?'
将2-5行内容替换成 no 2-5number
n1 /etc/passwd | sed '2,5c no 2-5 number'
列出5-7行
nl /etc/passwd | sed -n '5,7p'
sed 's/要被替换的字符/新的字符串/g'
利用sed将文件内的每行结尾的.换成！
sed -i 's/\.$/\!/g' 123.txt    -i直接修改文件内容而不是由屏幕显示
sed -i '$a #this is a test' 123.txt   在文件的最后一行加入#this is a test
删除空白行与注释行
grep -v '^$' 123.txt | grep -v '^#'   ---->扩展正则表达式可以写成 grep -v '^$|^#' 123.txt
printf 格式化打印
printf '%s\t %s\t %s\t %s\t %s\t \n' $ (cat printf.txt)  %s不固定长度的字符串 \t tab
固定字符串长度 printf '%10s %5i %5i %5i %8.2f \n' $ (cat printf.txt |
grep -v Name)
i 整数  s 字符串  f 小数  8位 2位小数
awk
last -n 5 | awk '{print $1 "\t" $3}'   显示第一列和第三列以tab隔开
NF 每行拥有的字段总数
NR 目前处理第几行数据
FS 目前的分隔符
cat  /etc/passwd | awk 'begin {FS=":"} $3 < 10 {print $1 "\t" $3}'
 
diff 行为单位文本文件
cat /etc/passwd | sed -e '4d' -e '6c no six line ' > passwd.new
sed后面接超过两个以上的动作时，每个动作前面加-e
diff -bBi from-file to-file
-b 忽略一行中的多个空白区别
-B 忽略空白行的区别】
-i 忽略大小写
diff passwd.old passwd.new
4d3  左边的第四行被删除
6c5左边的第六航被替换成右边文件的第五行
cmp 比较二进制文件以字节为单位
patch  将旧文件升级成新文件
diff -Naur passwd.old passwd.new > passwd.patch
path -pN <patch_file <==更新
patch -R -pN < file <==还原
-p后面的N表示取消几层目录的意思
patch -p0 <passwd.patch 更新旧数据
patch -R -p0 <passwd.patch  恢复旧文件的内容
-p0 新旧文件在同一个目录下面不需要减去目录
pr /etc/man.config 文件打印准备加入标题等。
/var/log/message
shell script
#!/bin/bash
read -p "pls input your firstname:" firstname
read -p "pls input your lastname:" lastname
echo -e "your fullname is : $firstname $lastname"
echo $((13%3))
绝对路径相对路劲 bash sh 执行脚本都会使用新的bash环境来执行也就是说是在子进程的bash内执行当子进程结束后变量和操作不会传回父进程中
sh sh02.sh
结束后echo $firstname $lastname 这两个变量在父进程的bash是不存在的
利用source执行脚本在父进程中执行
379
检查/dmtsai 是否存在
test -e /dmtsai 执行完成后并不显示结果
test -e /dmtsai && echo "exist" || echo "not exsit"
-e 是否存在
-f 是否存在且为文件
-的是否存在且为目录
test -r filename 检查文件是否有读权限
test file1 -nt file2
-nt newer than
-ot older than
整数之间判定
test n1-eq n2
eq 相等
ne 不相等
gt 大于
lt 小与
ge 大于等于
le 小于等于
判定字符串数据
test -z string 字符串是否为空
test -n string 字符串是否不是空的
test string1=str2
            !=
test -r filename -a -x filename
-o or
-a  and
! 非
还有一个判断符就是[]
[ -z "$HOME" ] ; echo $?
read -p "pls input (y/n):" yn
[ "$yn" == "Y" -o "$yn" == "y" ] && echo "ok,continue" && exit 0
383
scripname opt1 opt2 opt3 opt4
$0         $1   $2   $3   $4
$# 后接的参数个数
$@ 代表“$1”“$2”“$3”“$4”每个变量是独立的
echo "the script name is ==> $0"
echo "total parameter number is ==> $#"
[ "$#" -lt 2 ] && echo "the number of parameter is less than 2 . stop here." && exit 0
echo "your whole parameter is ==>' $@'"
echo "the first parameter is $1"
echo "the 2nd parameter is $2"
shift 移动变量后面可以接数字表示拿掉最前面的几个参数的意思
echo "total para nukber is $#"
echo "your whole para is '$@'"
shfit
echo "total para nukber is $#"
echo "your whole para is '$@'"
shift 3
echo "total para nukber is $#"
echo "your whole para is '$@'"
sh script one two three four five six
6
1-6
5
2-6
2
5-6
if [];then
fi
read -p "pls input (y/n):" yn
if ["$yn" == "Y"] || ["$yn" == "y"];then
echo "ok,continue"
exit 0
fi
read -p "pls input (y/n):" yn
if ["$yn" == "Y"] || ["$yn" == "y"];then
echo "ok,continue"
elif ["$yn" == "N"] || ["$yn" == "n"];then
echo "oh, interrupt"
else
echo "i do not know what your choice is"
fi
port
www 80
sh 22
ftp 21
mail 25
rpc 111
case $1 in
"hello")
echo "hello, how are you ?"
;;
"")
echo "you must input para"
;;
*)
echo ""
;;
esac
function fname(){
}
function printit(){
echo "your choice is $1"  这个$1与shell script中的$1 不一样参考下面命令的执行
echo "this program will print your selection !"
case $1 in
"one")
 printit 1 这个1就是函数中的$1
;;
esac
如果输入sh script one 就会出现your choice is 1
循环
while [condition]
do
done
until[condition]
don
done
s=0
i=0
while [ "$i" != "100"]
do
  $i = $(($i + 1))
  $s = $(($i+$S))
done
echo "the result of '1+2+...+100' is ==>$s"
for animal in dog cat elephant
do
echo "there are ${animal}s.."
done
read -p "pls input a number, i will count for 1+2+...+your_input:" nu
s=0
for ((i=1;i<=$nu;i=i+1))
do
s=$(($i+$s))
done
echo "the result is $s"
查看script有没有语法错误
sh -nvx script.sh
-n 不执行只是查询有无语法问题
-v 显示脚本内容
-x显示脚本执行过程
xiaobai uid 503
文件的所有者是xiaobai
root vi /etc/passwd
将uid 503随便改成2000
再看文件的所有者是503 因为xiaobai 对应503 改了以后找不到对应的用户所以会显示503
uid 0 root
1-499 系统账号
500-65535可登陆账号
查看用户所属组
有效用户组和初始用户组
groups 列出的第一个组就是当前你的有效用户组新创建的文件属于这个组
切换有效用户组
newgrp users
usermod gpasswd
/var/spool/mail
passwd -l  lock
-u unlock
echo "123456" | passwd --stdin username
passwd nologin  shadow ! passwd -l 使用户无法登陆
passwd -l 就是在shadow 中密码加上!
passwd -S 显示密码的状态
更详细显示密码参数与
change -l username
新建一个用户使得第一次登陆系统必须进行修改密码才能使用
useradd wkl
echo "123456" | passwd --stdin wkl
change -d 0 wkl
usermod -L -U 与 passwd -l -u 相同
usermod -c "test" username -c 账号说明
用户密码在2009/12/31失效
usermod -e "2009-12-31" username
新建用户家目录
cp -a /etc/skel /home/wkl
chown -R wkl:wkl /home/wkl
chmod 700 /home/wkl
userdel -r username 连同用户的家目录一起删除
finger username 查看用户相关信息
chfn change finger
chsh -ls
-l 列出可用的shell 其实就是/etc/shells的内容
-s 设置修改自己的shell
chsh -s /bin/csh;grep vbird /etc/passwd
id 查看自己的相关id 信息
也可以判断系统上有无某个账号
useradd -r 新建系统用户
groupadd -g 指定gid -r 新建系统用户组
group -g 修改gid -n 修改组名
groupdel
gpasswd -A 添加用户组管理员
M 将某些账号加入这个用户组中
r 删除组密码
R 让组的密码栏失效
gpasswd -a add -d del user groupname
useradd -s /sbin/nologin usernmae
ACL access control list 提供传统的owner group other read write exe之外的具体权限设置
可以针对user group mask
启动acl
mount
dumpe2fs -h /dev/hda2
mount -o remount,acl /
vi /etc/fstab
label=/2 / ext3 default,acl 1 1
getfacl 取得某个文件或者目录的acl设置项目
setfacl 设置某个文件或者目录的acl规定
针对用户设定：
setfacl -m u:vbird:rx filename
setfacl -m u::rwx filename 没有用户代表设置文件所有者的权限
查看权限
getfacl filename
针对用户组设置
setfacl -m g:mygroup:rx filename
mask 有效权限用户或者用户组设置的权限必须存在mask的权限设置范围之内
setfacl -m m:r filename
getfacl filename
user:vbird:r-x 有效权限r  vbird+mask 均存在的只有r
子目录继承acl权限设置
setfacl -m d:u:myuser1:rx /srv/projecta
d default
-b 删除所有acl属性
-x 删除后续的acl参数不可与-m合用
-k 删除默认的acl参数
-R 递归设置acl
执行root才能执行的命令执行完毕立即返回
su - -c "head -n 3 /etc/shadow"
sudo /etc/sudoers
sudo -u sshd touch /tmp/mysshd 以sshd身份在/tmp下面新建文件
visudo
root        all=(all) all
用户账户    登陆者的来源主机名可切换的身份可执行的命令
sudo tail -n 1 /etc/shadow
需要输入自己的密码
用户组：
visudo
%groupname all=(all) all
usermod -a -G groupname username
不用输入密码
visudo %groupname all=(all) nopasswd:all
visudo
myuser1 all=(root) /user/bin/passwd
用户myuser1 可以切换成root用户来修改其他用户的密码
但是这样的话可以把root的密码也改了
visudo
myuser1 all=(root) !/usr/bin/passwd,/usr/bin/passwd [A-Za-z]*,!/usr/bin/passwd root
!表示不可执行
别名设置
User_Alias ADMPW = pro1,pro2,pro3,myuser1,myuser2
Cmnd_Alias ADMPWDCOM = !/usr/bin/passwd,/usr/bin/passwd[A-Za-z]*,!/usr/bin/passwd root
ADMPW ALL=(root) ADMPWDCOM
用自己的密码来变成root
visudo
User_Alias ADMPW = pro1,pro2,pro3,myuser1,myuser2
ADMPW ALL=(root) /bin/su -
sudo su -
vi /etc/nologin.txt
this account is system account or mail account.
pls do not use this account to login my linux server.
/etc/passwd shell 改成/sbin/nologin
su - myuser1
就会显示/etc/nologin.txt的内容
 
PAM 提供了一连串的验证机制
使用passwd命令时如果随便输入字典上面找的到的字符串，passwd就会回报错误信息就是pam的pam_cracklib.so 模块功能
执行passwd后这支程序调用pam的流程是
1 用户开始执行passwd这只程序并输入密码
2 passwd调用pam模块进行验证
3 pam 莫魁岸会到/etc/pam.d/中寻找与passwd同名的配置文件
4 依据/etc/pam.d/passwd内的设置引用相关的pam模块逐步进行验证分析
5 将验证结果传回passwd程序
6 passwd根据结果决定下一个操作重新输入密码或者是通过验证
cat /etc/pam.d/passwd
auth       include system-auto
account     include system-auto
password     include system-auto
验证类型     控制标准  pam模块与参数
验证类型有四种
auth account session passowrd
vbird 只能新建100M的文件且大于90M就会警告
vi /etc/security/limits.conf
vbird soft fsize 90000
vbird hard fsize 100000
ulimit -a
限制pro1用户组每次仅能有一个用户登录系统
vi /etc/security/limits.conf
@pro1 hard maxlogins 1
日志 /var/log/secure /var/log/messages
w who 查看当前系统登录的用户
每个账号最近登录的时间
lastlog  读取/var/log/lastlog
last
who
write vbird pts/2
ctrl+D 结束
mesg n 不接收任何信息 root的信息还会显示
root:mesg n  其他用户无法写信息给root
mesg y
wall 广播所有人收到
wall "this is a test "
mail邮件  /var/spool/mail
mail username@localhost -s "邮件标题"
输入小数点结束
mail vbird -s "nice to see you " < filename
查看邮件 mail & 输入？查阅命令
d 删除
s save
x 不做任何操作离开mail
q 读过的信件离开mail时会移动到~/mbox
/var/spool/mail/vbird 信箱
/home/vbird/mbox 收信箱
mail -f /home/vbird/mbox
pwck 检查/etc/passwd配置文件信息
grpck
pwconv将/etc/passwd内的账号与密码移动到/etc/shadow中
pwunconv将/etc/shadow 内的密码数据写回/etc/passwd中并删除/etc/shadow文件
更新用户密码
echo "username:passwd" | chpasswd -m
默认使用des加密方法 chpasswd -m 使用md5加密方法
也可以使用 echo "passowrd" | passwd --stdin username
手工创建账号
vi /etc/group
grpconv
vi /etc/passwd
pwconv
passwd username
cp -a /etc/skel /home/username
chown -R : /home/username
chmod 700 /home/username
批量添加用户
vi 123.txt
usernames = $(cat 1.txt)
for username in $usernames
do
useradd $username
echo "username" | passwd --stdin $username
change -d 0 $username 第一次登陆强制修改密码
done
quota
mount -o remount,usrquota,grpquota /home
mount | grep home
重新挂载系统会更新/etc/mtab
vi /etc/fstab
default,usrquota,grpquota
umount /home
mount -a
mount | grep home
quotacheck -avug
ll -d /home/a*
/home/aquota.group
/home/aquota.user
quotaon -avug
edquota -u username -g groupname -t 修改宽限时间
-p 范本账号 -u 新账号
quota 单一用户的报表
quota -uvs username
quota -gvs groupname
整个文件系统的报表
repquota -auvs
warnquota 对超出限额的发出警告
mail 查看
邮件信息在/etc/warnquota.conf中
直接在命令中设置quota的值
setquota -u|g name block(soft) block(hard) inode(soft) inode(hard) 文件系统
磁盘列阵
4个作为raid 1个备用
mdadm --create --auto=yes /dev/md0 --level=5 --raid-devices=4 --spare-devices=1 /dev/hda{6,7,8,9,10}
mdadm --detail /dev/md0
mkfs -t ext3 /dev/md0
mount /dev/md0 /mnt
mdadm --manage /dev/md[0-9] --add device --remove device --fail device
--fail 将后面的设备设置为出错的状态
mdadm --manage /dev/md0 --fail /dev/hda8
mdadm --detail /dev/md0
新建新的分区
mdadm --manage /dev/md0 --add /dev/hda11 --remove /dev/hda8
mdadm --detail /dev/md0
mdadm --detail /dev/md0 | grep -i uuid
vi /etc/mdadm.conf
ARRAY /dev/md0 UUID=.....
vi /etc/fstab
/dev/md0 /mnt ext3 defaults 1 2
umount /dev/md0;mount -a
472
关闭软件raid
umount /dev/md0
vi /etc/fstab
直接关闭/dev/md0
mdadm --stop /dev/md0
cat /proc/mdstat
vi /etc/mdadm.conf
 
LVM
pvcreate
pvscan
pvdisplay
pvremove
pvcreate /dev/hda{6,7,8,9}
vgcreate -s 16M vbirdvg /dev/hda{6,7,8}
vgextend vbirdvg /dev/hda9
lvcreate -L 1234M -n vbirdlv vbirdvg
mkfs -t ext3 /dev/vbirdvg/vbirdlv
放大lv容量
pvcreate /dev/hda10
vgextend vbirdvg /dev/hda10
lvresizem -L + 1000M /dev/vbirdvg/vbirdlv
dumpe2fs /dev/vbirdvg/vbirdlv
resize2fs /dev//vbirdvg/vbirdls
缩小Pv容量
pvdisplay
pvscan
resize2fs /dev/vbirdvg/vbirdlv 6900M 这时会显示不支持在线直接进行缩小文件系统
umount /mnt/lvm
resize2fs /dev/vbirdvg/vbirdlv 6900M
这时会要求先进行磁盘检查
e2fsck -f /dev/vbirdvg/vbirdlv
resize2fs /dev/vbirdvg/vbirdlv 6900M
lvresize -l -89 /dev/vbirdvg/vbirdlv
pvmove /dev/hda6 /dev/hda10
vgreduce vbirdvg /dev/hda6
pvremove /dev/hda6
vgcreate vgscan vgdislpay vgextend vgreduce vgremove
lvcreate lvscan lvdisplay  lvextend lvreduce lvremove lvresize
lvm 还有一个功能是系统快照
利用lvcreate新建系统快照区取名为vbirdss 给予60个PE
lvcreate -l 60 -s -n vbirdss /dev/vbirdvg/vbirdlv
at crontab
/etc/init.d/atd restart
chkconfig atd on
at /ect/at.allow /etc/at.deny
先寻找/etc/at.allow 只有卸载这个文件中的用户才能使用at 如果at.allow不存在就寻找at.deny 文件中的用户不能使用不在文件中的用户可以使用
如果两个文件都不在那么只有root可以使用at命令
再过5分钟将/root/.bashrc 寄给root
at now + 5 minutes
/bin/mail root -s "testing at job " < /root/.bashrc
ctrl + d
at 23:00 2009-03-17
/bin/sync
/sbin/shutdown -h now
在/tmp中执行at now 输入mail root -s "test" < .bashrc 显示的是/tmp/.bashrc
atq atrm
batch 系统有空时才进行的后台任务
batch 23:00 2009-3-17
sync
shutdown -h now
batch 也使用atq atrm 来管理
/etc/cron.allow
/etc/cron.deny
crontab 工作会记录到/var/spool/cron/username
日志文件 /var/log/cron
每天12:00发邮件给自己
 0 12 * * * mail username -s "testing" <filename
分小时日月星期
/5 每个n单位间隔
可唤醒停机期间的工作任务用于并非24小时一直开机的系统  anacron 检测停机期间应该执行但没有进行的crontab任务
ctrl + z放到后台暂停
jobs 查看
fg %jobnumber 拉回前台继续执行
bg %jobnumber 放到后台继续进行
kill -9 %jobnumber
命令放到后台进行如果以远程连接的方式登录主机在工作尚未结束的情况下面脱机了工作将会被终端掉
这时可以使用at命令还有就是nohup 可以让你在脱机或注销后还能让工作继续进行
nohup 命令与参数 & 放到后台进行
ps aux ps -ef  top动态
仅查看自己的bash相关进程 ps -l
僵尸进程最后会接上 <defunct>
top 每次更新进程信息时间为5s 但是可以通过-d 3s 来进行修改
自己bash pid 可由$$变量取得
pstree 查到进程相关性
init进程pid 为1
nice 优先级 -20 19
nice -n -5 vi &
renice 找出自己的bashpid 并将优先级调整到10
ps -l
renice 10 18625
free 查看内存使用情况
free -m  显示目前系统的内存容量
查看系统内核相关信息 uname
输出系统基本信息 uname -a
uptime 查看系统启动时间与工作负载
netstat 跟踪网络
分析内核产生的信息
输出所有内核开机时的信息 dmesg | more
dmesg | grep -i hd 查找开机时候硬盘相关信息
网卡信息 dmesg | grep -i eth
检测系统资源变化检测cup 内存磁盘输入输出状态
统计目前主机cpu状态每秒1次共3次
vmstat 1 3
系统上面所有磁盘的读写状态
vmstat -d
查询整个系统的suid sgid文件 find / -perm +6000
/proc/* 内存中的数据都写入到这边个目录下面
init 进程的pid是1 相关信息都写入/proc/1/*中
 
 
通过文件找出正在使用该文件的程序fuser 比如卸载时系统显示device is busy 表示某个进程在使用该文件系统可以使用fuser来跟踪
找出目前所在目录的使用pid /所属账号权限
fuser -uv .
找到所有使用到/proc这个文件系统的进程
fuser -uv /proc 不会显示任何数据因为没有进程会使用/proc这个目录会被使用到的是/proc下面的文件所以应该 fuser -muv /proc
找到/var下面属于fifo类型的文件并且找出访问该文件的进程
find /var -type p
fuser -uv /var/gdm/.gdmfifo
试图删除该pid 且询问是否删除
fuser -ki /var/gdm/.gdmfifo
反过来列出被进程代开的文件名 lsof
列出目前系统上所有已经被打开的文件和设备
lsof
-a 同时成立才显示结果
-U 列出系统的socket文件类型
-u 后接username 列出该用户相关进程打开的文件
+d 后接目录找出该目录下已经被打开的文件
列出root所有进程打开的socket文件 lsof -u root -a -U
列出目前系统上面所有被启动的周边设备
lsof +d /dev
显示出属于root的bash这个进程所打开的文件
lsof -u root | grep bash
pidof 找出某个正在执行的进程的pid
pidof -sx program_name
勒出目前系统上init以及syslogd这两个进程的pid
pidof init syslogd
dac 自主访问控制
selinux mac 委托访问控制
selinux 通过mac方式管控进程控制主体是进程而不是用户
selinux 提供两个主要策略 targeted 针对网络服务的显示比较多针对本机限制比较少是默认策略
strict 完整的selinux 限制限制方面较为严格
selinux支持3中模式
enforcing 强制模式
permissive 宽容模式会有警告信息但不会实际显示可用于调试
disable 关闭selinux
查看当前的selinux模式
getenforce
查看selinux策略
sestatus
selinux配置文件 vi /etc/selinux/config
查看内核有无关闭selinux vi /boot/grub/menu/lst
kernel /vmlinux-2.6.18-92.e15 ro root=LABEL=/1 rhgb quiet selinux=0 如果要启动selinux 则不可以出现selinux=0的字样在kernel后面
selinux enforcing permissive 模式转换
setenforce 0 转换成permissive模式 1 转换成enforcing 模式
首页放在echo "this is my first web page" > /var/www/html/index.html
在浏览器输入http://127.0.0.1
getsebool -a
setsebool -P 直接写入配置文件
setsebool -P httpd_enable_homedirs=0
standalone daemon super daemon xinetd
atd  d 表示daemon
查看服务器端口 /etc/services
/etc/init.d/* 启动脚本
/etc/sysconfig/* 各服务初始化环境配置文件
/etc/xinetd.conf /etc/xinetd.d/* super daemon 配置文件
/etc/* 各服务各自的配置文件
/var/lib/* 个服务产生的数据库
/var/run/* 各服务的程序的pid记录处
super daemon管理服务的启动
如果要启动rsync这个服务
先修改配置文件
vim /etc/xinetd.d/rstnc
disable=no
/etc/init.d/xinetd restart
grep 'rsync' /etc/services 查看启动的端口号
netstat -tnlp | grep 873 启动的并非rsync 而是xinetd 因为它要控制rsync
super daemon的配置文件 /etc/xinetd.conf
任何一xinetd管理的服务器都可以通过/etc/hosts.allow /etc/hosts.deny 来设置防火墙
或者该服务的程序支持tcp wrappers 函数功能时那么防火墙设置就能够以这两个文件来处理
测试shhd httpd 这两个程序有无支持tcp wrappers的功能
lld $ (which sshd httpd)
重点在于软件有没有支持libwrap.so那个函数库
配置语法：
<服务即程序名称> : <ip or 主机名> ： <操作>
vim /etc/host.deny
rsync : 127.0.0.100 127.0.0.200 :deny
allow优先
第一个或第二个字段特殊参数：
all 代表全部的program_name 或者ip都接受的意思
local 代表来自本机的意思
unknown 代表不知道ip或者是domain或是服务时
known 代表为可解析的ip domain等信息时
tcp wrappers 特殊功能
首先确认是否安装了tcp_wrappers、spawn 可以利用后续的shell来进行额外的工作且具有变量的功能主要变量内容为%h hostname %a address %d daemon
twist 立刻以后续的命令进行且执行完后终止该次连接的请求
vim /etc/hosts.deny
rsync : all : spawn (echo "security notice from host $(/bin/hostname)";\
echo; /usr/sbin/safe_finger @%h | \
/bin/mail -s "%d-%h security" root & \
:twist (/bin/echo -e "\n\nWARNING connection not allowed.\n\n")
找出目前系统开启的网络服务有哪些
netstat -utlp
找出所有的监听网络的服务 netstat -lnp查看你所有服务的状态 service --status-all
chkconfig ntsysvchkconfig --list --level on / off
ntsysv --level
设置自己的系统服务
chkconfig --add --del service name
/var/log/cron
/var/log/dmesg 记录系统开始时内核检测过程所产生的信息
/var/log/lastlog 可以记录系统上面所有账号最近登录系统是的相关信息
/var/log/maillog /var/log/mail/* 记录邮件往来信息
/var/log/messages 系统发生的错误信息
/var/log/secure 只要涉及输入账号密码的如那件  登录信息都会记录到这个文件
/var/log/wtmp /var/log/faillog 记录正确错误登录系统的账户信息
/var/log/httpd/* /var/log/news/* /var/log/samba/* 网络服务日志信息
syslogd 服务统一管理日志文件
记载内核信息的日志文件服务 klogd
logrotate 日志文件轮替处理日志文件容量与更新的问题
syslog的配置文件 /etc/syslog.conf mail.info info 只是一些自己信息说明 . 表示比后面那个等级高的信息含该等级 /var/log/maillog 存放日志信息的路径
等级排列：
info
notice
warning
err
crit
alert
emerg
由低到高
news.*;cron.* /var/log/cronnews
news.=warn;cron.=warn  /var/log/cronnews.warn    .=指定等级
messages这个文件需要记录所有信息除了cron mail news相关信息
*.*;news,cron,mail.none /var/log/messages
*.*;news.none;cron.none;mail.none /var/log/messages
lsattr chattr
i root都不能删除而且不能新增数据
a 只能被增加不能被删除
chattr +a /var/log/messages
lsattr /var/log/messages
日志文件服务器
server端
/etc/sysconfig/syslog
将sysylogd_options="-m 0" 改为 syslogd_options="-m 0 -r"
/etc/init.d/syslogd restart
netstat -lunp | grep syslog 端口514
client端
vim /etc/syslog.conf
*.* @192.168.1.100  所有日志记录都传送到这个日志主机
日志文件的轮替 logrotate 参数文件  /etc/logrotate.conf 主要的配置文件
/etc/logrotate.d/ 目录该目录里面的文件都会被主动读入主要配置文件中进行
logrotate -vf logfile
v 启动显示模式会显示logrotate运行的过程
f 不论是否符合配置文件的数据强制每个日志文件都进行rotate操作
logrotate -v /etc/logrotate.conf
自定义日志文件的轮替功能
chattr +a /var/log/admin.log
开始新建logrotate 配置文件增加一个文件在/etc/logrotate.d内就对了
vi /etc/logrotate.d/admin
/var/log/admin.log{
monthly 每个月进行一次
size=10M 文件容量大于10M则开始处置
rotate 5 保留5个
compress 进行压缩
sharedscripts
prerotate
 /usr/bin/chattr -a  /var/log/admin.log
endscript
sharedscripts
postrotate
/usr/bin/killall -HUP syslogd
/usr/bin/chattr +a /var/log/admin.log
endscript
}
logrotate -v /etc/logrotate.conf
日志分析程序
logwatch
启动流程
加载bios的硬件信息并进行自我测试并依据设置取得第一个可启动的设备
读取并执行第一个启动设备内的mbr的boot loader 即是grub spdisk等程序
依据bootloader的设置加载kernel kernel会开始检测硬件加载驱动程序
启动Init进程取得相应的runlevel
根据运行级别启动相应服务
执行/etc/rc.d/rc.local
启动终端程序启动登陆进程用户登陆
内核文件存放在 /boot/vmlinuz
ls --format=single-column -F /boot
先装windows再装Linux windows会把linux的loader覆盖掉 windows的loader默认不具有可控制权转交的功能因此不能使用windows的loader来加载linux的Loader 而linux可以
用户自定义开机启动程序
写入/etc/rc.d/rc.local
/etc/rc.d/rc.sysinit 准备系统的环境设置
启动过程会用到的配置文件大多放在/etc/sysconfig/目录下面
/etc/sysconfig/* 下面几个重要的文件
authconfig
设置用户身份认证的机制
clock设置linux主机的时区
il8n 设置语系
keyboard mouse
network 可以设置是否启动网络以及设置主机名还有网关等重要信息
network-scripts 设置网卡
查看当前runlevel runlevel
内核 /boot/vmlinuz 或 /boot/vmlinuz-version
内核解压缩所需RAMDisk /boot/initrd
内核模块 /lib/modules/version/kernel 或 /lib/modules/$(uname-r)/kernel
内核源码 /usr/src/linux 或 /usr/src/kernels
内核版本 /proc/version
系统内核功能 /proc/sys/kernel
加密技术 md5 des
查看目前内核加载了多少模块
lsmod
列出mii这个模块的相关信息
modinfo mii
depmod 解决模块之间的依赖性
 用户自行加载模块
insmod /full/path/module_name param
rmmod module 删除模块
但是自行建立模块不能解决依赖性问题
modprobe cifs  加载cifs模块
Modprobe -r cifs 删除模块
-c 列出目前系统所有模块
modprobe vfat
lsmod | grep vfat
modprobe -r vfat
内核模块额外参数设置 /etc/modprobe.conf
mbr是整个硬盘的第一个sector内的一个块大小446bytes 所以linux将Bootloader 的程序代码执行与设置值加载分为两个阶段
stage1 执行bootloader主程序  安装在mbr
stage2 主程序加载配置文件配置文件都放在/boot/grub 安装在文件系统中
menu.lst->/boot/grub.conf 
grub 对硬盘的识别 (hd0,0) 第一个0 第一个硬盘第二个0 第一个分区
配置文件 /boot/grub/menu.lst
/boot/initrd 虚拟文件系统
1 直接指定内核启动
vim /boot/grub/menu.lst
default=0 默认启动选项使用第一个启动菜单
timeout=5 5秒内未动使用默认菜单启动
splashimage=(ho,0) /grub/splash.xpm.gz 后台图示所在文件
hidedenmenu 隐藏完整菜单界面
title CentOS (2.6.18-92.e15)  第一个菜单的内容
root (hd0,0)
kernel /vmlinuz-2.6.18.92.e15 ro root=label=/1 rhgb quiet
initrd /inited-2.6.18-92.e15.img
利用chain loader 转交控制权
vim /boot/grub/menu.lst
....
title windows partition
root (hd0,0)  设置使用此分区
chainloader +1 +1可以想象成第一个扇区即boot sector
 
 
rootnoverify (hd0,0) 不检验此分区
chainloader +1
makeactive 设置此分区为活动的
gru吧还可以隐藏分区
hide (hd0,4)  隐藏这么分区
initrd 提供启动过程中所需要的最重要的内核模块需要Initrd是因为内核模块存放在/lib/modules/$(uname -r)/kernel/中
这些模块必须要根目录被挂载时才能够被读取但是内核本身不具备磁盘的驱动程序时当然无法挂载根目录也就没有办法取得驱动程序
initrd可以将/lib/modules/...内的启动过程当中一定需要的模块打包成一个文件名字就是Initrd 然后在启动时通过主机bios的int13硬件功能将该
文件读出来解压缩并且initrd在内存内会仿真称为根目录由于此虚拟文件系统initial ram disk 主要包含磁盘与文件系统的模块因此
我们内核最后就能认识实际的磁盘能够进行实际根目录的挂载 initrd内所包含的模块都是与启动过程有关的
 主要以文件系统级硬盘模块为主
以mkinitrd创建一个Initrd虚拟磁盘文件
mkinitrd -v  --with=模块名称 initrd文件名内核版本
mkinitrd -v initrd_$(uname -r) $(uname -r)
增加8139too 这个模块的initrd文件
mkinitrd -v --with=8139too initrd_vbirdtest $(uname -r)
将grub 安装在目前系统的mbr下面系统为/dev/hda
grub-install /dev/hda
grub-install --root-directory=/home /dev/hda3
home为独立的/dev/hda3 安装grub 到/dev/hda3
grub
root (hdx,x)选择含有grub目录的那个分区代号
find /boot/grub/stage1 看看能否找到安装信息文件
find /boot/vmlinuz 看看能否找到内核文件
setup (hdx,x) 或setup (hdx)      将grub安装在boot sector 或mbr中
quit 离开
为grub加密码
grub-md5-crypt
vim /boot/grub/menu.lst
password --md5 加密的密码
如果/etc/inittab设置错误导致无法开机可以告诉内核不要执行init 该调用bash
kernel /vmlinuz-2.6.18-92.e15 ro root=LABLE=/ rhgb quiet init=/bin/bash
file /bin/bash
 
备份
dd if=/dev/sda of=/dev/sdb
使用cpio备份还原
find / -print | cpio -covB > /dev/st0
cpio -iduv < /dev/st0
完整备份
dump -0uf /backupdata/home/dump /home
dump -1uf /backupdata/home.dump.1 /home
tar -zcvf
源码编译安装
tar
./configure --prefix=/opt/fcitx
make 
make install


 

 


