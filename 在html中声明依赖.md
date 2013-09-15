> 用户可以在html的注释中声明依赖关系，这些依赖关系最终会被记录到fis编译产出的 **map.json** 文件中。

在项目的index.html里使用注释声明依赖关系：
```html
<!--
    @require demo.js
    @require "demo.css"
-->
```

由于默认情况下，只有js和css文件可以被录入map.json表中，如果想将html文件加入表中，需要添加配置声明html文件为模块化文件，例如：

```javascript
//fis-conf.js
fis.config.merge({
    roadmap : {
        path : [
            {
                //所有的html文件
                reg : '**.html',
                //都是组件化文件
                isMod : true
            }
        ]
    }
});
```

执行 fis release --dest ./output --md5 命令对项目进行编译，查看output目录下的map.json文件，则可看到：
```json
{
    "res" : {
        "demo.css" : {
            "uri" : "/static/css/demo_7defa41.css",
            "type" : "css"
        },
        "demo.js" : {
            "uri" : "/static/js/demo_33c5143.js",
            "type" : "js",
            "deps" : [ "demo.css" ]
        },
        "index.html" : {
            "uri" : "/index.html",
            "type" : "html",
            "deps" : [ "demo.js", "demo.css" ]
        }
    },
    "pkg" : {}
}
```