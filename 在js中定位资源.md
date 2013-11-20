> js语言中，可以使用编译函数 **__uri(path)** 来定位资源，fis分析js文件或 **html中的script标签内内容** 时会替换该函数所指向文件的线上url路径。

* 源码:

    ```javascript
    var img = __uri('images/logo.gif');
    ```

* 编译后

    ```javascript
    var img = '/images/logo_74e5229.gif';
    ```

* 源码:

    ```javascript
    var css = __uri('demo.css');
    ```

* 编译后

    ```javascript
    var css = '/demo_7defa41.css';
    ```

* 源码:

    ```javascript
    var js = __uri('demo.js');
    ```

* 编译后

    ```javascript
    var js = '/demo_33c5143.js';
    ```

**资源定位结果可以被fis的配置文件控制**，比如添加配置，调整文件发布路径：

```javascript
fis.config.merge({
    roadmap : {
        path : [
            {
                //所有的js文件
                reg : '**.js',
                //发布到/static/js/xxx目录下
                release : '/static/js$&'
            },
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

* 源码:

    ```javascript
    var img = __uri('images/logo.gif');
    ```

* 编译后

    ```javascript
    var img = '/static/pic/logo_74e5229.gif';
    ```

* 源码:

    ```javascript
    var css = __uri('demo.css');
    ```

* 编译后

    ```javascript
    var css = '/static/css/demo_7defa41.css';
    ```

* 源码:

    ```javascript
    var js = __uri('demo.js');
    ```

* 编译后

    ```javascript
    var js = '/static/js/demo_33c5143.js';
    ```