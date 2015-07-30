我们在访问xstack项目时，
http请求->router->加载server->加载view->输出浏览器。

##router
      router作为xstack核心路由配置，帮助开发者快速进行相关路由配置和定义，我们必须掌握它。

1. 定义路由：

      > 文件路径：/app/**router**/routerConf

1. 路由配置：

      >{
      >      'path' : /^\/$/gi`
      >      'view' : 'pc/home/page/index/index'`
      >}
      