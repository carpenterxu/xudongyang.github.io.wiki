Welcome to the xudongyang.github.io wiki!
# mapping 流程里面意外down掉
检查发现问题出在samtools工具对bam文件排序的过程中，-m 后分配的内存过大（15G）在计算节点上分配内存失败！