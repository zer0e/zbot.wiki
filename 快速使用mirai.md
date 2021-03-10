本页面将介绍如何快速使用mirai_console启动一个机器人并启用mirai_api_http插件。  

# before
mirai_console是一个优秀的机器人框架，提供许多QQ Android的api，但是mirai_console的插件开发较为困难，并且需要熟悉源码及其提供的api后，才可进行插件的编写。一般用户或者入门用户无法依靠它插件模块进行开发。  
因此本项目依赖与mirai_console及mirai_api_http进行开发，降低关键字插件及定时插件的开发学习成本。

# start
1.首先我们需要先构建mirai_console，考虑到大部分用户做不到自己构建，有些大佬就自己编写了一键包，用于启动mirai_console并提供其命令行界面。例如[miraiOK](https://github.com/LXY1226/MiraiOK)就是一个简单的一键包。  
2.进入miraiOk的项目页面，将选择合适的版本下载并启动后，会自动在当前文件夹中生成几个文件夹，以便后续使用，因此请将执行文件放到单独文件夹中。  
3.进入[mirai_api_http](https://github.com/project-mirai/mirai-api-http)的项目页面，下载其jar并放在上一步中生成的plugins文件夹中。启动miraiOk以生成配置文件随后关闭。  
4.进入config/MiraiApiHttp文件夹中，修改其setting文件，需要修改的是host为0.0.0.0，端口与authkey随意，并将enableWebsocket改为true。  
5.再次启动miraiOk，在启动的命令行中执行`/login qq password`登录机器人账号。  

至此，你已启动一个机器人并启用了mirai_api_http插件并供zbot使用！
