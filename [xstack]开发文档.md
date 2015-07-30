我们在访问xstack项目时，
http请求->router->加载server->加载view->输出浏览器。

##router模块

#####    router模块作为xstack核心路由配置，帮助开发者快速进行相关路由配置和定义，我们需要认识它。我们没有把router作为插件形式放在项目之中，是为了方便开发者可以随意扩展和延伸。
#####    router模块可以方便开发者通过域名快速定位server文件和模板文件，或者通过模板文件快速定位域名和server文件，


1. 定义路由：

      > 文件路径：/app/**router**/routerConf

1. 路由配置参数：

      > path  ：/^\/$/gi                 //必填，访问url配置 ：域名path，不包括参数

      > server：'product/home/home'      //选填，后端server文件

      > view  ：'pc/home/page/home/home' //选填，前端模板文件
    
    
      