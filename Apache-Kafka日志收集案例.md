我们选择的的kafka版本是 2.11-1.0.0 ，之所以选择它是因为它使用的是 log4j 1.x 的日志框架。

按照三步原则，我们打开 $KAFKA_HOME/config/log4j.properties 文件，加入如下的配置：

```
log4j.rootLogger = info, qiniu

log4j.appender.qiniu = com.qiniu.log4j.Log4jQiniuAppender

# change by yourself
log4j.appender.qiniu.workflowName = logdemo1
log4j.appender.qiniu.pipelineRepo = logpipe1
log4j.appender.qiniu.logdbRepo = logdb1
log4j.appender.qiniu.accessKey = ak
log4j.appender.qiniu.secretKey = sk

# do not change unless you know what they are !!!
log4j.appender.qiniu.workflowRegion = nb
log4j.appender.qiniu.autoFlushInterval = 5
```

然后我们第二步把下载的jar都放到 $KAFKA_HOME/libs 目录下。

最后启动服务。

