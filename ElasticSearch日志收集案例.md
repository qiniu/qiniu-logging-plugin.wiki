本篇介绍如何利用本plugin来搜集ElasticSearch的日志。当然ElasticSearch本身就是用来存储日志数据的，这里选择它并没有其他的意思，只是因为它的最新版本用的是 log4j2 的日志框架。

我们选择的 ElasticSearch 的版本是 6.2.1 ，它的 log4j2.properties 配置文件在 $ELASTIC_SEARCH_HOME/config 目录下面。我们打开这个文件，进行相关的修改。

加入的部分：

```
#self defined appender qiniu
appender.qiniu.name = qiniu
appender.qiniu.type = Log4j2QiniuAppender
appender.qiniu.workflowName = logdemo1
appender.qiniu.pipelineRepo = logpipe1
appender.qiniu.logdbRepo = logdb1
appender.qiniu.accessKey = ak
appender.qiniu.secretKey = ak

rootLogger.level = debug
rootLogger.appenderRef.qiniu.ref = qiniu
```

基本上，上面的配置就足以让 rootLogger 将相关日志发送到七牛云大数据平台了。

这里还有一步就是把下载到的压缩文件中的所有 jar 都放到 $ELASTIC_SEARCH_HOME/lib 目录下，然后启动 $ELASTIC_SEARCH_HOME/bin/elasticsearch 即可看到效果。

通过七牛云大数据后台查看收集到的日志：
![Pandora ES](http://devtools.qiniu.com/pandora-eslogs.png)

如果您测试中遇到 SecurityManager 相关的错误，请参考：https://github.com/qiniu/qiniu-logging-plugin/issues/15