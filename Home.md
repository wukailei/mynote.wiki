mage
磁盘及文件系统管理详解一

机械式硬盘
u盘 光盘 软盘 硬件 磁带
磁头 磁道(以圆形存储数据) 磁柱(位于相同平面的同一磁道) 扇区(外圈比内圈存储的数据多 所以划分为扇区)  磁面(正反)
如果不分区的话一个磁盘只能支持一个文件系统 所以磁盘出厂的时候会进行一个低级格式化 划分磁道扇区 然后自己拿到后自行分区  分区信息存储在mbr  主引导记录存储在 0磁道0扇区 512个字节 不属于任何操作系统  属于磁盘的  全局的  独立于操作系统之外  512字节化成三段  全446 boot loader 引导加载器  是一段程序  代码 完成引导启动操作系统  接下来的空间 每16字节  标示一个分区  总共能分4个主分区  最后两位 magic number  标记Mbr是否有效  可以通过扩展分区来创建多个分区  是一个指针 指向磁盘上更大的空间  存储着额外的分区信息 主+扩展 <=4  划分分区也是按柱面分区的 磁盘里面的是真空的  不能有任何灰尘  因为磁盘需要高速旋转  一旦进入灰尘就不行啦  每分钟7200 10k 15k每分钟的在旋转 越外面的磁道  读取性能越好  分好区之后再在上面创建文件系统  文件系统是管理文件的软件  将一个分区分成两个部分 一部分存放数据的索引(文件名+存储位置) inode 一个inode 引用一个文件(inode号 权限 时间戳 大小 用户 等等 没有文件名 文件名存放在目录里 )里面 还有一个 块位图  1标示这个块已经使用  0则是还没有使用  另一部分才存放真正的数据  

ln [-s -v ] src dest v显示过程
-rw-rw-r-- 1 cki_main_mc2 cki_main_mc2        0 Dec  9 13:19 a   权限位后面的1标示硬链接数
lrwxrwxrwx 1 unicorn_demo unicorn_demo    17 Dec  8 17:31 server.out -> logs/catalina.out  软连接的权限是777  但是实际是决定于源文件的权限的 17 = logs/...out的长度
硬链接指向同一个inode
硬链接
1 只能对文件创建  不能应用于目录
2 不能跨文件系统
3 创建硬链接会增加文件被连接的次数
符号连接
1 可以用于目录
2 可以跨文件系统
3 不会增加被连接次数
4 大小为指向的路径所包含字符个数

[cki_main_mc2@xen13-91 ~]$ du myblog/  显示当前目录以及子目录文件大小
36      myblog/myblog
28      myblog/blog
116     myblog/
[cki_main_mc2@xen13-91 ~]$ du -h myblog/   人性化显示
36K     myblog/myblog
28K     myblog/blog
116K    myblog/
[cki_main_mc2@xen13-91 ~]$ du -sh myblog/  整个目录大小 包括子目录
116K    myblog/

df -h -i(inode) 
[cki_main_mc2@xen13-91 ~]$ df -Ph   #-P 在一行显示 不分行
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/VolGroup-lv_root   16G   10G  4.6G  69% /
tmpfs                 1.9G     0  1.9G   0% /dev/shm
/dev/xvda1            485M   32M  428M   7% /boot
172.16.7.168:/disk4/SoftWare/App  190G  160G   20G  90% /mnt/install
[cki_main_mc2@xen13-91 ~]$ 


磁盘及文件系统管理详解二

设备文件
b(块设备):按块为单位 随机访问的设备
硬盘

c(字符设备):字符为单位 线性设备
键盘

ll /dev/
crw------- 1 root root      5(主设备号),   1(次设备号) Nov  6 15:25 console
主设备号
标示设备类型(major number)
次设备号
同一种类型中不同的设备(minor number)
设备文件不占用磁盘空间

创建设备文件:
mknod
-m  mode 权限
mknod -m 640 (指定权限) mydev c(字符设备) 66(主设备号) 0(次设备号)
[unicorn_dev@xen17-213 tomcat]$ tty
/dev/pts/7
[unicorn_dev@xen17-213 tomcat]$ echo "hello " >> /dev/pts/9

 不要轻易向设备文件发送东西 特别是 echo 123 >> /dev/sda........整个格式化啊 破坏了bootloader 就没有用了

 硬盘设备的设备名:
     ide ata | hd 开头
     sata scsi usb | sd 开头
     a b c区别同一种类型的不同设备
     ide   
      第一个ide 口:主从
      hda hdb
      第二个ide口:主从
      hdc /dev/hdd
     hda1  第一个主分区
     逻辑分区从hda5 开始
 查看当前系统识别了几块磁盘
 fdisk -l /dev/sda

格式化
低级格式化   创建磁道
高级格式化   创建文件系统 mkfs.ext3
文件系统是在内核空间的
linux支持  ext3 ext2 xfs .......

VFS-virtual filesystem  充当不同文件系统之间的翻译官 比如同一个命令 在不同的文件系统上的指令不一样 这时候需要vfs来解释 这才使得linux支持众多的文件系统

fat32  windows 32位
ntfs
iso9660
cifs  通用互联网文件系统
ext extend
ext2
ext3
ext4
xfs
reiserfs
jfs
网络文件系统
nfs
ocfs  集群文件系统
gfs global filesystem

管理分区:
fdisk /dev/sda 
m help
p  print current partition  包括没有保存的改动
n  new 新建分区  
e 扩展分区
p主分区
+10G
d 删除一个分区
w 报错退出
q 不保存退出
t 修改分区类型
L  list 
l 显示支持的所有类型
此时w 后内核尚未识别
/proc/partitions
partprobe [/dev/sda]通知内核重读分区表


磁盘及文件系统管理详解三
总结性的
ext3 日志文件系统

磁盘及文件系统管理详解四
创建文件系统
如果是格式化文件系统 创建新的文件系统会抹除原有数据的
cat /proc/filesystem  查看当前系统支持哪些文件系统
有些没有显示不是不支持 可能是当前内核编译的时候没有加载相应的模块
mkfs -t ext3 /dev/sda5 = mkfs.ext3 /dev/sda5
专门管理ext系统文件系统的命令
mke2fs  
-j  (ext3)  不加选项是ext2
-b  指定blocksize 默认为4096  可选  1024 2048 4096
-L 指定卷标 可以通过卷标引用分区
-m % 指定预留给超级用户的百分比
-i   指定Inode所占用字节  默认为8192  这里给出的数值应该为块大小的2^n倍
—N 指定inode个数
-F 强制格式化文件系统  默认情况下如果已挂载是不能格式化的 这时候要加这个选项啦
-E用户指定额外的文件系统属性
mke2fs -L mydata /dev/sda5
mke2fs -m 3 /dev/sda5
mke2fs -i 4096 /dev/sda5

blkid  /dev/sda5 查看分区属性

e2label  查看或定义卷标
e2label /dev/sda5
e2label /dev/sda5 hellodata

tune2fs   调整文件系统相关属性  比如之前创建时候是ext2 也新建了一些文件 但是后来发现想改成ext3的
tune2fs -j /dev/sda5  from ext2 to ext3
-L 设定或修改卷标  
tune2fs -L mydata /dev/sda5 
-m  调整预留百分比 
-r 指定预留块数
-o 设定默认挂载选项  
-c 指定挂载次数达到n个  进行自检 0 -1 关闭此功能
-i 每挂载n天后进行自检 0 -1 关闭
-l 显示超级快中的信息
不会影响原有数据 降级是不可以的啦 
块大小是不能改的

dumpe2fs  显示文件系统相关信息
-h 只显示超级块中的信息 

fsck 检查并修复文件系统
     -t fstype  不要指错啦 把ext2 支撑ext3
     -a 自动修复  比如一个文件需要修复 会询问是否修复 
e2fsck  专用修复EXT2 EXT3
      -f强制检查
      -a  自动修复 或者-p


挂载文件系统:

mount 设备 挂载点
设备
设备文件 /dev/sda5
卷标 LABEL=""
uuid uuid=""
挂载点:
目录
此目录没有被其他进程使用
目录存在
目录中原有的文件将被暂时隐藏
挂载完成后通过挂载点访问对应文件系统上的文件
mount 不带任何选项 显示当前系统所有挂载的设备

-a  挂载 etc fstab 文件中所有文件
-n  默认情况下mount 每挂载一个设备 都会把挂载设备的信息保存到 etc mtab 文件 加上-n选项不把挂载信息写到这个文件里面
-t fstype  指定挂载设备的类型  如果不使用这个选项mount 会调用blkid 命令获取对应文件系统类型 
-r 只读挂载 挂载光盘常用此选项
-w  读写  默认 光盘除外啦 
-o  指定额外的挂载选项  也就是指定文件系统启用的属性
remount  重新挂载
ro 只读 相当于-r 
rw 读写
sync 同步写入  数据保存到内存中后  立即写入磁盘   效率比较低 大量io
async 异步写入  先将数据保存到内存再  过一段时间在写入磁盘  虽然此时一断电 有些数据将丢失 但是性能比较好  因为cpu 比磁盘io写入要快的多
mount -o remount,ro /dev/sda5  重新挂载的时候就不用再指定挂载点啦
可以挂在iso镜像的
mount -o loop /root/....iso /media
loop 本地回环设备
--bind
 mount 命令可以挂载目录，如果要把某个目录 mount 到另外的目录就使用 --bind 参数：
    darkfish@darkfish-laptop:~/tmp$ sudo mount --bind /home ./home
    darkfish@darkfish-laptop:~/tmp$ ls -ihld home /home 
    2 drwxr-xr-x 5 root root 4.0K 2009-08-14 14:16 home 
    2 drwxr-xr-x 5 root root 4.0K 2009-08-14 14:16 /home

mount显示：
/dev/mtdblock0 on /flash type jffs2 (rw)
/dev/mtdblock0 on /etc type jffs2 (rw)
看到的现象是这样，我们再看一看启动脚本，为什么是这样：
先是mount /dev/mtdblock0 /flash
然后看一下/flash里内容，有一个目录 etc
然后mount --bind /flash/etc /etc
这样/etc里的内容就是/flash/etc里的内容了
用的linux是uClinux，image里包含了kernel+rootfs，当然也有/etc配置目录
这样处理的用处，大约是：
如果mtdblock0分区上已有etc配置文件，则不使用自带的
如果没有，则将其copy到mtdblock0上
下面是man mount对bind选项的说明：
Since Linux 2.4.0 it is possible to remount part of the file  hierarchy somewhere else. The call is
    mount --bind olddir newdir
After this call the same contents is accessible in two places.


#etc issue/motd  登录前后欢迎信息

umount 设备or 挂载点
注意
挂载设备没有被进程使用
向卸载文件系统的时候 显示device busy 可以使用fuser查看
fuser -v /mnt/test  看谁正在访问这个文件系统
-v 显示详细信息
-k  关闭正在访问这个文件的进程
fuser -km /mnt/test  关闭所有访问这个文件系统的进程或者用户 
device busy 还可以加-l  


磁盘及文件系统管理详解五

[cki_main_mc2@xen13-91 cki_main_mc2]$ free -m
             total       used       free     shared    buffers     cached
Mem:          3881       3859         21          0        165        793
-/+ buffers/cache:       2900        980
Swap:         4015        191       3824

mem_used-(buffers+cached)=实际使用的内存 也就是3859-165-793=2900  实际使用
free 21+165+793=980  实际剩余

创建swap分区
1 新建一个分区fdisk n +1G L 82 linux swap  t 8 82
or 
dd if=/dev/zero of=myswap bs=1M count =1000
dd 转换或复制文件
dd if=/etc/inittab of=/root/innittab 
可以用于备份mbr
dd if=/dev/sda of=/mnt/usb/mbr.bck bs=512 count=1
回复
dd if=/mnt/usb/mbr.bck  of=/dev/sda bs=512 count=1

制作光盘镜像
cat /dev/cdrom > /root/rhel5.iso

dd if=/dev/zero of=/var/swapfile bs=1M count=1024
mkswap swapfile
swapon swapfile
-a   启动所有定义在 etc fstab 文件中的交换设备

dd其实可以做磁盘性能测试的
dd if=/dev/zero of=/home/test seek=1023 bs=1M count=1
seek 跳过 实际大小是1023+1 1G  看上去是1G 其他是假的
du -sh  可以看到真实大小


cp  是将文件通过vfs 读入内存  再复制一份  dd不经过vfs 读入内存 直接磁盘上复制一份 可以只复制文件的一部分
partprobe /dev/sda
2 mkswap /dev/sda8
-L label
3 swapon /dev/sda8
  swapoff 


文件系统配置文件  etc fstab  
os在初始时会自动挂在此文件中定义的文件系统

要挂载的设备  uuid  label | 挂载点 | 文件系统类型 | 挂载选项 默认为default | 转储频率  备份相关 0不备份 1每天备份 2 每隔一天 | 文件系统检测次序 只有根为1 2 根之后检查 0 不检查 



linux压缩和归档

压缩格式 xz bz2 xz zip Z
压缩算法不同 压缩比也会不同 
gzip filename  生成filename.gz   会删除原文件  不能压缩目录
可以指定压缩比
-#: #的值为1-9
gzip -9 message

解压缩
gunzip 
gunzip file.gz  解压完之后会删除原gz压缩文件
or gzip -d  file.gz  解压缩 = gunzip
zcat mesaage.gz  不解压的情况下查看压缩文件内容 

各选项的含义：
-c 将输出写到标准输出上，并保留原有文件。
gzip -c a > a.gz
-d 将压缩文件解压。
-l 对每个压缩文件，显示下列字段：
   压缩文件的大小
   未压缩文件的大小
   压缩比
   未压缩文件的名字
