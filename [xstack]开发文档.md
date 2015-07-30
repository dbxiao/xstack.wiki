我们在访问xstack项目时，
http请求->router->加载server->加载view->输出浏览器。

##router
####router作为xstack核心路由配置，帮助开发者快速进行相关路由配置和定义，我们需要认识它。我们没有把router作为插件形式放在项目之中，是为了方便开发者可以随意扩展和延伸。同时也方便开发者

1. 定义路由：

      > 文件路径：/app/**router**/routerConf

1. 路由配置参数：

      path：
      