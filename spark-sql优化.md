spark.default.paramller
如果用了spark sql ,那么这个stage的并行度就失效,默认读hive表的block,规划并行度.导致stage,效率降低.
解决办法,repatition算子