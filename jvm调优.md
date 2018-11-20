jvm 堆<br/>

young :新生代区<br/>
(eden survive2 survive1 )<br/>
对象首先会创建到eden survive1 区,由于绝大部分对象会回收 minor gc , 多次回收 还存活的 会进入survive2 区,最后到 old区,<br/>
survive2满了 对象会通过jvm担保机制进入old区<br/>
默认大小比   eden :survive1:survive2   8:1:1 ,<br/>
old: 经过young长时间稳定存活的对象不会经常回收 ,但是回收通过 full gc 极大降低性能<br/>

spark中有60%用于对象缓存 40%用于jvm .优化之一是进行 大小重新分配<br/>