-r 递归式地查找指定目录并压缩其中的所有文件或者是解压缩。
-t 测试，检查压缩文件是否完整。
-v 对每一个压缩和解压的文件，显示文件名和压缩比。
-num 用指定的数字num调整压缩的速度，-1或--fast表示最快压缩方法（低压缩比），-9或--best表示最慢压缩方法（高压缩比）。系统缺省值为6。

bzip2 .bz2
比gzip 有更大的压缩比 相对于大文件而言  
bzip2 file ---->file.bz2
-# 11-9
也会删除原文件
bzip2 -d  解压缩 or bunzip2 file.bz2 
-k  保留原文件
bzip2 -k filename
bzcat  不解压查看文本文件内容


xz .xz
yum install xz
xz filename
xz -d file.xz  解压缩   unxz
也会删除原文件
-k  压缩时保留原文件
-# : 1-9  压缩比
xzcat  不解压缩查看 

xzdec -dk message.xz > message  也可以解压缩  虽然不常用 了解就行

zip   压缩后不删除原文件  
zip test.zip file1 file2
archive:归档 把多个文件整合成一个文件
unzip:
unzip file.zip 


tar :  归档工具
-c  创建归档
-f  filename 归档后的文件名 操作的归档文件
-x 展开 还原归档 
--xattrs  归档时保留其扩展属性信息
-t  tar tf file.tar  不展开归档查看归档了哪些文件
-zcf 直接调用zip压缩命令  即归档又压缩
-zxf 解压缩展开归档
-jcf
-jxf  调用bzip2
-jtf  不解压  只查看压缩文件
-Jcf
-Jxf  调用xz  

tar  解压缩的时候如果不指定z j J  也会根据文件名来判断的

cpio 归档工具 比tar 更古老  
raid和mdadm 命令一
接口有:ide (ata)  并行
sata 串行
usb 串行
scsi 并行总线 small computer system interface
sas 
将原数据条带化的划分为n分 分别存储在不同的磁盘上
镜像技术保证数据可用性
校验码机制
至少三块盘 存储2G数据 数据平均分配至n-1块  前几块盘的循环校验码放至另一块盘 
raid 级别仅代表磁盘组织方式不同  没有上下之分
速度与数据可用性之间权衡
0 条带  
性能提升 读写
冗余能力不足  也就是容错能力
空间利用率 1
至少需要两块盘
1 镜像
性能提升 写性能下降  读提升
冗余能力 有
空间利用率 50%
至少两块盘
1 0 用的比较多 同组不能同时坏
2
3
4 校验码技术 校验码盘可能成为瓶颈 只能坏一块
5 轮流作为校验码盘
性能表现 读写提升
冗余能力 有
空间利用率 (n-1)/n
至少需要三块盘
6  校验两次  允许坏两块  用的不多
2 3 4 基本很少使用
10 
性能表现  读写提升
冗余能力  有
空间利用率 1/2
至少四快盘
01
性能表现  读写提升
冗余能力  有
空间利用率 1/2
至少四快盘
50 
性能表现  读写提升
冗余能力  有
空间利用率 (n-2)/n
至少六快盘

jbod 技术 -主要目的是实现将多个小盘组合成一个大盘

性能表现 无提升
冗余能力 无
空间利用率 100%
至少两块盘



raid和mdadm 命令二

硬件raid(公司基本都是硬件raid)

软件raid
内核中有个模块 md mutil disk 模拟一个假的raid  （ 逻辑raid ）
逻辑raid  /dev/md0  这个0只是表示不同的raid设备 不代表级别
linux 软raid   设备类型 fd  生产系统不建议用软raid 
mdadm  将任何块设备做成raid  但是在一块磁盘的不同分区上做软raid 没有实际意义 io还是在一块磁盘上  磁盘损坏了也就都坏了 只是实验时可以用
模式化的命令
创建模式
-C
-l  级别
-n  设备个数
-a  自动为其创建设备文件
-c chunk大小  数据块大小  条带大小 就是比如raid 0  每次将数次拆封成n个多大的数据块 往每次磁盘中写
-x 备用设备
管理模式
--add --remove 
-f | --fail | --set-faulty
监控模式
-F  意义不大

增长模式
-G
装配模式
-A

2G raid 0
n +1G t L fd w
partprobe /dev/sda
cat /proc/partition
mdadm -C /dev/md0 -a yes -l 0 -n 2 /dev/sda{5,6}
#-a yes  (自动创建设备文件 需要确认时指定yes) 
#cat proc/mdstat   显示当前系统上所有启用的raid设备
mke2fs -j /dev/md0
mount /dev/md0 /mnt 

2G raid 1 2个2G
fdisk /dev/sda
t fd
w
partprobe /dev/sda
mdadm -C /dev/md1 -a yes -n 2 -l 1 /dev/sda{7,8}
cat /proc/mdstat

mke2fs -j /dev/md1
mount /dev/md1 /media
cp /etc/inittab /media

模拟设备损坏 在管理模式下
mdadm -D /dev/md1  显示raid的相关信息 or --detail 
mdadm  /dev/md1 -f /dev/sda7  将sda8 模拟损坏
mdadm -D /dev/md1
mdadm /dev/md1 -r|--remove /dev/sda8
这是raid1 就没用啦  再加块盘
mdadm /dev/md1 -a|--add /dev/sda9   几块盘大小要一样啊 
mdadm -D  /dev/md1 or cat /proc/mdstat  查看状态啊  

不想用了:
umount
mdadm -S /dev/md1 or --stop
重新启用:
mdadm -A /dev/md1 /dev/sda7 /dev/sda9
但是有时候坏一个不知道啊 
可以搞块备份的先 -x 创建的时候
mdadm /dev/md1 -a /dev/sda8
watch 'cat /proc/mdstat'  默认每隔两秒钟显示一次
mdadm /dev/md1 -f /dev/sda9

如果希望以后可以自己
mdadm --detail | -D --scan  raid 设备关联的分区 Level uuid
mdadm -D --scan > /etc/mdadm.conf 以后再装配的时候就不用再指定设备了  会自动读取这个配置文件来装配
比如
mdadm -S /dev/md1
mdadm -A /dev/md1  -----这个后面不用想上面一样指定分区设备啦 
watch周期性的执行某命令 并以全屏方式显示结果
-n  指定周期长度 默认为秒  2s
watch -n 2 'comand'

2G的raid5 至少3块 3个1G的

umount /mnt
mke2fs -j -E stride=16 -b 4096 /dev/md0  -E敲带大小  trunk/block的倍数  raid 0 5  有作用
这样md0性能会略有提升 因为不然的话 trunk 大小是64  然后block 是4096  然后raid 每次分配的时候都需要再计算一次 



LVM一

MD multi device 
DM device mapper
提供逻辑设备
raid LVM2
LVM2
快照
用于数据备份 当数据比较大的时候备份时数据很可能发生改变  所以备份的数据可能不是同一时刻的 这时候应该先快照下来 然后再进行备份 
多路径
动态增减
逻辑卷
pytsical volume  ---pv  物理卷
volume group --vg 卷组
logic volume ---lv 逻辑卷
pe physical extend  逻辑存储单位 相对物理卷
le logic extend 相对逻辑卷

pv
pvcreate pvremove pvscan pvdisplay pvmove(盘中所存数据移动到其他盘里)

fdisk /dev/sda
n
+10g
t
L
8e
w
partprobe /dev/sda
cat /proc/partitions
pvcreate /dev/sda{10,11}
pvs  查看当前pv 简单查看 | pvdisplay  详细查看 | pvscan  查看系统所有Pv

vgcreate vgremove   vgextend vgreduce vgs vsdisplay vgscan
-s # 指定Pe大小 默认为4M
vgcreate myvg /dev/sda{10,11}
vgs
vgdisplay myvg
pv 加入vg之后就有pe 啦
vgremove myvg
vgcreate -s 8M myvg /dev/sda{10,11}
vgs
vgdisplay myvg
pvs  查看pv属于哪个vg
减少pv:
pvmove /dev/sda11  将数据移到其他pv
vgreduce  myvg /dev/sda11
vgs
pvs
pvremove /dev/sda11
pvs
vgexted myvg /dev/sda12
vgs

lvcreate lvremove lvextend lvreduce lvresize lvs lvdisplay

lvcreate -n LV_NAME -L #MG vg_name

lvcreate -L 50M -n testlv myvg

lvs | lvdisplay /dev/myvg/testlv

mke2fs -j /dev/myvg/testlv
mount /dev/myvg/testlv /mnt

mount  显示出来的是
/dev/mapper/myvg-tetslv on /mnt tyep ext3(rw)
ls -l /dev/myvg  --->软连接 指向 testlv --->/dev/mapper/myvg-testlv

移除:
umount
lvremove /dev/myvg/testlv
lvs


LVM二
扩展逻辑卷  不影响原有数据 
lvextend
-L [+]#
lvcreate -L 2G -n testlv myvg
mke2fs -j /dev/myvg/testlv
mount /dev/myvg/test /users
lvextend -L +3G | 5G  /dev/myvg/testlv
resize2fs
df -h
lvs 
resize2fs -p /dev/myvg/testlv  [5G]  有了-p选项最后就不用谢resize的大小了  有多少扩展多少 
df -h


缩减逻辑卷  
风险比较大 不要在线缩减  
确保缩减后的空间大小 依然能存储原有所有数据
缩减之前先强行检查文件系统确保文件系统处于一致性状态

5G 缩减到 3G
resize2fs /dev/myvg/testlv 3G  
lvreduce -L [-]# /dev/myvg/testlv
1 df -h  已经用了多少空间了 
2 umount 
3 e2fsck -f /dev/myvg/testlv
4 resize2fs /dev/myvg/testlv  3G  缩减至3G
5 lvreduce -L 3G /dev/myvg/testlv
6 mount -a


快照卷
1 生命周期为整个数据时长  在这段时长内 数据增长不能查处快照卷大小
安装的做法是和原卷一行  或者原卷数据一样大
2 只读的 
3  快照卷和原卷在同一卷组内
lvcreate 
-s 快照
-p r|w  权限 一般是只读
lvcreate -L # -n slv_name -p r /dev/mtvg/testlv

lvcreate -L 50M -n testlv-snap -s -p r /dev/myvg/testlv
lvs
mount /dev/myvg/tetslv-snap /mnt
去原卷修改文件
cd  users
vi file
去看快照卷 数据没有变化  原卷的改变不会影响快照卷的数据
tar zcvf backup.tgz /mnt/file
umount /mnt
lvremove /dev/myvg/testlv-snap   生命周期就是到备份结束  


#广汇生产逻辑卷扩展实例
cac生产环境的/usr/local增加空间的操作步骤：

[root@cac-app ~]# vgdisplay

  --- Volume group ---

  VG Name               VolGroup00

  System ID            

  Format                lvm2

  Metadata Areas        4

  Metadata Sequence No  15

  VG Access             read/write

  VG Status             resizable

  MAX LV                0

  Cur LV                6

  Open LV               6

  Max PV                0

  Cur PV                4

  Act PV                4

  VG Size               319.78 GB

  PE Size               32.00 MB

  Total PE              10233

  Alloc PE / Size       8954 / 279.81 GB

  Free  PE / Size       1279 / 39.97 GB

  VG UUID               mC8nIq-7pSB-0o1U-9kXI-JYLs-Gom9-Gprx9W



root@cac-app ~]# df -h

Filesystem            Size  Used Avail Use% Mounted on

/dev/mapper/VolGroup00-LogVol04

                      9.9G  6.9G  2.5G  74% /

/dev/sda1              99M   14M   81M  15% /boot

none                  2.0G     0  2.0G   0% /dev/shm

/dev/mapper/VolGroup00-LogVol03

                      2.0G  1.2G  758M  61% /home

/dev/mapper/VolGroup00-LogVol01

                      2.0G   36M  1.9G   2% /tmp

/dev/mapper/VolGroup00-LogVol05

                      255G  232G   14G  95% /usr/local

/dev/mapper/VolGroup00-LogVol02

                      2.0G  1.1G  879M  55% /var

[root@cac-app ~]# lvextend -L +30G /dev/mapper/VolGroup00-LogVol05
  Extending logical volume LogVol05 to 289.81 GB
  Logical volume LogVol05 successfully resized
[root@cac-app ~]# resize2fs  /dev/mapper/VolGroup00-LogVol05   这里发现resize命令报错，需要切换ext2online命令
resize2fs 1.35 (28-Feb-2004)
/dev/mapper/VolGroup00-LogVol05 is mounted; can't resize a mounted filesystem!

[root@cac-app ~]# ext2online /dev/mapper/VolGroup00-LogVol05
ext2online v1.1.18 - 2001/03/18 for EXT2FS 0.5b
[root@cac-app ~]# df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/VolGroup00-LogVol04
                      9.9G  6.9G  2.5G  74% /
/dev/sda1              99M   14M   81M  15% /boot
none                  2.0G     0  2.0G   0% /dev/shm
/dev/mapper/VolGroup00-LogVol03

                      2.0G  1.2G  758M  61% /home

/dev/mapper/VolGroup00-LogVol01

                      2.0G   36M  1.9G   2% /tmp

/dev/mapper/VolGroup00-LogVol05

                      286G  232G   43G  85% /usr/local

/dev/mapper/VolGroup00-LogVol02

                      2.0G  1.1G  879M  55% /var


linux 网络配置一

4Mbps/8=512kb  四兆的网络 相当于512kb/s 最多
mac media access control
csma/cd carrier sense multi access collision detection  载波侦听多路访问 冲突检测
ethernet 以太网

