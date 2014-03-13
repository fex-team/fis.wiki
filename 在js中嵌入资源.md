> 在js中，使用编译函数 **__inline()** 来提供内容嵌入能力。可以利用这个函数嵌入图片的base64编码、嵌入其他js或者前端模板文件的编译内容， **这些处理对html中script标签里的内容同样有效**。

* 在js中嵌入js文件

    * 源码：

        ```javascript
        __inline('demo.js');
        ```

    * 编译后

        ```javascript
        console.log('demo.js content');
        ```

* 在js中嵌入图片base64

    * 源码：

        ```javascript
        var img = __inline('images/logo.gif');
        ```

    * 编译后：

        ```javascript
        var img = 'data:image/gif;base64,R0lGODlhDgGBALMAAGBn6eYxLvvy9PnKyfO...Jzna6853wjKc850nPeoYgAgA7';
        ```

* 在js中嵌入其他文本文件

    * 源码：

        ```javascript
        var css = __inline('a.css');
        ```

    * 编译后：

        ```javascript
        var css = "body \n{    color: red;\n}";
        ```
