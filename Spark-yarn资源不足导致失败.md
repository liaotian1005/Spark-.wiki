可以指定提交到hadoop队列,
每个队列是有自己的资源的,
假设500g ,200core

某个spark app, submit,executor,80个,每个4g内存.每个exector 2core.
消耗掉320g ,160core.
一看是足够,
实际运行是要比配置的大一些的.很有肯能400g内存,190core.
如果又提交一模一样的任务,可能会出现问题