linux网络配置四 ifconfig ip命令详解
主机接入网络
ip
gateway
netmask
hostname
dns1,2,3
第一个dns找不到的时候才用第二个  不是解析不到
路由
dhcp dynamic host conifg protocol
linux 网络属于内核功能 
lo 本地回环 本机即作为客户端又作为服务端 自己和自己通信
以太网卡 ethx
定义网卡名称-内核驱动 设备文件
红帽5
etc modprobe.conf
alias
红帽六
etc udev rules.d 70-persisten-net.rules

ifconfig
[cki_main_mc2@xen13-91 ~]$ ifconfig 
eth0      Link encap:Ethernet(以太网卡)  HWaddr 5E:DD:23:A1:3B:C0  [mac地址]
          inet addr:172.25.13.91 [ip地址] Bcast:172.25.13.255[广播地址]  Mask:255.255.255.0[子网掩码]
          inet6 addr: fe80::5cdd:23ff:fea1:3bc0/64 [ipv6地址]Scope:Link [只对本机有效 scope global  才是对外可用]
          UP[启用的] BROADCAST[广播] RUNNING [正在运行]MULTICAST [允许多播] MTU:1500 [max transfer unit  最大传输单元] Metric:1
          RX packets:36624538 errors:0 dropped:0 overruns:0 frame:0  [接受的报文]
          TX packets:6591053 errors:0 dropped:0 overruns:0 carrier:0[传输出去的报文]
          collisions:0[冲突 ] txqueuelen:1000 [传输队列的长度]
          RX bytes:9195832093 (8.5 GiB)[收到的字节数]  TX bytes:5221069135 (4.8 GiB)[传出去的字节]
          Interrupt:18 [终端的个数]

ifconfig -a  显示所有的包括未使用的 非活动的
ifocnfig eth0
ifconfig eth1 192.168.1.1/24 [up|down]
ifconfig eth1:0 ip/netmask[24|16|8|32] up  别名 
cp ifcfg-eth1 ifcfg-eth1:0
编辑 修改设备名  注意网卡别名不能使用dhcp协议

 立即生效 重启网络服务或主机就会失效
 /etc/init.d/network [start|stop|restart|status]  ------rhel5
 /etc/init.d/NetworkManager [start|stop|restart|status]  ------rhel6  但建议还是使用5上的这个服务来管理

网关
add
-host 主机路由
-net 网络路由
-net 0.0.0.0  添加默认路由 
route add -net 10.0.0.08 gw 192.168.1.1   通过192.168.1.1可以访问到10.0.0.0这个地址
route add default gw 192.168.1.1  添加默认路由
route  查看本地路由表
[cki_main_mc2@xen13-91 ~]$ route 
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
172.25.13.0     *     本地网络不需要通过任何网关可以直接到达          255.255.255.0   U     0      0        0 eth0
link-local      *               255.255.0.0     U [启用状态]    1002   0        0 eth0
default         172.25.13.1     0.0.0.0         UG [G网关路由]   0      0        0 eth0

del
-host
-net 
route del -net 10.0.0.0/8  [gw ip]
route del -net 0.0.0.0  删除默认路由 
route del default 

route -n  以数据方式显示相关信息

所作出的改动重启网络服务或主机后失效

网络配置文件
/etc/sysconfig/network
网络接口配置文件
[cki_main_mc2@xen13-91 ~]$ more /etc/sysconfig/network-scripts/ifcfg-eth1
DEVICE=eth1  设备名称
TYPE=Ethernet
ONBOOT=yes  是否开机时自动激活此网络接口
IPADDR=172.25.15.254   ip地址
NETMASK=255.255.255.0  子网掩码
GATEWAY=172.25.15.1  网关
NM_CONTROLLED=yes
BOOTPROTO=none|static |dhcp |bootp 引导协议   要使用静态地址使用none或者static都可以  dhcp 使用dhcp服务器获取地址 bootp不管啦  dhcp的前身
HWADDR   mac地址  可省
USERCTL=yesy|no  是都允许普通用户控制此接口 
PEERDNS=yes|no 是否在bootprotocol 为dhcp时接受由dhcp指定的dns地址
不会立即生效 但重启网络服务和主机后 永久生效

路由配置文件
vi /etc/sysconfig/network-scripts/route-eth1
格式1
 192.168.1.1/24 via 10.10.10.254
 重启网络服务
格式2
ADDRESS0=192.168.1.1
NETMASK0=255.255.255.0 
GATEWAY0=10.10.10.254

第二条1 一直往后 不能混合使用 两种格式

255.0.0.0 ip/8
255.255.255.0 ip/24
255.255.0.0 ip/16   一个255代表一个8

 DNS服务器指定方法只有一种
     /etc/resolv.conf
     nameserver DNS_IP_1  最多有三个
[cki_main_mc2@xen13-91 ~]$ more /etc/resolv.conf 
nameserver 172.16.30.2
nameserver 172.16.30.4

本地解析 
etc/hosts
ip www.magedu.com  alias

先回访问本机的hosts 文件  找不到之后才去访问dns


配置主机名
hostname  hello 
只是临时生效
永久生效编辑配置文件
[cki_main_mc2@xen13-91 ~]$ more /etc/sysconfig/network
NETWORKING=yes  是否启用本机网络功能总开关
HOSTNAME=xen13-91
[cki_main_mc2@xen13-91 ~]$ more /proc/sys/kernel/hostname 
xen13-91

setup  图形界面设置

ifconfig  老旧的命令
iproute2
ip
link 配置网络接口属性
show 
ip [-s  显示统计信息 ]link show  查看网络接口地址
set 
ip link set eth1 down 
addr ip地址
iP addr add 192.168.1.1 dev eth1:0
ip addr show 
ip addr add 192.168.1.1 dev eth1 label eth1:1  网卡别名  相当于ifconfig eth1:1 ip/netmask .....
ip add del 10.2.2.2/8 dev eth1 
ip add addr 192.168.100.3/24 dev eth1 label eth1:0
ip addr show eth1 
ip addr show eth1 to 192.168.100/24  显示eth1 以192.168.100开头的地址
ip addr flush eth1 to 10/8   清空eth1 以10开头的地址

route  路由
ip route show 
ip route add to 10.0.0.0/8 dev th0 via 192.168.1.1
ip route flush to 10/8


rpm:
-i install 
-v显示详细过程
-vv 更详细的过程
-h  显示进度条
--nodeps  忽略依赖关系
--replacepkgs  重新安装 替换原有安装
--force 强行安装  可以实现重装和降级
-q 查询指定的包是否已安装
-qa 查询已安装的所有包
rpm -qa | grep "^z"
-qi  查询指定包的说明信息
-ql  查询安装指定安装包后生成的文件
-qf  查询指定的文件是由哪个rpm包安装生成的
rpm -qf /etc/inittab
-qc 查询指定安装包的配置文件
-qd  查询指定安装包的帮助文件
rpm -q --scripts 查询指定包中包含的脚本
-qpi  在软件包未安装的情况下查询软件包的说明信息 以及安装后会生成的文件
-qpl
-Uvh  如果有老版本的就升级 没有就安装
-Fvh 如果有老版本的就升级 没有就退出
--oldpackage  安装老版本的安装包
-e 卸载 
--nodeps 
-V 校验pkg
-K  验证红帽的rpm 包
dsa gpg  验证来源合法性 也就是验证签名 可以使用--nosignature  跳过
sha1 md5 验证软件包完整性  --nodigest  跳过
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-elease
-K --nodigest pkgname  之验证签名 不验证完整性
重建数据库
--rebuilddb  重建数据库
--initdb  初始化数据库  没有才建立有就不用建立

[c6-media]  
name=CentOS-$releasever - Media
baseurl=file:///usr/local/serverinstall
ftp://
http://
gpgcheck=1   验证软件包的合法性和完整性
enabled=1
gpgkey=file:///usr/local/serverinstall/RPM-GPG-KEY-CentOS-6

yum 
     clean  清理环境
      pakages| headers|metadata|dbcache|all

     list  列出软件包
      all
      avaliable  有但是尚未安装的
      installed  已经安装
      updates  可用更新 
     repolist [all|disabled|enabled]   显示repo列表和简要信息

     install 
      -y 自动回答为yes
      --nogpgcheck 
     update 升级
     update_to 升级到指定版本
     remove 卸载
     yum info pkg_name
     provides | whatprovides  查看指定文件或者特性是由哪个安装包生成的
     groupinfo 
     groupinstall 
     grouplist
     groupremove
     groupupdate
     localinstall

 创建Yum 仓库
 yum install createrepo
 cp  all rpms to one dir
 cd  dir 
 createrepo .
 yum clean all
 yum repolist
 yum makecache


修改环境path变量 以能够识别此程序的二进制文件路径
/etc/profile  export PATH=$PATH:/path
默认情况下 系统搜索库文件的路径/lib usr/lib 需要添加额外的搜索路径
在/etc/ld.so.conf.d下创建以。conf为后缀的文件名 把需要添加的路径直接写到这个文件里
[cki_main_mc2@xen13-91 serverinstall]$ more /etc/ld.so.conf.d/mysql-x86_64.conf 
/usr/lib64/mysql 
ldconfig 通知系统重新搜索库文件
-v 显示重新搜索库文件的过程

