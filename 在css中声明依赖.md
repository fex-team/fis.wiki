> fis支持识别css文件 **注释中的@require字段** 标记的依赖关系，这些分析处理对 **html的style标签内容** 同样有效。

```css
/**
 * demo.css
 * @require reset.css
 */
```

经过编译之后，查看产出的 **map.json** 文件，可以看到：

```json
{
    "res" : {
        ...
        "demo.css" : {
            "uri" : "/static/css/demo_7defa41.css",
            "type" : "css",
            "deps" : [ "reset.css" ]
        },
        ...
    },
    "pkg" : {}
}
```