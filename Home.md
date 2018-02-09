Welcome to the lomox wiki!



配置config.ini
=============================

[cfg]

url=http://www.lomox.org

title=https://github.com/caidongyun/lomox|config.ini配置

mainframe=1

maintop=1

childframe=1



url配置启动页面，本地或者服务器，如果没有这个配置，则按照默认的启动本地的一些默认启动页面。

titel 如果有边框，显示caption

mainframe 启动 第一个窗口 是否有边框1为有，0为没

maintop 窗口是否置顶

childframe 子窗口是否有 边框




操作对象
================================================================================


LxDialog 当前窗口对象

LxDialog. 当前窗口操作

LxDialog API控制实例包装库（几百年前的库，终于找到了 by 曹良 超朋） http://pan.baidu.com/s/1qWJXnxM



LomoX全局根对象:

  LomoX.libs

  LomoX.dialogs

  LomoX.file

  LomoX.dir

  LomoX.appPath

  LomoX.args

  LomoX.version

  LomoX.net

  LomoX.res



封装例子
======================
[wiki/js-api](https://github.com/caidongyun/lomox/wiki/js-api)