头文件 输出给系统
默认/usr/include
添加头文件搜索路径 使用连接
/usr/local/tenine/include /usr/include
两种方式
ln -s /usr/local/tenine/include/* /usr/include/
/usr/local/tenine/include /usr/include/tengine
mam 文件路径 在安装时指定--prefix man目录 /usr/share/man
1 man -M /path command
2 /etc/man.config添加一条MANPATH

netstat 
-r  显示路由表
-n以数字方式显示
-t 建立的tcp连接
-u udp 
-l  显示监听状态的连接
-p  显示监听指定套接字的进程号和进程名



进程管理
nice -20 --- 19
ls /proc/  
下面有很多数据 就是pid
ps process status
a 显示所有与终端有关的进程 
u
x 所有与终端无关的进程
进程状态:
D 不可中断的睡眠
R 运行或者就绪
S可中断的睡眠
T 停止
Z  僵尸进程
< 高优先级的进程
N 低优先级进程
+前台进程
l多线程进程
s 会话进程
[cki_main_mc2@xen13-91 serverinstall]$ ps aux  [bsd风格]
USER       PID %CPU %MEM    VSZ[虚拟内存集]   RSS[常驻内存集] TTY      STAT START   TIME COMMAND
root         1  0.0  0.0  19228   992 ?        Ss   Nov06   0:00 /sbin/init
root         2  0.0  0.0      0     0 ?        S    Nov06   0:00 [kthreadd] 中括号 内存中的线程 
-e 显示所有进程
-ef 
-elF
-eF
 ps -o  pid,comm,i  显示指定的字段

pstree
pgrep
pgrep -u root sshd
pgrep bash
pgrep java  直线是进程号
[cki_main_mc2@xen13-91 serverinstall]$ pidof java
31501 31467 
top
top - 14:09:46 up 35 days, 22:39,  2 users,  load average: 0.00, 0.00, 0.00  1-5-15分钟的负载
Tasks: 119 total,   1 running, 118 sleeping,   0 stopped,   0 zombie
Cpu(s):  0.2%us[user space],  0.2%sy[sys space ],  0.0%ni, 99.7%id,  0.0%wa[wait for io ],  0.0%hi[硬件中断],  0.0%si[软件中断],  0.0%st[被偷走的时间  虚拟化时可能发生 ]
Mem:   3974560k total,  3953988k used,    20572k free,   173264k buffers
Swap:  4112376k total,   191536k used,  3920840k free,   804776k cached
1   显示每一个cpu
virt 虚拟内存集 res常驻内存集  shr共享内存大小 S状态  
交互式命令:
M: 根据驻留内存大小进行排序
P：根据CPU使用百分比进行排序
T: 根据累计时间进行排序
l: 是否显示平均负载和启动时间
t: 是否显示进程和CPU状态相关信息
m: 是否显示内存相关信息
c: 是否显示完整的命令行信息
q: 退出top
k: 终止某个进程

-d: 指定延迟时长，单位是秒
-b: 批模式
-n #：在批模式下，共显示多少批

top -d 1 -b -n 3

vmstat 
[cki_main_mc2@xen13-91 serverinstall]$ vmstat 1 2
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu-----
 r[进程队列]  b[堵塞进程]   swpd   free   buff  cache   si[swap in]   so[swap out 内存有多少换进换出的]    bi [block in  有多少块读入内存]   bo[有多少块通过io写入磁盘]   in [中断的个数 ]  cs[上下文切换次数 ] us[用户空间] sy[系统占用] id[空闲] wa[等待] st[被偷走的]
 0  0 191536  20292 173400 804804    0    0     1     3    1    4 17  1 83  0  0
 0  0 191536  20300 173400 804804    0    0     0    32   80  105  0  0 100  0  0
 vmstat 1 5  每隔一秒显示一次总共显示5次

 uptime 

free 
kill 
kill -l
进程间通信（IPC: Inter Process Communication）
共享内存
信号: Signal
Semaphore
重要的信号：
1：SIGHUP: 让一个进程不用重启，就可以重读其配置文件，并让新的配置信息生效；
2: SIGINT：Ctrl+c: 中断一个进程
9: SIGKILL：杀死一个进程
15: SIGTERM：终止一个进程, 默认信号
指定一个信号：
信号号码：kill -1
信号名称：kill -SIGKILL
信号名称简写：kill -KILL

kill PID
killall COMMAND
pkill 

调整nice值：
调整已经启动的进程的nice值：
renice NI PID

在启动时指定nice值：
nice -n NI COMMAND



前台作业：占据了命令提示符
后台作业：启动之后，释放命令提示符，后续的操作在后台完成

前台-->后台：
Ctrl+z: 把正在前台的作业送往后台
COMMAND &：让命令在后台执行
bg: 让后台的停止作业继续运行
bg [[%]JOBID]

jobs: 查看后台的所有作业
作业号，不同于进程号
+：命令将默认操作的作业
-：命令将第二个默认操作的作业
fg: 将后台的作业调回前台
fg [[%]JOBID]
kill %JOBID: 终止某作业

/proc/cpuinfo,meminfo
linux启动流程一以及grub
post加电自检 --->bios(读取启动次序boot sequence ) ---mbr boot loader ---载入内核  驱动硬件 ---initrd--启动Init进程  用户控件主导程序
运行级别 核心在于启动的服务不同
 0  关机
 1    单用户模式 类似windows的安全模式   直接以管理员登录 不需要密码  
 2  多用户模式    有网络功能  不启用Nfs
 3  正常多用户模式   文本的  
 4  尚未使用  保留级别 
 5  多用户   带图形界面的 
 6重启 
级别在/etc/inittab
windows 8以后 微软将bootloader锁定  也就是所不能装双系统了 wind8以后  win7之前  先装windows 在linux 因为装windows的时候会覆盖bootloader

bootloader  lilo linux loader  
grub grand unified bootloader  rhel5/6使用版本不一样的 
分为两段
stage1   目的引导第二阶段 
stage1.5识别常见的不同的文件系统
stage2  /boot/grub   真正的来引导系统的 
linux启动界面有一个背景图片 就是这个啦
[root@localhost grub]# pwd
/boot/grub
[root@localhost grub]# ll
-rw-r--r--. 1 root root   1341 11月 15 2010 splash.xpm.gz
grub 第二阶段还借助这个目录下的grub.conf文件 
[root@localhost grub]# rpm -q grub
grub-0.97-93.el6.i686
grub版本 

[root@localhost grub]# more grub.conf 
# grub.conf generated by anaconda
#
# Note that you do not have to rerun grub after making changes to this file
# NOTICE:  You have a /boot partition.  This means that
#          all kernel and initrd paths are relative to /boot/, eg.
#          root (hd0,0)
#          kernel /vmlinuz-version ro root=/dev/mapper/VolGroup-lv_root
#          initrd /initrd-[generic-]version.img
#boot=/dev/sda
全局属性
default=0  默认使用的title编号 第一个为0
timeout=5  等待选择title的超时时间 
splashimage=(hd0,0)/grub/splash.xpm.gz  指定背景图片
hiddenmenu  隐藏菜单 
title CentOS 6 (2.6.32-504.el6.i686)  一个title指定一个操作系统或者内核   显示的字符串 操作系统或内核的标题  纯字符串 可自由修改
root (hd0,0)  内核文件所在的设备  对grub而言 所有类型硬盘 一律为hd  0 第几个设备 第几个磁盘  后面一个0表示对应磁盘的分区 
kernel /vmlinuz-2.6.32-504.el6.i686 ro root=/dev/mapper/VolGroup-lv_root  kernel 路径及传递给内核的参数
#[root@localhost grub]# cat /proc/cmdline  这个就是传递给内核的参数啦  cmdline是每个进程启动时候的参数
ro root=/dev/mapper/VolGroup-lv_root rd_NO_LUKS rd_NO_MD rd_LVM_LV=VolGroup/lv_swap  LANG=zh_CN.UTF-8 rd_LVM_LV=VolGroup/lv_root  KEYBOARDTYPE=pc KEYTABLE=us rd_NO_DM rhgb quiet  

 rd_NO_LUKS rd_NO_MD rd_LVM_LV=VolGroup/lv_swap crashkernel=auto LANG=zh_CN.UTF-
8 rd_LVM_LV=VolGroup/lv_root  KEYBOARDTYPE=pc KEYTABLE=us rd_NO_DM rhgb quiet

initrd /initramfs-2.6.32-504.el6.i686.img  ramdisk  小根    
initrd 和内核版本号要保持一直

yum install gimp 
gimp &  linux下的potoshop


内核设计风格
单内核    linux属于单内核  把所有功能都做到内核中  数千万行  几百兆 源代码 模块化设计  内核模块 ko  kenerl object so share object 内核核心很小 完成动态加载 /lib/modules/`内核版本号`
`vmlinux-2.6.32`内核命名  
[cki_main_mc2@xen13-91 2.6.32-358.el6.x86_64]$ ls
build   modules.alias      modules.ccwmap   modules.drm          modules.isapnpmap [映射表]   modules.ofmap   modules.seriomap     modules.usbmap  vdso
extra   modules.alias.bin  modules.dep  [解决依赖关系]    modules.ieee1394map  modules.modesetting  modules.order   modules.symbols      source          weak-updates
kernel  modules.block      modules.dep.bin  modules.inputmap     modules.networking   modules.pcimap  modules.symbols.bin  updates
[cki_main_mc2@xen13-91 2.6.32-358.el6.x86_64]$ 

[cki_main_mc2@xen13-91 2.6.32-358.el6.x86_64]$ cd kernel/
[cki_main_mc2@xen13-91 kernel]$ ls
arch [平台相关 驱动cpu的] crypto[加密解密]  drivers  fs  kernel[内核自身]  lib  mm[内存管理]  net  sound

[cki_main_mc2@xen13-91 kernel]$ ll /boot/vmlinuz-2.6.32-358.el6.x86_64 
-rwxr-xr-x. 1 root root 4043888 Feb 22  2013 /boot/vmlinuz-2.6.32-358.el6.x86_64


微内核  先天优势 但是实现比较困难  windows  solorsis  正真意思上支持多线程
chroot  切换根目录  可以把一个临时目录当做根来用
mkdir test/virtual
chroot test/virtual
会提示各种找不到 /bin/bash  首先
cd test/virtual
mkdir bin
cp /bin/bash .
chroot test/virtual
还是不行的啊 一样的报错
因为虽然有文件了 但是还没有库啊
ldd  显示共享库依赖关系
ldd /bin/bash
mkdir lib
cp /lib/....so... .
chroot test/virtual 就可以啦 
or
chroot /test/viroot /bin/bash

rhel5上面 有一个bash  nash  --->命令switch_root  可以完整根切换
rhel 5 :ramisk  内核启动时需要加载驱动  驱动在磁盘上 然后内核里又没有那个驱动 这是需要一个中间的转换过程 事先将所需要的驱动加载到内存中 并把内存当做磁盘来用  这个文件叫做initrd  用完之后再完整根切换  保留/proc /dev /sys
rhel 6 : ramfs --nitramfs
ldd binary_file  显示二进制文件依赖的共享库

linux系统 启动流程2 内核及init

启动界面e 编辑  kernel 那行最后加一个1  quiet 1  就是启动单用户模式了 
1 s S single  都可以 都是1级别
b  reboot
给grub加密 title上面  全局的 
password redhat #明文的
password --md5  密文
grub-md5-crypt 
>redhat
把生成的密码串复制过去 
titel ...
..
password --md5 密文   ----放在这里表示要启动这个内核先需要输入密码  全局的则是 如果需要编辑就需要输入密码
重启 -p 输入密码

查看当前级别
runlevel 
N 3 N-上一次级别 3当前级别   N没切换过
or 
who -r
uname -r  内核版本号
-a  全部信息

grub 坏了怎么修复或者安装

破坏boot所在bootloader
dd if=/dev/zero of=/dev/sda count=1 bs=400
sync
重启之后就挂啦 
修复啦:
#grub
>修复 安装stage1
>root (hd0,0)  指定内核所在分区  如果不确定哪个盘的话一个个试试吧  hd1 .....
>setup (hd0)  指定那块硬盘
>quit

安装grup第二种方法
#grub-install --root-directory=/ 
/sda1 /boot  相对sda1  boot在根目录下的  

mkdir /mnt/boot
mount /dev/hda2 /mnt/boot
grub-install --root-directory=/mnt   /dev/hda

vi /mnt/boot/grub/grub.conf
default 0
timeout=5
title Fake Linux
root (hd0,0)
kernel /vmlinux
initrd /initrd.img

sync

详细步骤
设置里添加一块硬盘  保存到桌面
fdisk /dev/hda
n
1
+20M
w
partprobe /dev/hda
mke2fs -j /dev/hda1
mkdir /mnt/boot
mount /dev/hda1 /mnt/boot
grub-install --root-directory=/mnt   /dev/hda
sync
vi /mnt/boot/grub/grub.conf
default 0
timeout=5
title Fake Linux
root (hd0,0)
kernel /vmlinux
initrd /initrd.img
sync  同步到磁盘中

再另一个虚拟机里 挂载刚才保存的ide 设备 开机  就可以了 

mv /boot/grub/grub.conf /root
sync
reboot
配置文件坏了 怎么启动系统
开机时会进入grub命令行
grub> root (hd0,0)  不是的话换一个
grub>find (hd0,0)/`tab 键` 如果有显示vlimux....等等的话  那就是这个盘啦
grub>root (hd0,0)
grub>kenerl /vmlinux......tab 补全   
grub>initrd /initrd......
boot

启动起来了~~~~~~

kernel初始化的过程~~~
设备探测
驱动初始化  可能会从inited中装载驱动模块 rhel6 initramfs
以只读挂载根
装载第一个进程init  pid为1

/sbin/init  /etc/inittab
rhel6:upstart  ubuntu开发的 可以并行的启动好多进程比init 快   d-bus 系统内核的Ipc机制  进程间通信 时间驱动  event-driven
systemd: 并行启动多个进程
inittab  在rhel6上就一行
id:3:initdefault:
[unicorn_demo_sg@xen13-40 tomcat]$ more /etc/init/  红帽六一大堆配置文件  而不再是inittab 一个文件了
control-alt-delete.conf  plymouth-shutdown.conf   rc.conf                  rcS-sulogin.conf         start-ttys.conf          
init-system-dbus.conf    prefdm.conf              rcS.conf                 serial.conf              tty.conf                 
kexec-disable.conf       quit-plymouth.conf       rcS-emergency.conf       splash-manager.conf 

[unicorn_demo_sg@xen13-40 tomcat]$ more /etc/init.d/---------脚本存在的目录
auditd                 ip6tables              messagebus             nmb                    rpcgssd                single                 winbind
blk-availability       iptables               netconsole             ntpdate                rpcidmapd              smb                    xe-linux-distribution
crond                  jexec                  netfs                  postfix                rpcsvcgssd             sshd                   xinetd
functions              killall                network                rdisc                  rsyslog                sysstat                
haldaemon              lvm2-lvmetad           nfs                    restorecond            sandbox                udev-post              
halt                   lvm2-monitor           nfslock                rpcbind                saslauthd              vsftpd                 

红帽5的inittab 文件
# 
id:3:initdefault:
id  标识符  运行级别  采取的动作 要执行的进程  每一行定义了一个要执行的进程
# System initialization.
si::sysinit:/etc/rc.d/rc.sysinit
所有级别  系统初始化  执行sysinit 脚本
action:
initdefault  设定默认运行级别
sysinit  系统初始化
wait  等待级别切换至此级别时执行

l0:0:wait:/etc/rc.d/rc 0
l1:1:wait:/etc/rc.d/rc 1
l2:2:wait:/etc/rc.d/rc 2
l3:3:wait:/etc/rc.d/rc 3
l4:4:wait:/etc/rc.d/rc 4
l5:5:wait:/etc/rc.d/rc 5
l6:6:wait:/etc/rc.d/rc 6

# Trap CTRL-ALT-DELETE
ca::ctrlaltdel:/sbin/shutdown -t3 -r now

# When our UPS tells us power has failed, assume we have a few minutes
# of power left.  Schedule a shutdown for 2 minutes from now.
# This does, of course, assume you have powerd installed and your
# UPS connected and working correctly.  
pf::powerfail:/sbin/shutdown -f -h +2 "Power Failure; System Shutting Down"
一旦powerfaill 执行重启  ups电源 

# If power was restored before the shutdown kicked in, cancel it.
pr:12345:powerokwait:/sbin/shutdown -c "Power Restored; Shutdown Cancelled"
停了一会又来电了   -c取消关机

# Run gettys in standard runlevels
1:2345:respawn:/sbin/mingetty tty1
2:2345:respawn:/sbin/mingetty tty2
3:2345:respawn:/sbin/mingetty tty3
4:2345:respawn:/sbin/mingetty tty4
5:2345:respawn:/sbin/mingetty tty5
6:2345:respawn:/sbin/mingetty tty6
respawn  重新执行一次
一旦程序终止  会重新启动
logout   进程终止   重新返回登录界面  如果不想要这么多终端 注释掉一些就可以了

# Run xdm in runlevel 5
x:5:respawn:/etc/X11/prefdm -nodaemon
初始化图形桌面

si::sysinit:/etc/rc.d/rc.sysinit  红帽官方写的系统初始化脚本 可以学习用


完成的任务 
激活udev 和selinux  前两百多行 不用读啦
根据etc sysctl.conf  设定内核参数
设定系统时钟
装载键盘映射
启动交换分区
设置主机名
根文件系统检测 并以读写方式重新挂载
激活raid lvm 设备
启用磁盘配额
检查并挂载其他文件系统 根据etc fstab
清理过期的锁和pid文件

more /etc/rc.d/rc  :

[unicorn_auto_tst@xen13-17 ~]$ more /etc/rc.d/rc3.d/  运行级别3  S开头启动 K开头stop
K10saslauthd              K75ntpdate                S08ip6tables              S14xe-linux-distribution  S26haldaemon              S90crond

S10network   S后面数据越小  越先执行   优先级越高  先执行K  再执行S
for i in /etc/rc3.d/K* ;do
$i stop
done

for i in /etc/rc3.d/S* ;do
$i start
done

[unicorn_auto_tst@xen13-17 ~]$ ll /etc/init.d
lrwxrwxrwx. 1 root root 11 Nov 11  2013 /etc/init.d -> rc.d/init.d
[unicorn_auto_tst@xen13-17 ~]$ 

[unicorn_auto_tst@xen13-17 ~]$ ll /etc/rc3.d/S91smb 
lrwxrwxrwx 1 root root 13 Nov 26  2013 /etc/rc3.d/S91smb -> ../init.d/smb
[unicorn_auto_tst@xen13-17 ~]$ 

[unicorn_auto_tst@xen13-17 ~]$ ll /etc/rc3.d/S99local 
lrwxrwxrwx. 1 root root 11 Nov 11  2013 /etc/rc3.d/S99local -> ../rc.local
[unicorn_auto_tst@xen13-17 ~]$ ll /etc/rc3.d
lrwxrwxrwx. 1 root root 10 Nov 11  2013 /etc/rc3.d -> rc.d/rc3.d

etc rc.local 开机自启动文件
[unicorn_auto_tst@xen13-17 ~]$ ll /etc/rc.d/rc.local 
-rwxr-xr-x. 1 root root 906 May 30  2014 /etc/rc.d/rc.local
[unicorn_auto_tst@xen13-17 ~]$ ll /etc/rc.local 
lrwxrwxrwx. 1 root root 13 Nov 11  2013 /etc/rc.local -> rc.d/rc.local
[unicorn_auto_tst@xen13-17 ~]$ 

1级别 少数几个为S
0基本都是K

linux启动流程3 sysv服务脚本

/etc/init.d/
服务类脚本 sysv风格
start|stop|restart|status
reload|configtest

chkconfig  可以自动在rc3.d  创建K or S的链接  这些脚本必须有以下两行 chkconfig and description
# chkconfig: 345[在哪些级别下默认启动的 ] 91[ss启动的优先次序] 35[kk关闭的优先次序]
# description: Starts and stops the Samba smbd daemon \
#              used to provide SMB network services.
当chkconfig 敏玲来为此脚本在rcn.d目录创建链接时  runlevels表示默认创建为S*开头的链接 除此之外的级别默认创建为K*开头的链接
s后面的启动优先级为ss所表示的数字  K后面关闭优先次序为kk所表示的数字
desc  描述信息  用于说明此脚本的简单功能  \  续航 不能超过80一行
开头是#  但是是会指定 并读取的 

vi myservice.sh
#!/bin/bash
#chkconfig 2345  77 22  #最后两个加起来一般为99 不等于也没事的  先开启的后关闭 后开启的先关闭  2345 级别如果是-的话表示都是K开头的  默认都是停止的
#description: test service  这两行必须有 才能用chkconfig命令加  才能放到init.d/下

#一定要接受启动停止。。。。。参数
case $1 in
start)
echo "starting"
touch /var/lock/subsys/myservice       #一般服务启动都会在var lock 下创建一个锁文件
;;
stop)
echo "stoping"
rm -rf /var/lock/subsys/myservice &>/dev/null
;;
restart)
echo "restarting.."
;;
status)
if [ -e /var/lock/subsys/myservice ];then
echo "running"
else:
echo "stopped"
fi
;;
esac

cp myservice.sh /etc/init.d/myservice
chkconfig --list  列出当前系统所有服务
chkconfig --list network
chkconfig --add service_name[脚本名称]  在rcn.d/下创建链接 
chkconfig --del service_name 移除链接文件
chkconfig --level 24 myservice off
--level 省略的话默认是2345
chkconfig --list myservcie
系统启动完最后执行的一个脚本   希望开机自启动可以放在这里  /etc/rc.local
/etc/inittab 任务
设置默认运行级别
运行系统初始化脚本
运行指定级别下的脚本
设定crtl alt delete 组合键的操作
定义Ups电源在大电故障或又恢复时执行的操作
启动虚拟终端
启动图形终端
守护进程类型
独立守护进程
xinetd超级守护进程  来管理短暂守护进程  代理人
短暂守护进程  不需要关联运行级别  但是超级守护进程需要
yum install -y xinetd
chkconfig --list  最后会出现xinetd 和他管理的瞬时守护进程
启动瞬时守护进程不需要加级别直接
chkconfig rsync on 


linux 内核编译系统裁剪一
内核核心
/boot/vmlinux....

内核模块ko  /lib/modules/version/
内核设计
单内核
linux  模块化设计
微内核

装载模块的命令
insmod
modprobe
www.kernel.org 
用户访问监控内核的方式
/proc /sys  伪文件系统
/proc/sys  此目录很多文件是可读写的
/sys 某些文件可写
设定内核参数值得方法 
echo value > /proc/sys/to_some_where

比如改主机名
echo www.magedu.com > /proc/sys/kernel/hostname
or
sysctl -w kernel.hostname="hello.com"
sysctl -w vm.drop_caches=1
能立即生效 但不能永久有效 
永久有效 但无法立即生效/etc/sysctl.conf
vi /etc/sysctl.conf
net.ipv4.ip_forward=1
sysctl -p  通知内核重读这个配置文件
sysctl -a  显示所有内核参数和值  并非每个都能改的


列出当前加载的模块
lsmod 
modprobe module_name   装载模块
modprobe -r module_name 卸载某模块 -r  (remove)
lsmod | grep floppy
modprobe -r floppy 
lsmod | grep floppy
modprobe floppy

modinfo  查看模块具体信息
modinfo module_name


另一个命令:
insmod /pathofmodule  装载模块  具体路径modinfo查看模块路径
rmmod module_name
depmod /pathofmodulename  查看依赖模块依赖关系
内核中的功能除了核心功能 大多功能编译时有三种选择 
不启用此功能 
编译成内核模块 
编译进内核


如何手动编译内核
编译前提 装好各种编译工具  yum grouplist 看下 有没有
yum groupinstall -y "Development Tools" "Development Libraries"
下载内核
tar zxvf .....tgz -C /usr/src/
cd /usr/src
  ln -s 解压开来的名字  linux
  cd linux
  arch  平台相关
  make gconfig Gnome桌面环境yum groupinstall -y Gnome Software Development
  make kconfig kde桌面环境使用  需要装图形开发库  yum groupinstall -y KDE Software Development
  make menuconfig  打开文本图形窗口
  [*]做成内核
  [M]做成模块
  []不启用此功能 空格选择和切换esc yes保存
  pwd
  /usr/src/linux
  .config  -----生成的文件
  make  编译  ----过程0.5-5小时不等
  ls /boot/config2.6......红帽系统原本内核所用的配置文件  先拷贝过去成.config文件
  make menuconfig  这样出错的概率就小啦
  make
  make modules_install
  make install 

  万一编译一半退出了
  yum install screen
  screen  打开一个
  screen -ls 列出打开的screen 
  screen -r 5111  恢复一个screen 
  ctrl +a ,d  挂起
  exit 退出

二次编译清理  如果有必要 备份配置文件.config
make clean 编译好了二进制模块   清理
make mrproper  清理比较彻底配置文件也会一起清理掉

如何实现部分编译
编译某个子目录下的相关代码
make dir/ eg. make  arch/ 只编译内核核心
make drivers  只编译驱动相关
之编译某个模块
make M=drivers/net/
只编译一个
make drivers/net/pcnet32.ko
将编译完成结果放到别的目录
make o=/tmp/kernel


自己做一个最简单的啥功能都没有的Linxu系统
分区
mkdir /mnt/{boot,sysroot}
mount /dev/hda1 /mnt/boot
mount /dev/dha2 /mnt/sysroot
grub-install --root-directory=/mnt   /dev/hda
cp /boot/vmlinux..... /mnt/boot/vmlinux
mkinitrd /boot/initrd-`uname -r`.img `uname -r`
file /boot/initrd-`uname -r `.img
cp /boot/initrd... /root
cd /root
mv initrd....img initrd...img.gz
gunizp   .....gz
file  initrd.....解压开来的文件  cpio类型

mkdir  test
cd test
cpio -id < ../initrd.....img
上面几步以下一个命令搞定
mkdir iso 
cd iso
zcat /boot/initrd....img | cpio -id   只能展开在当前目录啊   
file init 
vi init
修改以下内容
mkrootdev -t ext3 -o default,ro /dev/hda2
swap注释掉
#resume LABEL=SWAP-sda3
打包
find . | cpio -H newc --quiet -o  | gzip -9 > /mnt/boot/initrd.gz
cd /mnt/boot
vi /mnt/boot/grub/grub.conf
default =0
timeout=5
title Test Linux
root(hd0,0)
kernel /vmlinux
initrd /inited.gz
cd  /mnt/sysroot
mkdri proc sys dev etc/rc.d lib bin sbin boot home var/log usr/{bin,sbin} root tmp -pv
cp /sbin/init  /mnt/sysroot/sbin
cp /bin/bash /mnt/sysroot/bin
ldd /sbin/init
将依赖的库文件拷贝过来
cp /lib/....so /mnt/sysroot/lib/
ldd /bin/bash  
cp 
chroot /mnt/sysroot
vi /mnt/sysroot/etc/inittab
只需要两行啊 
id:3:initdefault:
si::sysinit:/etc/rc.d/rc.sysinit
vi etc/rc.d/rc.sysinit
#!/bin/bash
echo -e "\t welcome to \033[31m magedu Team \033[0m Linux"
/bin/bash
chmod +x
sync +n次
将这个块磁盘 挂载在一个新的Linux上  然后启动就可以了

linux系统裁剪二
扩展之前的小系统 
关机重启
主机名
运行对应应用服务脚本
启动终端
运行用户
定义单用户级别
装载网卡驱动 启用网络功能
提供一个web服务
busybox 只有1M多但是可以模拟数百个命令
添加一块Ide磁盘
/dev/hda1---->/mnt/boot
/dev/hda2---->/mnt/sysroot
 cp /boot/vmlinux..... /mnt/boot/  复制内核
  cd 
  mkdir test
  cd test
  zcat /boot/initrd....img | cpio -id
  vi initrd
  #mkrootdev-t ext3 -o  default,ro  /dev/hda2  修改
  or  可以删掉一些不必要的模块  such as ds  device mapper  逻辑卷 等等
  cd  lib  ； rm -rf ds-*  并且删除注释掉的相关模块
  find . | cpio -H newc --quiet -o | gzip -9 > /mnt/boot/initrd.gz
  grub-install --root-directory = /mnt /dev/hda
  vi /mnt/boot/grub/grub.conf
  default = 0 
  timeout=3
  title magedu linux
  root (hd0,0)
  kernel /vmlinux
  initrd /initrd.gz
  cd /mnt/sysroot
  mkdir etc/{rc.d/init.d} bin sbin proc sys dev lib root mnt media var{lock/subsys,run,log,tmp} usr/{bin,sbin,local}tmp opt home boot -pv
  vi etc/inittab 
  id:3:initdefault:
  si::syinit:/etc/rc.d/rc.sysinit
  vi etc/rc.d/rc.sysinit
  #!/bin/bash
  echo -e "hello"
  /bin/bash
  chmod +x


  复制二进制程序及其依赖的库文件的脚本：
#!/bin/bash
#
DEST=/mnt/sysroot
libcp() {
  LIBPATH=${1%/*}
  [ ! -d $DEST$LIBPATH ] && mkdir -p $DEST$LIBPATH
  [ ! -e $DEST${1} ] && cp $1 $DEST$LIBPATH && echo "copy lib $1 finished."
}

bincp() {
  CMDPATH=${1%/*}
  [ ! -d $DEST$CMDPATH ] && mkdir -p $DEST$CMDPATH
  [ ! -e $DEST${1} ] && cp $1 $DEST$CMDPATH

  for LIB in  `ldd $1 | grep -o "/.*lib\(64\)\{0,1\}/[^[:space:]]\{1,\}"`; do
    libcp $LIB
  done
}

read -p "Your command: " CMD
until [ $CMD == 'q' ]; do
   ! which $CMD &> /dev/null && echo "Wrong command" && read -p "Input again:" CMD && continue
  COMMAND=` which $CMD | grep -v "^alias" | grep -o "[^[:space:]]\{1,\}"`
  bincp $COMMAND
  echo "copy $COMMAND finished."
  read -p "Continue: " CMD
done

or  直接ldd {init,bash}
cp 就可以啦   
sync
sync
chroot /mnt/sysroot  测试下有没有啥问题
create a new virtual machine  ---->挂载这块磁盘啦  
mount -o remount,rw / -n   [挂载时不更新etc mtab 文件]  mount /proc/mounts  显示当前挂载所有系统
这时候执行halt 只是把当前的进程切断掉 但是没有切断电源
halt -p  可以切断电源 但是当前进程是batch的子进程  这时候用exec啊   可以以子进程直接替换父进程 就是说直接以父进程本身执行命令  而不是由生成的子进程来执行
exec halt -p
还是关不掉
切回到原来的磁盘啊 
写一个关机的脚本
vi /etc/rc.d/rc.sysdone脚本，可用于实现为微型的Linux系统关机
#!/bin/bash
#
sync
sleep 2
sync


exec /sbin/halt -p

vi etc/inittab 
l0:0:wait:/etc/rc.d/rc.sysdone
reboot
l6:6:wait:/etc/rc.d/rc.reboot
sync
sleep 1
sync
exec /sbin/reboot
一个脚本既能关机又能重启
vi /etc/rc.d/init.d/halt
#!/bin/bash
case $0 in
*reboot)
command="/sbin/reboot"
*halt)
command="/sbin/halt -p"
*)
echo "only call this script "
esac

case $1 in
start)
;;
stop)
;;
*)
;;
esac

exec $command
chomd +x
cd  etc/rc.d
mkdir rc0.d rc6.d
cd rc0.d
ln -sv ../init.d/halt S99halt
cd rc6.d
ln -sv ../init.d/halt S99reboot
cd rc.d
vi rc
#!/bin/bash
runlevel=$1
for i in /etc/rc.d/rc$runlevel.d/K*;do
$i stop
done
for i in /etc/rc.d/rc$runlevel/S*;do
$i start
done
vi etc/inittab 
l0:0:wait:/etc/rc.d/rc 0

l6:6:wait:/etc/rc.d/rc 6 

-----
l3:3:wait:/etc/rc 3
cd etc/rc.d
mkdir rc3.d
vi init.d/tserver
#!/bin/bash
#chkconfig 35 66 33
#description : tserver

prog=`basename $0`
lockfile=/var/log/subsys/$prog
start(){
echo "starting $proc"
touch $lockfile
}

stop(){
echo "stoping $proc"
rm -f $lockfile
}

status(){
if [ -f $lockfile ];then
echo "start"

else
echo "stoped"
fi
case $1 in 
start)
start
;;
stop)
stop
;;
restart)
stop
start
;;
status)
status
;;
*)
echo "usage:"
exit1
esac

}

cd  rc3.d
ln -sv ../init.d/tserver S66tserver
cd rc6.d
ln -sv ../init.d/tserver K33tserver

vi etc/inittab 
+ l:2345:respawn:mingetty --loginprog=/bin/bash tty1
--loginprog默认执行的是/bin/login  好像还是会提示输入用户密码的l:
执行mingetty的时候会调用另一个程序login   提示输入用户密码
+l:2345:respawn:/sbin/agetty  -l /bin/bash 38400 tty1  ---need login too
原因是少了一个选项l:2345:respawn:/sbin/agetty -n -l /bin/bash 38400 tty1
 把之前编辑的sysinit 脚本中的/bin/bash注释掉

vi /etc/fstab
vi etc/rc.d/rc.sysinit
echo "hello"
echo "remount /"
mount -n -o remount,rw /
echo "set hostname"
if [-f /etc/sysconfig/network];then
 . /etc/sysconfig/network
fi
-z $Hostname | $Hostname ='none' && Hostname =local
/bin/hostname $hostname
mkdir etc/sysconfig
vi etc/sysconfig/hostname
HOSTNAME=hello

这样做实验 两个系统来回切换使用文件系统  会导致文件系统错乱需要修复
修复文件系统
cd /mnt/sysroot
find . | cpio -H newc --quiet -o |gzip > /root/sysroot.gz
umount /dev/hda2
busy...
fuser -km /dev/hda2
umount /dev/hda2
mke2fs -j /dev/hda2
mount /dev/hda2 /mnt/sysroot
cd /mnt/sysroot
zcat /root/sysroot.gz | cpio -id
建议这样做 如果使用e2fsck  可能会导致部分文件丢失
e2fsck -f /dev/hda2

echo 显示不同的颜色
T_RED="\\033[1;31m"    # bold+red
T_GREEN="\\033[1;32m"  # bold+green
T_YELLOW="\\033[1;33m" # bold+yellow
T_BLUE="\\033[1;34m"   # bold+blue
T_CYAN="\\033[1;36m"   # cyan
T_BOLD="\\033[1;37m"   # bold+white
T_NORM="\\033[0;39m"   # normal

怎么看一个变量的长度
A="starting tserver"
echo ${#A}
查看终端大小
stty -F /dev/console size 
25---行  80 ---列
A=`stty -F /dev/console size`
echo ${A#* }----表示从左往右以空格为分隔符  把左边的都去掉
echo ${A##* }----两个#表示找到最后一个空格分隔符 将左边的都去掉

eg.
a='20 80 90 100'
echo ${a#* }----- 80 90 100 显示
echo ${a##* }-----显示100
如果要从右往左的话
echo ${a% *}  从右往左找到第一个空格分隔符 将右边的去掉
echo ${a%% *} 从右往左找到最后一个空格分隔符  将右边的都去掉


cd /mnt/sysroot
vi etc/rc.d/init.d/function
SCREEN=`stty -F /dev/console size 2>/dev/null`
COLUMNS=${SCREEN#* }
[ -z $COLUMNS ] && COLUMNS=80

SPA_COL=$[$COLUMNS-14]

RED='\033[31m'
GREEN='\033[32m'
YELLOW='\033[33m'
BLUE='\033\34m'
NORMAL='\033[0m'


success() {
  string=$1
  RT_SPA=$[$SPA_COL-${#string}]
  echo -n "$string"
  for I in `seq 1 $RT_SPA`;do
    echo -n " "
  done
  echo -e "[   ${GREEN}OK${NORMAL}   ]"
}

failure() {
  string=$1
  RT_SPA=$[$SPA_COL-${#string}]
  echo -n "$string"
  for I in `seq 1 $RT_SPA`;do
    echo -n " "
  done
  echo -e "[ ${RED}FAILED${NORMAL} ]"
}



/etc/rc.d/init.d/tserver脚本，测试SysV服务的定义格式：
#!/bin/bash
#
# chkconfig: 35 66 33
# description: test service script
#
. /etc/rc.d/init.d/functions

prog=tserver
lockfile=/var/lock/subsys/$prog

start() {
  touch $lockfile
  [ $? -eq 0 ] && success "Starting $prog" || failure "Staring $prog"
}

stop() {
  rm -f $lockfile
  [ $? -eq 0 ] && success "Stopping $prog" || failure "Stopping $prog"
}

status() {
  if [ -f $lockfile ]; then
    echo "Running..."
  else
    echo "Stopped..."
  fi
}

usage() {
  echo "Usage: $prog {start|stop|status|restart}"
}

case $1 in
start)
  start ;;
stop)
  stop ;;
restart)
  stop 
  start
  ;;
status)
  status
  ;;
*)
  usage
  exit 1
  ;;
esac


/etc/inittab文件示例：
id:3:initdefault:
si::sysinit:/etc/rc.d/rc.sysinit

l0:0:wait:/etc/rc.d/rc 0
l3:3:wait:/etc/rc.d/rc 3
l6:6:wait:/etc/rc.d/rc 6

1:2345:respawn:/sbin/agetty -n -l /bin/bash 38400 tty1
2:2345:respawn:/sbin/agetty -n -l /bin/bash 38400 tty2



/etc/fstab文件示例：
/dev/hda2    /    ext3    defaults    0 0
/dev/hda1    /boot    ext3    defaults    0 0
proc     /proc    proc    defaults    0 0
sysfs     /sys    sysfs    defaults    0 0


/etc/rc.d/rc.sysinit脚本示例：
#!/bin/bash
#
echo -e "\tWelcome to \033[34mMageEdu\033[0m Linux"

echo "Remount rootfs..."
mount -n -o remount,rw /

echo "Set the hostname..."
[ -f /etc/sysconfig/network ] && . /etc/sysconfig/network
[ -z $HOSTNAME -o "$HOSTNAME" == '(none)' ] && HOSTNAME=localhost
/bin/hostname $HOSTNAME

echo "Initializing network device..."
/sbin/insmod /lib/modules/mii.ko
/sbin/insmod /lib/modules/pcnet32.ko


/etc/rc.d/rc脚本示例：
#!/bin/bash
#
RUNLEVEL=$1

for I in /etc/rc.d/rc$RUNLEVEL.d/K*; do
  $I stop
done

for I in /etc/rc.d/rc$RUNLEVEL.d/S*; do
  $I start
done


cd /mnt/sysroot
mkdir lib/modules
modinfo pcnet32
cp /.....ko  /mnt/sysroot/lib/modules
vi etc/rc.d/init.d/network
#chkconfig 35 9 90
#description this is network script

prog=network
. /etc/rc.d/init.d/function
conf=/etc/sysconfig/network-scripts/ifcfg-eth0
. $conf
start(){
ifconfig eth0 $IPADDR/$NETMASK up
[ ! -z $GATEWAY ] && route add default gw $GATEWAY

}

stop(){
ifconfig eth0 down 
}

status(){
ifconfig etho

}
usage(){
echo " $prog {start|stop|status|restart}"

}

case $1 in
start)
start
success "config network eth0"
;;
stop)
stop
success "stop network eth0"
;;
restart)
stop
start
success "restart network eth0"
;;
 status)
     status
     ;; 
 *)
  usage
  ;;
 esac

mkdir etc/sysconfig/network-scripts/
vi ifcfg-eth0
配置各种ip什么的

cd etc/rc.d/rc0.d
ln -sv ../init.d/network K90network
cd ../rc6.d/
ln -sv ../init.d/network K90network
cd ../rc3.d/
ln -sv ../init.d/network S09network



linux系统裁剪之三

启动后欢迎信息  终端提示信息
/etc/issue
\r uname -r Kernel-version
\m uname -m----i386
用户账号登录
pam:pluggable authentication module  可插入式认证模块
/etc/pam.d/*
不基于pam 登录
nsswitch  network service switch  网络服务转换  定义读哪边找认证用户的文件  这是一个框架  有一堆库
库: libnss_file.so libnss_nis.so  libnss_ldap.so
配置文件 /etc/nsswitch.conf
ls /lib/libnss*
ls /usr/lib/libnss*
cp /usr/lib/libnss_files.so ~ -d  -d复制时保留链接本身
cp /lib/libnss_files* /mnt/sysroot/lib/ -d
cp /usr/lib/libnss_files.so /mnt/sysroot/usr/lib -d
cp -d /usr/lib/libnss3.so /usr/lib/libnssckbi.so /usr/lib/libnssutil3.so /mnt/sysroot/usr/lib/
cp /etc/nsswitch.conf /mnt/sysroot/etc/
保留几行就可以了
passwd : files  就是找的是/etc/passwd文件
shadow:files
group:files
hosts:files dns  /etc/hosts中找不到再找dns
grep -E "^(root|hadoop)\>" /etc/passwd > /mnt/sysroot/etc/passwd
grep -E "^(root|hadoop)\>" /etc/shadow > /mnt/sysroot/etc/shadow
grep -E "^(root|hadoop)\>" /etc/group > /mnt/sysroot/etc/group
sync
修改inittab 可以不用agetty 了 用mingetty就可以了
1:2345:respawn:/sbin/mingetty tty1
cp /bin/login /mnt/sysroot/bin
ldd /bin/login 
拷贝相关的库文件
sync
[ciitc_healthy_tst_batch_tc@xen15-2 base_domain]$ echo $PS1
[\u@\h \W]\$
配置单用户模式
Vi etc/inittab
l1:1:wait:/etc/rc.d/rc 1
cd etc/rc.d/
mkdri rc1.d
cd rc1.d
ln -sv ../init.d/network K90network
ln -sv ../init.d/tserver K90tserver
cp /etc/init.d/single /mnt/sysroot/etc/rc.d/init.d/
cd etc/rc.d/rc1.d
ln -sv ../init.d/single S98single
sync

linux系统裁剪四
busybox 完成系统定制   www.busybox.net
很小  但是安装编译完成之后再bin sbin下生成各种链接到busybox  完成各种功能
kernel+initrd(busybox)-rootfs(busybox)
查看本机硬件信息
/proc/cpuinfo
lsusb
lspci
hal-device  所有硬件信息  非常的详细

如何编译busybox
make menuconfig
---busybox settings---build options---build busybox as a static binary  就是把模块编译进来 不用再使用连接了  这样 程序拿到哪里就可以直接使用了 不用担心依赖什么库文件之类的  向之前拷贝/bin/bash 过来是不能直接用的 还要将相关的库文件拷贝到lib下才能正常使用
  install options  设置安装到哪里去
make install
很可能出错 因为依赖新版内核的头文件  
下载一个新版的内核 
tar zxvf vmlinux..... -C /usr/src/
cd /usr/src/linux....../include/mtd/
ubi-user.h
mkdir -p /busybox/include/mtd
cd busybox/include/mtd
cp /usr/src/linux..../include/mtd/ubi-user.h .
make install

/dev/hda1 ext3 /boot
/devhda2 ext3 /
编译完成之后在当前目录下有一个_install  就是所有的安装文件啦
cp _install /tmp/busybox
cd /tmp/busybox
rm linuxrc  链接文件用不到
mkdir proc sys etc dev mnt/sysroot lib lib/modules  tmp -pv
modinfo ext3
cp /lib/modules/........ko lib/modules
  vi init
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
insmod /lib/modules/jbd.ko
insmod /lib/modules/ext3.ko
mdev -s  检测所有的设备
mount -t ext3 /dev/hda2  /mnt/sysroot
exec  switch_root  /mnt/sysroot  /sbin/init
  chmod +x init

mknod devconsole c 5 1
mknod dev/null c 1 3
find . | cpio -H newc --quiet -o | gzip > /mnt/boot/initrd.gz
cp -r /boot/vmlinux.... /mnt/boot/vmlinux
grub-install --root-directory=/mnt hda
vi /mnt/boot/grub/grub.conf
default=0
timeout=5
title mylinux
root (hd0,0)
kernel /vmlinux ro root=/dev/hda2 quiet
initrd /initrd.gz
接下来准备根文件系统
cd ~
cd busybox
cp _install  /mnt/sysroot -a
cd /mnt/sysroot
mkdir -pv proc dev tmp sys var{log,lock,run} lib etc/rc.d/init.d bin/modules sbin root boot mnt media opt 
vi etc/inittab
::sysinit:/etc/rc.d/rc.sysinit
console::respawn:-/bin/sh
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r

vi etc/fstab
sysfs                   /sys                    sysfs   defaults        0 0
proc                    /proc                   proc    defaults        0 0
/dev/hda1               /boot                   ext3    defaults        0 0
/dev/hda2               /                       ext3    defaults        1 1

创建两个必要的设备文件：
# mknod  dev/console  c  5  1
# mknod  dev/null  c  1  3

vim  etc/rc.d/rc.sysinit

#!/bin/sh
echo -e "\tWelcome to  \033[31mMageEdu\033[0m Linux"

echo -e "Remounting the root filesystem ..."
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -o  remount,rw  / 

echo -e "Creating the files of device ..."
mdev -s 

echo -e "Mounting the filesystem ..."
mount -a
swapon -a

echo -e "Starting the log daemon ..."
syslogd
klogd

echo -e "Configuring loopback interface ..."
ifconfig  lo  127.0.0.1/24
ifconfig eth0 172.16.100.9/16

# END

chmod +x  etc/init.d/rc.sysinit
sync

马哥做的笔记

一步步手动构建小于10M的类嵌入式Linux系统

前提：
1、一个作为宿主机的Linux；本文使用的是Redhat Enterprise Linux 5.8；
2、在宿主机上提供一块额外的硬盘作为新系统的存储盘，为了降低复杂度，这里添加使用一块IDE接口的新硬盘；
3、Linux内核源码，busybox源码；本文使用的是目前最新版的linux-2.6.38.5和busybox-1.20.2。

说明：本文是一个step by step的实做指南；

一、为系统上的新硬盘建立分区，这里根据需要先建立一个大小为100M的主分区作为新建系统的boot分区和一个512M的分区作为目标系统（即正在构建的新系统，后面将沿用此名称）的根分区；100M的分区格式化后将其挂载至/mnt/boot目录下；512M的分区格式化后将挂载至/mnt/sysroot目录；

说明：
1、此处的boot和sysroot的挂载点目录名称尽量不要修改，尤其是boot目录，否则您必须保证后面的许多步骤都做了相应的改动；
2、新建系统的boot目录也可以跟根目录在同一个分区，这种方式比独立分区还要简单些，因此这里将不对此种方法再做出说明；

二、编译内核源代码，为新系统提供一个所需的内核（本例中的源代码包都位于/usr/src目录中）

# cd  /usr/src
# tar jxvf linux-2.6.38.5.tar.bz2
# ln  -sv  linux-2.6.38.5  linux
# cd linux

然后下载ftp://172.16.0.1/pub/Sources/kernel/kernel-2.6.38.1-i686.cfg至当前目录中，并重命名为.config。

# make menuconfig

根据您的实际和规划选择所需要的功能；本实例计划制作一个具有网络的功能的微型linux且不打算使用内核模块，因此，这里选择把本机对应的网卡驱动直接编译进了内核。作者使用的是vmware Workstation虚拟机，所以，所需的网上驱动是pcnet32的，其它的均可按需要进行选择。选择完成后需要保存至当前目录下.config文件中。

# make  SUBDIR=arch/
# cp arch/x86/boot/bzImage  /mnt/boot

# make menuconfig

提示：为了实现后面的功能，请务必将文件系统中的ext3和网卡的驱动程序直接编译进内核；否则，就需要手动装载这些相关文件系统的模块；

三、编译busybox

# cd /usr/src
# tar  -jxvf  busybox-1.20.2.tar.bz2
# cd  busybox-1.20.2
# mkdir include/mtd 
# cp  /usr/src/linux/include/mtd/ubi-user.h  include/mtd/
# make menuconfig

说明：
1、此处需要选择 Busybox Settings --> Build Options -->  Build BusyBox as a static binary (no shared libs)，这样可以把Busybox编译成一个不使用共享库的静态二进制文件，从而避免了对宿主机的共享库产生依赖；但你也可以不选择此项，而完成编译后把其依赖的共享库复制至目标系统上的/lib目录中即可；这里采用后一种办法。
2、修改安装位置为/mnt/sysroot;方法为：Busybox Settings --> Installation Options --> (./_install) BusyBox installation prefix，修改其值为/mnt/sysroot。

# make  install

安装后的文件均位于/mnt/sysroot目录中；但为了创建initrd，并实现让其启动以后将真正的文件系统切换至目标系统分区上的rootfs，您还需要复制一份刚安装在/mnt/sysroot下的busybox至另一个目录，以实现与真正的根文件系统分开制作。我们这里选择使用/mnt/temp目录；

# mkdir -pv /tmp/busybox
# cp -r /mnt/sysroot/*  /tmp/busybox

四、制作initrd

# cd  /tmp/busybox

1、建立rootfs：
# mkdir -pv  proc  sys  etc/init.d  tmp  dev  mnt/sysroot

2、创建两个必要的设备文件：
# mknod  dev/console  c  5  1
# mknod  dev/null  c  1  3

3、为initrd制作init程序，此程序的主要任务是实现rootfs的切换，因此，可以以脚本的方式来实现它：

# rm  linuxrc
# vim  init
添加如下内容：
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
insmod /lib/modules/jbd.ko
insmod /lib/modules/ext3.ko
mdev -s
mount -t ext3 /dev/hda2  /mnt/sysroot
exec  switch_root  /mnt/sysroot  /sbin/init

给此脚本执行权限：
chmod  +x  init

4、制作initrd
# find  .  | cpio  --quiet  -H newc  -o  | gzip  -9 -n > /mnt/boot/initrd.gz

五、建立真正的根文件系统

# cd  /mnt/sysroot

1、建立rootfs：
# mkdir -pv  proc  sys  etc/rc.d/init.d  tmp  dev/pts  boot  var/log  usr/lib

2、创建两个必要的设备文件：
# mknod  dev/console  c  5  1
# mknod  dev/null  c  1  3

3、建立系统初始化脚本文件

# vim  etc/rc.d/rc.sysinit

添加如下内容：

#!/bin/sh
echo -e "\tWelcome to  \033[31mMageEdu\033[0m Linux"

echo -e "Remounting the root filesystem ..."
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -o  remount,rw  / 

echo -e "Creating the files of device ..."
mdev -s 

echo -e "Mounting the filesystem ..."
mount -a
swapon -a

echo -e "Starting the log daemon ..."
syslogd
klogd

echo -e "Configuring loopback interface ..."
ifconfig  lo  127.0.0.1/24
ifconfig eth0 172.16.100.9/16

# END

而后让此脚本具有执行权限：
chmod +x  etc/init.d/rc.sysinit

4、配置init及其所需要inittab文件

# cd  /mnt/sysroot
# rm  -f  linuxrc

为init进程提供配置文件：
# vim  etc/inittab

添加如下内容：
::sysinit:/etc/rc.d/rc.sysinit
console::respawn:-/bin/sh
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r

5、为系统准备一个“文件系统表”配置文件/etc/fstab
# vim  etc/fstab

添加如下内容：
sysfs                   /sys                    sysfs   defaults        0 0
proc                    /proc                   proc    defaults        0 0
/dev/hda1               /boot                   ext3    defaults        0 0
/dev/hda2               /                       ext3    defaults        1 1

6、由于在rc.sysinit文件中启动了日志进程，因此系统在运行中会产生大量日志并将其显示于控制台；这将会经常性的打断正在进行的工作，为了避免这种情况，我们这里为日志进程建立配置文件，为其指定将日志发送至/var/log/messages文件；

# vim  etc/syslog.conf

添加如下一行：
*.info    /var/log/messages

六、好了，至此一个简易的基于内存运行的小系统已经构建出来了，我们接下来为此系统创建所需的引导程序

# grub-install  --root-directory=/mnt  /dev/hda

说明：此处的/dev/hda为目标系统所在的那块新磁盘；

接下来为grub建立配置文件：
# vim  /mnt/boot/grub/grub.conf

添加类似如下内容：

default        0
timeout        3
color    light-green/black light-magenta/black
title    MageEdu Linux (2.6.38.5)
    root (hd0,0)
    kernel /bzImage ro root=/dev/hda2 quiet
    initrd /initrd.gz


接下来将此块硬盘接入一个新的主机（这里使用的是虚拟机），启动一下并测试使用。

七、为新构建的ToyLinux启用虚拟控制台

这个可以通过宿主机来实现，也可以直接启动刚构建成功的小Linux进行配置。我们这里采用通过宿主机的方式（重新启动宿主机）：
# cd /mnt/sysroot

将 etc/inittab文件改为如下内容：
::sysinit:/etc/init.d/rc.sysinit
tty1::askfirst:/bin/sh
tty2::askfirst:/bin/sh
tty3::askfirst:/bin/sh
tty4::askfirst:/bin/sh
tty5::askfirst:/bin/sh
tty6::askfirst:/bin/sh
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r

好了，接下来就可以测试验正六个虚拟控制台的使用了。

八、尽管上述第七步已经实现了虚拟控制台，但其仍是直接进入系统，且系统没有用户帐号等安全设施，这将不利于系统的安全性。因此，接下来的这步实现为系统添加用户帐号（这里仍然基于宿主机实现）。

1、为目标主机建立passwd帐号文件
# cd /mnt/sysroot
# vim etc/passwd

添加如下内容：
root:x:0:0::/root:/bin/sh
而后为root用户创建“家”目录：
# mkdir root

2、为目标主机建立group帐号文件
# vim  etc/group

添加如下内容：
root:x:0:

3、为目标主机建立shadow影子口令文件，这里采用直接复制宿主机的shadow文件中关于root口令行的行来实现
# grep  "^root"  /etc/shadow  > etc/shadow

注：等目标主机启动时，root用户的口令也是宿主机的root用户的口令。您可以在目标主机启动以后再动手更改root用户的口令。

4、将 etc/inittab文件改为如下内容：
::sysinit:/etc/init.d/rc.sysinit
::respawn:/sbin/getty 9600 tty1
::respawn:/sbin/getty 9600 tty2
::respawn:/sbin/getty 9600 tty3
::respawn:/sbin/getty 9600 tty4
::respawn:/sbin/getty 9600 tty5
::respawn:/sbin/getty 9600 tty6
::shutdown:/bin/umount -a -r
::ctrlaltdel:/sbin/reboot


好了，接下来就可以重新启动目标主机进行验正了。

九、在系统登录时提供banner信息

这个可以通过宿主机来实现，也可以直接在目标主机上进行配置。这里采用直接在目标主机上配置的方式：

# vi  /etc/issue
添加如下内容：
Welcome to MageEdu Linux(http://www.magedu.com)...
Kernel \r

注：这里的内容可以根据你的需要进行修改。

十、在系统启动时为系统提供主机名称：

这个可以通过宿主机来实现，也可以直接在目标主机上进行配置。这里采用直接在目标主机上配置的方式：

1、创建保存主机名称的配置文件
# mkdir /etc/sysconfig
# vi  /etc/sysconfig/network
添加如下内容：
HOSTNAME=marion.example.com

2、编辑系统初始化脚本，实现开机过程中设定主机名称
# vi /etc/init.d/rc.sysinit
在文件尾部添加如下行：

HOSTNAME=
[ -e  /etc/sysconfig/network  && -r /etc/sysconfig/network ] && source /etc/sysconfig/network
[ -z ${HOSTNAME} ] && HOSTNAME="localhost"
/bin/hostname  ${HOSTNAME}

echo ${a:-30}  如果a变量没有值 那么就是-30
echo ${a:+30} 如果a不空哪个使用30这个值
echo ${a:=30}  如果a为空不但显示为30 并且将30 赋予a
a='hello world'
echo ${a:2:3}
llo   偏移2个 显示3个
/etc/init.d/下的脚本也能支持配置文件
/etc/sysconfig/与服务同名的配置文件
在脚本使用 . /etc/sysconfig/....
test(){

local a=1  -----局部有效 不会影响全局
}

mktemp 创建临时文件或目录
mktemp /tmp/file.xx  
-d 临时目录
trap  捕捉信号
trap 'command' 信号列表
#/bin/bash
trap "echo yuo go...." IN
while 1;do
echo "hello"
sleep 3
doen

当你按ctrl +c 的时候也会停止不了的  按ctrl +c 会显示you go...
kill -l

#!/bin/bash
net=92.168.0
trap 'echo "quit.";exit 1' INT  如果不加这个 按ctrl+c只会当前这次不ping但是并不会停止这个脚本 所以 捕捉到这个信号的时候就退出啦
for i in {200..254};do
if ping -c 1 -W $net.$i > /dev/null
then 
echo $net.$i is up
else
echo is down 

done

计划任务
执行一次
at
at 10:30
HH:MM DD.MM.YY MM/DD/YY  绝对时间
相对时间
now+#
单位 minutes hours weeks days
模糊时间
noon midnight teatime[下午四点]
命令的执行结果将以邮件的形式发送给安排任务的用户
at -l | atq
at -d | atrm 

batch-----选择系统空闲时候执行任务 不需要指定执行的时间
/etc/at.deny

周期性执行
cron  自身是一个不间断运行的服务
anacron  cron的补充 能够实现当cron因为各种原因在过去时间点该执行却未执行的任务在系统恢复正常时执行
一般在服务器上就不用这个啦   本身就一直在运行的 
系统cron
/etc/crontab
分钟 小时 天 月 周  用户  任务

用户cron
/var/spool/cron/`username`
分钟 小时 天 月 周  任务
有效取值
0-59 分钟
0-23 小时
1-31 天
1-12 月
0-7  0.7都是周日星期
通配表示
*对应的所有有效取值

3 * * * *   每隔小时的第三分钟
3 * * * *  礼拜天的每个小时第三分钟
13 12 * * *  每天 12:13执行一次
13 12 * * 5  每周五的12:13
, 离散取值
10,40 * * * *  
10,40 * * * 2,5

-  连续时间点
10 02 * * 1-5
/  每
*/3 * * * *  每三分钟
00 */2 * * *  每两小时
10 01 */2 * *  每两天
执行结果将发给贝蒂管理员
*/3 * * * * cat /etc/issue > /dev/null  只发错误的信息
cron 执行的所有命令都去path环境变量中去找
一般path: bin sbin /usr/bin /usr/sbin
有时候明明手动执行时可以的 但是cron就不行了 
/bin/cat  
or
#!/bin/bash
export PATH=   使用脚本里的变量   

