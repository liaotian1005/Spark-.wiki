spark.shuffle.manager , hash <br/>


map阶段有3个task ,reduce 有三个task . <br/>
每个task只会创建共计一个文件,为reduce的三个task (hash shufflemanager 3个文件),共计3个.每个文件中 reducetask 由 offset 分割. <br/>
如果之前map端合并,core2的话 ,就2个了. <br/>
spark.shuffle.sort.bypassMergeThresh : 200 <br/>
task小于200 数据不用排序.(最终task合并成一个文件) <br/>

tungsten-sort , 自己实现了一套内存管理机制,,避免了shuffle中大量的oom,等等内存.<br/>

consolidation机制依旧生效 <br/>

如何使用,
1.不需要排序 hash ,性能高<br/>
2.需要按key排序,使用sort ,默认 <br/>
3.你不需要排序 ,希望每个task输出合并成一份最终排序 减少性能开销,可以去调节bypassmerger,(task 500,meger 500) <br/>
4.如何选用sort ,spark较高 使用tungsten. <br/>

生成环境不建议直接使用 3,4 , 现在80%都是 sort + consolidation 其他机制调优 <br/> 




