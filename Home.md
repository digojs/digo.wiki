文档目录
--------------------------------------------------------
### 指南
- [入门指南](入门指南)
- [任务系统](任务系统)
    - [定义任务](任务系统#定义任务)
    - [使用其它语言编写任务](任务系统#使用其它语言编写任务)
    - [从命令行传递参数](任务系统#从命令行传递参数)
    - [调试任务文件](任务系统#调试任务文件)
- [处理文件](处理文件)
    - [通配符](处理文件#通配符)
    - [删除文件](处理文件#删除文件)
    - [增量生成(文件监听)](处理文件#增量生成文件监听)
    - [全局忽略文件](处理文件#全局忽略文件)
    - [源映射(Source Map)](处理文件#源映射source-map)
- [执行命令](执行命令)
- [生成日志](生成日志)
- [异步流程控制](异步流程控制)
- [编写插件](编写插件)
    - [插件规范](编写插件#插件规范)
    - [共享你的插件](编写插件#共享你的插件)

### 实战教程
- [如何：使用 digo 构建 Web 前端项目](如何：使用 digo 构建 Web 前端项目)
- [如何：使用 digo 构建 Node + TypeScript 项目](如何：使用 digo 构建 Node + TypeScript 项目)
- [如何：使用 digo 实现服务器自动部署](如何：使用 digo 实现服务器自动部署)
- [如何：通过 API 执行 digo](如何：通过 API 执行 digo)
- [如何：只生成当前目录下的文件](如何：只生成当前目录下的文件)

### 参考手册
- [API 文档](http://digojs.github.io/api)
    - [`digo.src(...patterns)`](https://digojs.github.io/api/globals.html#src)
    - [`digo.exec(command, options?, callback?)`](https://digojs.github.io/api/globals.html#exec)
    - [`digo.config(configs)`](https://digojs.github.io/api/globals.html#config)
    - [`digo.watch(patterns?, task)`](https://digojs.github.io/api/globals.html#watch)
    - [`digo.then(callback)`](https://digojs.github.io/api/globals.html#then)
    - [`digo.FileList`](https://digojs.github.io/api/classes/filelist.html)
    - [`digo.File`](https://digojs.github.io/api/classes/file.html)
- [命令行 & 配置选项](命令行选项)

### 其它
- [digo vs gulp](digo vs gulp)
- [digo vs webpack](digo vs webpack)
- [常见问题](常见问题)
- [更新历史](更新历史)
