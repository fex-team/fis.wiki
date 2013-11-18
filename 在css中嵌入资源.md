> 与html类似，凡是命中了资源定位能力的编译标记， **除了src="xxx"之外**，都可以通过添加 ``?__inline`` 编译标记都可以把文件内容嵌入进来。src="xxx"被用在ie浏览器支持的filter内，该属性不支持base64字符串，因此未做处理。

* 在css文件中嵌入其他css文件

    * 源码：

        ```css
        @import url('demo.css?__inline');
        ```

    * 编译后

        ```css
        img { border: 5px solid #ccc; };
        ```

* 在css中嵌入图片的base64

    * 源码：

        ```css
        .style {
            background: url('images/logo.gif?__inline');
        }
        ```

    * 编译后

        ```css
        .style {
            background: url('data:image/gif;base64,R0lGODlhDgGBALMAAGBn6eYxLvvy9PnKyfO...Jzna6853wjKc850nPeoYgAgA7);
        }
        ```