map阶段有3个task ,reduce 有三个task . <br/>
每个task只会创建共计一个文件,为reduce的三个task (hash shufflemanager 3个文件),共计3个.每个文件中 reducetask 由 offset 分割. <br/>
如果之前map端合并,core2的话 ,就2个了. <br/>
spark.shuffle.sort.bypassMergeThresh : 200 <br/>
task小于200 数据不用排序.(最终task合并成一个文件) <br/>

tungsten-sort , 自己实现了一套内存管理机制,,避免了shuffle中大量的oom,等等内存.




