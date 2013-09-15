> 在html中可以嵌入其他文件内容或者base64编码值，可以在资源定位的基础上，给资源加 **?__inline** 参数来标记资源嵌入需求。

```html
<!--源码：
<img title="百度logo" src="images/logo.gif?__inline"/>
编译后-->
<img title="百度logo" src="data:image/gif;base64,R0lGODlhDgGBALMAAGBn6eYxLvvy9PnKyfO...Jzna6853wjKc850nPeoYgAgA7"/>

<!--源码：
<link rel="stylesheet" type="text/css" href="demo.css?__inline">
编译后-->
<style>img { border: 5px solid #ccc; }</style>

<!--源码：
<script type="text/javascript" src="demo.js?__inline"></script>
编译后-->
<script type="text/javascript">console.log('inline file');</script>
```

在html中，还支持通过注释的方式来嵌入其他文本文件内容，比如源码：
```html
<!--inline[demo.html]-->
```
编译后得到：
```html
<!-- this is the content of demo.html -->
<h1>demo.html content</h1>
```