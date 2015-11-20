
# yt.co web前端工程化

## 前后端分离

* 将java工程内的前端部分独立出来维护；
* UI层使用对前端友好的技术实现；
* 前端维护模板(.vm)，保持前后端模板统一；
  * 模板本身没有逻辑处理指令，提高了维护的简易性，毕竟前端开发人员更了解html标签；
  * 模板本身和编程语言无关，提高了可复用性；
  * 职责明确：前端开发直接负责模板编写和维护（GIT版本控制，可追溯）
  * 解放后端开发人员：让不喜欢套页面的JAVA开发人员远离页面维护；
* 标准的数据接口定义，便于测试；
* UI层和业务逻辑层解耦后，可以有标准的前后端并行开发方案；
* 前端mock数据进行渲染；
* 其他


## 前端工程化

* 前端自己的静态服务（在node.js上启动一个前端集成开发环境，mock数据服务；一个集成的前端开发开发环境；
* 工程内合并、压缩、打包、测试、上传、发布（gulp
     

## javascript模块化

* Browserify (支持在浏览器端跑node模块，CMD模块标准、Babel支持es6
* 不强制使用任何框架
* 不允许使用除Backbone之外的任何MVC框架
* 已内置的第三方库
	* jQuery
	* [Backbone](https://github.com/jashkenas/backbone) + [Marionette](http://marionettejs.com/) x
  	* [React](https://facebook.github.io/react/docs/getting-started.html) x
  	* [Modernizr](https://modernizr.com/) x
	* [html5shiv](https://github.com/afarkas/html5shiv) x

## css模块化

已经内置了sass编译，基本实现所有的常用CSS代码块，会根本上改变写CSS的习惯。
原则上每个大的垂直模块一个独立的SCSS，其内部可以按功能分为多个partial（文件名以`_`开头，可以用`@import`引入）。

## 测试（TODO）

* [karma](https://github.com/karma-runner/karma)
* 单元测试与覆盖率测试
* 解决功能迭代，导致未知bug

## 发布

* 自动化与回滚

## 扩展

* 新技术的引入
* 学习

## 其他
* [我们为什么要做前后端分离](http://www.atatech.org/articles/15525)
* [Web 研发模式演变](https://github.com/lifesinger/lifesinger.github.io/issues/184)
* [也谈基于NodeJS的全栈式开发（基于NodeJS的前端后端分离）](http://www.atatech.org/article/detail/14887/786)