crontab
      -l  list
      -e edit
      -r  remove
      -u username
anacron  顶多监控每天  每月 每周
/etc/anacrontab
1[过去一天没有执行了 ] 65[开机后的65min开始执行]  cron.daily[描述信息] run-parts /etc/cron.daily   
ps -ef | grep crond
service crond status


linux系统裁剪五
硬件驱动initrd
仅需要提供内核访问真正根文件系统所需要的驱动
存储设备 和文件系统相关模块
剩下的驱动在系统初始化脚本提供  rc.sysinit
rootfs busybox 不支持bash  需要手动移植 /etc/inittab 不支持运行级别  格式略有不同
和上面小节类似

linux日志系统
syslog  rhel5
/etc/syslog.conf
接下来去翻译下rhel5.x系统上自带的syslog的配置文件/etc/syslog.conf 
# 表示将所有facility的info级别,但不包括mail,authpriv,cron相关的信息,记录到 /var/log/messages文件 
*.info;mail.none;authpriv.none;cron.none                /var/log/messages 

# 表示将权限,授权相关的所有基本的信息,记录到/var/log/secure文件中.这个文件的权限是600 
authpriv.*                                              /var/log/secure 

# 表示将mail相关的所有基本的信息记录到/var/log/maillog文件中,可以看到路径前面有一个"-" 
# "-" 表示异步写入磁盘, 
mail.*                                                  -/var/log/maillog 

