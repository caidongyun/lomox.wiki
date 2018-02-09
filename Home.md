Welcome to the lomox wiki!



配置config.ini
=============================
[cfg] url=http://www.baidu.com //如果指定url则从url启动，如果没有启动则默认在自己resources 目录下面找 main.lx打包资源 或index.html 或者 main.html

title=https://github.com/caidongyun/lomox|config.ini \r\n

mainframe=1 //主窗口是否要带非客户区系统窗口边框，1为需要 0 为不需要，0是给异形窗口使用

maintop=1 //主窗口是否置顶

childframe=1 //子窗口是否要带非客户区系统窗口边框，1为需要 0 为不需要，0是给异形窗口使用

dialogsrelation=0 //父子窗口关系，1为需要 0 为不需要，1是主窗口最小化 子窗口也最小化

systemtray=1 //是否显示系统托盘 1为需要 0 为不需要

trayicon=lomox.ico //系统托盘 图标，程序目录下

showloadinggif=1 //加载动画 1为需要 0 为不需要

loadinggifwidth=60 loadinggifheight=60 //动画大小

[maindialog] hrefincurrent=0 //主窗体 href链接是否在当前打开 0为否，href在新子窗口打开

[childdialog] hrefincurrent=1 //子窗口 href链接是否在当前打开 0为否，href在新子窗口打开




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

配套工具
========================
[工具相关](https://github.com/caidongyun/lomox/tree/master/tool)
[资源打包工具](https://github.com/caidongyun/lomox/tree/master/tool/Resources)
