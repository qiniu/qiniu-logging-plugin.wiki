本应用中需要访问远程 HTTP 或 HTTPS 服务，已经向本地的目录下入待重试的日志文件，所以会遇到 SocketPermisson 和 FilePermission 两种权限的问题。
请参考文档： https://github.com/qiniu/qiniu-logging-plugin/issues/15 进行设置。