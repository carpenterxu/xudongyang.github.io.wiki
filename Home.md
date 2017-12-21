Welcome to the xudongyang.github.io wiki!
#1 mapping 流程里面意外down掉
检查发现问题出在samtools工具对bam文件排序的过程中，-m 后分配的内存过大（15G）在计算节点上分配内存失败！报错类型：[Segmentation fault](http://blog.chinaunix.net/uid-23069658-id-3959636.html) 
应该是出现非法内存访问[非法内存访问](http://blog.chinaunix.net/uid-24347760-id-1989555.html)
解决办法：将samtools 申请的内存改为8G(.../opt70max/etc/workflows/onestep/fastqMap.py line 112)

#2 bwa 里面设置mapping序列的长度