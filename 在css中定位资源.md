> fis编译工具会识别css文件或 **html的style标签内容** 中 **url(path)** 以及 **src=path** 字段，并将其替换成对应资源的编译后url路径

* 源码：

    ```css
    @import url('demo.css');
    ```

* 编译后

    ```css
    @import url('/demo_7defa41.css');
    ```

* 源码：

    ```css
    .style {
        background: url('images/body-bg.png');
    }
    ```

* 编译后

    ```css
    .style {
        background: url('/images/body-bg_1b8c3e0.png');
    }
    ```

* 源码：

    ```css
    .style {
        _filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(src='images/body-bg.png');
    }
    ```

* 编译后

    ```css
    .style {
        _filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(src='/images/body-bg_1b8c3e0.png');
    }
    ```

**资源定位结果可以被fis的配置文件控制**，比如添加配置，调整文件发布路径：

```javascript
fis.config.merge({
    roadmap : {
        path : [
            {
                //所有的css文件
                reg : '**.css',
                //发布到/static/css/xxx目录下
                release : '/static/css$&'
            },
            {
                //所有image目录下的.png，.gif文件
                reg : /^\/images\/(.*\.(?:png|gif))/i,
                //发布到/static/pic/xxx目录下
                release : '/static/pic/$1'
            }
        ]
    }
});
```

再次编译得到：

* 源码：

    ```css
    @import url('demo.css');
    ```

* 编译后

    ```css
    @import url('/static/css/demo_7defa41.css');
    ```

* 源码：

    ```css
    .style {
        background: url('images/body-bg.png');
        background: url('/static/pic/body-bg_1b8c3e0.png');
    }
    ```

* 编译后

    ```css
    .style {
        background: url('/static/pic/body-bg_1b8c3e0.png');
    }
    ```

* 源码：

    ```css
    .style {
        _filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(src='images/body-bg.png');
    }
    ```

* 编译后

    ```css
    .style {
        _filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(src='/static/pic/body-bg_1b8c3e0.png');
    }
    ```