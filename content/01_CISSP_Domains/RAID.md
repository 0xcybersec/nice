RAID我知道它是磁盘阵列,用于数据冗余存储的,但其实它有很多种分类.
RAID0: 没有冗余设计,只是把数据分散到不同硬盘上
RAID1: 镜像备份,就是同一份数据备份到不同的硬盘上
RAID2: 将数据本身和修正用的冗余码分散到不同的硬盘中,数据按Byte或Bit为单位进行分割,最少需要2张硬盘放数据,1张硬盘放修正冗余码.所以它很少被使用.
RAID0+1,就是0和1的方式组合,即分散又有镜像备份.
RAID1+0,类似.
RAID3
RAID4
RAID5
RAID6

[RAIDの種類と構成について｜RAID5、RAID1+0、RAID6｜データ復旧](https://www.rescue-center.jp/explanation/raid/type.html)