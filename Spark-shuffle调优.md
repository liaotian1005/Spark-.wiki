什么情况发生shuffle <br/>
groupbykey ,reducebykey , countbykey ,join .<br/>
什么是shuffle <br/>
groupbykey,把分布式在集群各个节点的数据中同一个key,对应的values,集中到一个节点的一个executor 一个task中.<br/>
集中完了之后,我们再处理