# 表示将任务计划相关的所有级别的信息记录到/var/log/cron文件中 
cron.*                                                  /var/log/cron 

# 表示将所有facility的emerg级别的信息,发送给登录到系统上的所有用户 
*.emerg                                                 * 

# 表示将uucp及news的crit级别的信息记录到/var/log/spooler文件中 
uucp,news.crit                                          /var/log/spooler 

# 表示将local7的所有级别的信息记录到/var/log/boot.log文件中, 
# 上面说过local0 到local7这8个是用户自定义使用的,这里的local7记录的是系统启动相关的信息 
local7.*                                                /var/log/boot.log 
service syslog reload  不建议重启
配置文件定义格式为: facility.priority        action 
facility,可以理解为日志的来源或设备目前常用的facility有以下几种： 
    auth      # 认证相关的 
    authpriv  # 权限,授权相关的 
    cron      # 任务计划相关的 
    daemon    # 守护进程相关的 
    kern      # 内核相关的 
    lpr           # 打印相关的 
    mail          # 邮件相关的 
    mark          # 标记相关的 
    news          # 新闻相关的 
    security # 安全相关的,与auth 类似  
    syslog       # syslog自己的 
    user         # 用户相关的 
    uucp         # unix to unix cp 相关的 
    local0 到 local7 # 用户自定义使用 
    *        # *表示所有的facility 


