> fis支持识别js文件中的 **require函数**，或者 **注释中的@require字段** 标记的依赖关系，这些分析处理对 **html的script标签内容** 同样有效。

```javascript
//demo.js
/**
 * @require demo.css
 * @require list.js
 */
var $ = require('jquery');
```

经过编译之后，查看产出的 **map.json** 文件，可以看到：

```json
{
    "res" : {
        ...
        "demo.js" : {
            "uri" : "/static/js/demo_33c5143.js",
            "type" : "js",
            "deps" : [ "demo.css", "list.js", "jquery" ]
        },
        ...
    },
    "pkg" : {}
}
```