> 在html中可以嵌入其他文件内容或者base64编码值，可以在资源定位的基础上，给资源加 **?__inline** 参数来标记资源嵌入需求。

* 源码：
    ```html
    <img title="百度logo" src="images/logo.gif?__inline"/>
    ```

    编译后

    ```html
    <img title="百度logo" src="data:image/gif;base64,R0lGODlhDgGBALMAAGBn6eYxLvvy9PnKyfO...Jzna6853wjKc850nPeoYgAgA7"/>
    ```

* 源码：
    ```html
    <link rel="stylesheet" type="text/css" href="demo.css?__inline">
    ```
    
    编译后

    ```html
    <style>img { border: 5px solid #ccc; }</style>
    ```

* 源码：
    ```html
    <script type="text/javascript" src="demo.js?__inline"></script>
    ```
    
    编译后

    ```html
    <script type="text/javascript">console.log('inline file');</script>
    ```

* 源码（推荐使用）：
    ```html
    <link rel="import" href="demo.html?__inline">
    ```
    
    编译后

    ```html
    <!-- this is the content of demo.html -->
    <h1>demo.html content</h1>
    ```

* 源码（功能同&lt;link ref="import" href="xxx?__inline"&gt;语法，此语法为旧语法，``不推荐使用``。）：
    ```html
    <!--inline[demo.html]-->
    ```
    
    编译后

    ```html
    <!-- this is the content of demo.html -->
    <h1>demo.html content</h1>
    ```