priority(log level)日志的级别,一般有以下几种级别(从低到高) 
    debug           # 程序或系统的调试信息 
    info            # 一般信息
    notice          # 不影响正常功能,需要注意的消息 
    warning/warn    # 可能影响系统功能,需要提醒用户的重要事件 
    err/error       # 错误信息 
    crit            # 比较严重的 
    alert           # 必须马上处理的 
    emerg/panic     # 会导致系统不可用的 
    *               # 表示所有的日志级别 
    none            # 跟* 相反,表示啥也没有 

action(动作)日志记录的位置 
    系统上的绝对路径    # 普通文件 如： /var/log/xxx 
    |                   # 管道  通过管道送给其他的命令处理 
    终端              # 终端   如：/dev/console 
    @HOST               # 远程主机 如： @10.0.0.1      
    用户              # 系统用户 如： root 
    *                   # 登录到系统上的所有用户，一般emerg级别的日志是这样定义的 

定义格式例子： 
mail.info   /var/log/mail.log # 表示将mail相关的,级别为info及 
                              # info以上级别的信息记录到/var/log/mail.log文件中 
auth.=info  @10.0.0.1         # 表示将auth相关的,基本为info的信息记录到10.0.0.1主机上去 
                              # 前提是10.0.0.1要能接收其他主机发来的日志信息 
