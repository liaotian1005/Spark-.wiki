每个节点可以起一个或多个Executor。
每个Executor由若干core组成，每个Executor的每个core一次只能执行一个Task。
每个Task执行的结果就是生成了目标RDD的一个partiton。
Task被执行的并发度 = Executor数目 * 每个Executor核数。

Job
一个action算子就算一个Job，比方说count，first等。
Stage
一个Job被拆分成若干个Stage，每个Stage执行一些计算,
Task
每个Stage是一个task set，包含若干个task,
Task是Spark中最小的工作单元，在一个executor上完成一个特定的事情。

Task的数目 最好是 集群的2-3倍 这样的话 ,及时有一个core运算结束也不会空闲.