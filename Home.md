> 欢迎来到fis（前端集成解决方案）的世界

## F.I.S简介

* [什么是F.I.S](https://github.com/fis-dev/fis/wiki/什么是F.I.S)

## 快速上手

* [安装](https://github.com/fis-dev/fis/wiki/快速上手) [![NPM version](https://badge.fury.io/js/fis.png)](http://badge.fury.io/js/fis)
    * npm install **-g** fis
* 三条命令，满足你的所有开发需求：
    * [fis install &lt;name&gt;](https://github.com/fis-dev/fis/wiki/快速上手#fis-install-name)
    * [fis release &#91;options&#93;](https://github.com/fis-dev/fis/wiki/快速上手#fis-release-options)
    * [fis server &lt;command&gt; &#91;options&#93;](https://github.com/fis-dev/fis/wiki/快速上手#fis-server-command-options)

## 三种语言能力

* [关于三种语言能力](https://github.com/fis-dev/fis/wiki/三种语言能力)
* 在html中：[定位资源](https://github.com/fis-dev/fis/wiki/在html中定位资源)、[嵌入资源](https://github.com/fis-dev/fis/wiki/在html中嵌入资源)、[声明依赖](https://github.com/fis-dev/fis/wiki/在html中声明依赖)
* 在js中：[定位资源](https://github.com/fis-dev/fis/wiki/在js中定位资源)、[嵌入资源](https://github.com/fis-dev/fis/wiki/在js中嵌入资源)、[声明依赖](https://github.com/fis-dev/fis/wiki/在js中声明依赖)
* 在css中：[定位资源](https://github.com/fis-dev/fis/wiki/在css中定位资源)、[嵌入资源](https://github.com/fis-dev/fis/wiki/在css中嵌入资源)、[声明依赖](https://github.com/fis-dev/fis/wiki/在css中声明依赖)

## 插件系统

* [编译过程运行原理](https://github.com/fis-dev/fis/wiki/运行原理)
* [插件调用机制](https://github.com/fis-dev/fis/wiki/插件调用机制)
* [插件扩展点列表](https://github.com/fis-dev/fis/wiki/插件扩展点列表)

## 配置API

* [零配置](https://github.com/fis-dev/fis/wiki/配置API)
* [使用配置文件](https://github.com/fis-dev/fis/wiki/配置API)
* 系统配置
    * [project.charset](https://github.com/fis-dev/fis/wiki/配置API#projectcharset)
    * [project.md5Length](https://github.com/fis-dev/fis/wiki/配置API#projectmd5length)
    * [project.md5Connector](https://github.com/fis-dev/fis/wiki/配置API#projectmd5connector)
    * [project.include](https://github.com/fis-dev/fis/wiki/配置API#projectinclude)
    * [project.exclude](https://github.com/fis-dev/fis/wiki/配置API#projectexclude)
    * [project.fileType.text](https://github.com/fis-dev/fis/wiki/配置API#projectfiletypetext)
    * [project.fileType.image](https://github.com/fis-dev/fis/wiki/配置API#projectfiletypeimage)
* 插件配置
    * [modules.parser](https://github.com/fis-dev/fis/wiki/配置API#modulesparser)
    * [modules.preprocessor](https://github.com/fis-dev/fis/wiki/配置API#modulespreprocessor)
    * [modules.postprocessor](https://github.com/fis-dev/fis/wiki/配置API#modulespostprocessor)
    * [modules.lint](https://github.com/fis-dev/fis/wiki/配置API#moduleslint)
    * [modules.test](https://github.com/fis-dev/fis/wiki/配置API#modulestest)
    * [modules.optimizer](https://github.com/fis-dev/fis/wiki/配置API#modulesoptimizer)
    * [modules.prepackager](https://github.com/fis-dev/fis/wiki/配置API#modulesprepackager)
    * [modules.packager](https://github.com/fis-dev/fis/wiki/配置API#modulespackager)
    * [modules.spriter](https://github.com/fis-dev/fis/wiki/配置API#modulesspriter)
    * [modules.postpackager](https://github.com/fis-dev/fis/wiki/配置API#modulespostpackager)
    * [settings](https://github.com/fis-dev/fis/wiki/配置API#settings)
* 内置插件运行配置
    * [settings.postprocessor.jswrapper](https://github.com/fis-dev/fis/wiki/%E9%85%8D%E7%BD%AEAPI#settingspostprocessorjswrapper)
    * [settings.optimizer.uglify-js](https://github.com/fis-dev/fis/wiki/%E9%85%8D%E7%BD%AEAPI#settingsoptimizeruglify-js)
    * [settings.optimizer.clean-css](https://github.com/fis-dev/fis/wiki/%E9%85%8D%E7%BD%AEAPI#settingsoptimizerclean-css)
    * [settings.optimizer.png-compressor](https://github.com/fis-dev/fis/wiki/%E9%85%8D%E7%BD%AEAPI#settingsoptimizerpng-compressor)
    * [settings.spriter.csssprites](https://github.com/fis-dev/fis/wiki/%E9%85%8D%E7%BD%AEAPI#settingsspritercsssprites)
* 目录规范与域名配置
    * [roadmap.path](https://github.com/fis-dev/fis/wiki/配置API#roadmappath)
    * [roadmap.ext](https://github.com/fis-dev/fis/wiki/配置API#roadmapext)
    * [roadmap.domain](https://github.com/fis-dev/fis/wiki/配置API#roadmapdomain)
    * [roadmap.domain.image](https://github.com/fis-dev/fis/wiki/配置API#roadmapdomainimage)
* 部署配置
    * [deploy](https://github.com/fis-dev/fis/wiki/配置API#deploy)
* 打包配置
    * [pack](https://github.com/fis-dev/fis/wiki/配置API#pack)

## 高级使用

* [基于map.json的前后端架构设计指导](https://github.com/fis-dev/fis/wiki/基于map.json的前后端架构设计指导)