user.!=error                  # 表示记录user相关的,不包括error级别的信息 
user.!error                   # 与user.error相反 
*.info                        # 表示记录所有的日志信息的info级别 
mail.*                        # 表示记录mail相关的所有级别的信息 
*.*                           # 你懂的. 
cron.info;mail.info           # 多个日志来源可以用";" 隔开 
cron,mail.info                # 与cron.info;mail.info 是一个意思 
mail.*;mail.!=info            # 表示记录mail相关的所有级别的信息,但是不包括info级别的 


syslogd
系统日志
/var/log/message  标准系统错误日志信息 非内核产生引导信息 各子系统产生的信息
/var/log/maillog  邮件系统产生的日志信息 
/var/log/secure  登录相关信息

日志滚动[日志切割] message 当前日志 message1  历史日志   
logrotate  
/etc/cron.daily/logrotate
/etc/logrotate.conf
/etc/logrotate.d/*
[ciitc_healthy_tst_ws@xen17-193 logs]$ more /etc/logrotate.conf 
weekly  全局的  每周滚动一次
rotate 4  保留4个
create  滚动完创建一个新的
include /etc/logrotate.d  包括进其他的子系统配置
/var/log/wtmp {
    monthly  每月滚动
    create 0664[权限] root[用户] utmp[文件名]
        minsize 1M 最小大小
    rotate 1  保留一个
}
chkconfig --list syslog
klogd
kernel日志
/var/log/dmesg
#dmesg

syslog-ng  rhel6
ng next generation 

http://ant595.blog.51cto.com/5074217/1080922

rsyslog:
http://my.oschina.net/0757/blog/198329

[ciitc_healthy_tst_ws@xen17-193 logs]$ more /etc/sysconfig/rsyslog 
SYSLOGD_OPTIONS="-c 5"
-c 指定运行的版本号
-r 选项以允许接受外来日志消息。
     -s ip 表示只允许接收来自指定ip的日志消息，提高安全性。多个ip之间使用冒号分隔，例如：SYSLOGD_OPTIONS='-r -s 192.168.0.2:192.168.0.3' 
[ciitc_healthy_tst_ws@xen17-193 logs]$ more /etc/rsyslog.conf 

 linux系统裁剪六 添加ssh服务

telnet 远程登录协议 23 tcp
c/s
s:服务器端
c:客户端
认证和传输都是明文的
ssh secure shell  应用层协议 22/tcp
通信和认证过程都是加密的  还能实现主机认证
ssh1 ssh2  ssh1已经不是很安全了
认证过程
基于密码
基于密钥
linux openSSH
服务器端sshd /etc/ssh/sshd_config
客户端ssh /etc/ssh/ssh_config
ssh ip    不指定用户名  以当前用户登录远程机器上的用户
ssh username@ip
ssh -l username ip
ssh user@ip 'command'  登录远程主机执行完命令后退出 显示结果到本地


ssh-keygen  密钥生成器
ssh-keygen 
  -t rsa
  ~/.ssh/id_rsa  私钥
  ~/.ssh/id_rsa.pub  公钥
  #-f  file
  #-P ''
ssh-copy-id 将公钥传输至远程服务器
将公钥复制到远程某个用户的家目录下的.ssh/authorized_keys 
手动复制
scp ~/.ssh/id_rsa.pub root@ip:~
ssh user@ip
mkdir .ssh  权限必须是700
cat id_rsa.pub >> .ssh/authorized_keys
ssh-copy-id [-i ~/.ssh/id_rsa.pub] root@ip

scp 跨主机安全复制工具
-r | -a
scp user@ip:/path_file /path_to/local
scp localfile user@ip:/path_remote
dropbear: 嵌入式系统专用的ssh服务器端和客户端工具
服务器端：dropbear
  dropbearkey
客户端：dbclient

dropbear默认使用nsswitch实现名称解析
/etc/nsswitch.conf
/lib/libnss_files*
/usr/lib/libnss3.so
/usr/lib/libnss_files*
dropbear会在用户登录检查其默认shell是否当前系统的安全shell
/etc/shells
主机密钥默认位置：
/etc/dropbear/
RSA: dropbear_rsa_host_key
长度可变, 只要是8的整数倍，默认为1024
DSS: dropbear_dss_host_key
长度固定，默认为1024
dropbearkey
-t rsa|dsa 
-f /path/to/KEY_FILE
-s SIZE

kickstart
yum install system-config-kickstart
ksvalidator /root/anakonda-ks.cfg

sudo 
/etc/sudoers
vimudo 
who witch_hosts=(runners)  command
root ALL=(ALL)   ALL
 用户别名
主机别名
runas alias
cmd alias
别名只能使用大写英文字母的组合
User_Alias USERADMIN=
系统用户的用户名
组名 ％
还可以包含其他用户别名
witch_hosts
Host_Alias
主机名
ip
网络地址
其他别名
！username 取反
runas别名
用户名
％组名
其他runas别名
cmd alias
命令最好使用绝对路径
可以是目录    表示此目录内的所有命令
其他命令别名

定义hadoop可以用root用户运行Useradd命令
kailei ALL=(root) /usr/sbin/useradd
sudo  默认第一次登陆后会记录认证信息 5分钟内不会再要求输入
sudo －k  下次输入时需要再次输入密码   使认证信息失效
－l   查看当前用户所有可以使用的sudo命令
NOPASSWD:COMMADN
NOPASSWD:ALL

User_Alias USERADMIN=hadoop,&hadoop,%useradmn
Cmd_Alias USERCMD=/usr/sbin/useradd,/usr/sbin/usermod,/usr/sbin/userdel,!/usr/bin/passwd root,/usr/bin/passwd [a-zA-Z]*
USERADMIN ALL=(root) NOPASSWD:USERMD

OPENSSL
V1  无法有效阻止中间人的漏洞  所以一般不怎么用了  尽量食用v2
客户端命令
ssh
windows
putty
securecrt
manager
shell
服务器端
sshd
ssh  /etc/ssh/ssh_config
sushi /etc/ssh/sshd_config

DNS
magedu.com 182.26.100.0/24
ns 172.16.100.1
www 172.16.100.{3,1}
mail 172.16.100.2
ftp www的别名
bind
yum  install bind bind-utils
主配置文件  /etc/name.cof
主要定义bind进程的工作属性  
区域的定义
/etc/rndc.key
rndc  remote name domain controller
密钥文件
/etc/rndc.conf  配置文件
区域数据文件  默认需要管理员自己创建
   ／etc/name.d/  文件名自己定义
／etc/init.d/named   服务启动脚本     reload| start| stop|restart|status| configtest  测试配置文件有没有语法错误
进程名称  named
bind只是软件包的名字
bind-chroot
/var/named/chroot/
tcp 953     etc/named.conf
etc/rdnc.key
sbin/named
var/named
caching-nameserver
缓存dns服役
named—checkconf
checkzone
dig -t NS . 
more /etc/resolve.conf
service named start
dns协议端口
udp/tcp 53
953/tcp  rndc
socket  :ip:port
vi /etc/name.conf
global  {
＃jlisten-on port 53 {127.0.0.1; }; 如果使用127.0.0.1其他机器不能查询到  如果需要其他机器刻苦查询使用0.0.0.0  or ip  addr

directory “/var/named”;  每项以分号结尾
}

根区域定义
zone “zone name ” in {
#区域属性
type {master|slave|hint|forward}
}
主区域
file “ 区域数据文件可以使用相对路径”

从区域
file “区域数据文件”
master {master1_ip; }

zone “.” IN {
type hint;
file “named.ca”;
}

zone “localhost” IN {
type master ;
file “named.localhost”;
}

zone “0.0.127.in-addr.arpa” IN{
type master;
file “named.loopback”;
}


#named-checkconf
#named-checkzone “.” /var/named/named.ca
# service named configtest
 more /var/log/message
setenforce 0
/etc/selinux/config
more /etc/resolve.conf
nameserver 本机ip
dig -t NS . @A.root-server.net.
chkconfig —level 2345 named on 

zone “magedu.com” IN{
type master;
file “magedu.com.zone”;

};
#named-checkconf
cd /var/named
vi magedu.com.zone
TTL 600
@[自动读取配置文件中的“magedu.com”] 
or 
magedu.com. IN SOA  ns1.magedu.com.  admin.magedu.com.(
2013040101  序列号
1H  刷新时间
5M 重试时间
2D 过期时间
6H)
magedu.com.
or 
    IN NS ns1.magedu.com.
    IN MX 10 mail
ns1     IN A 172.16.100.1
mail IN A 172.16.100.2
www  IN A 172.16.100.1
www IN A 172.16.100.3
ftp IN CNAME www
