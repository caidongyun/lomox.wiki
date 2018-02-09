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

/*!
	LxExt.Dialog
	对话框类
*/
LxExt.Dialog = function(){};
LxExt.Dialog.canDragBorder=false;//窗体边框是否可以拖拽

//设置窗口初始大小
LxExt.Dialog.initWndWH = function(width,height){
	LxDialog.setDialogWH(width,height);
	LxDialog.width = width;
	LxDialog.height = height;
};
//设置边框是否可以拖动
LxExt.Dialog.setBorderDrag= function( drag ){
	if(drag!=undefined){
		LxExt.Dialog.canDragBorder=drag;
	}
	return LxExt.Dialog.canDragBorder;
};
//标题栏的的可拖着区域
//obj设置拖动区域的对象
LxExt.Dialog.dragRegion = function( obj ){
	//解决LxDialog.move();的Bug，替换LxDialog.move();
	function Point( x,y){
		this.x=x;
		this.y=y;
	}
	var oldPoint=new Point(0,0);
	var currPoint=new Point(0,0);
	var topleftPoint=new Point(0,0);
	var canMoveWindow=false;
	function getWindowPos(){
		topleftPoint.x=LxDialog.getTopLeftX();
		topleftPoint.y=LxDialog.getTopLeftY();
	}
	obj.bind("mousedown",function(e){
		oldPoint.x=e.pageX;
		oldPoint.y=e.pageY;
		getWindowPos();
		canMoveWindow=true;
		if(window.captureEvents){
			window.captureEvents(Event.MOUSEMOVE|Event.MOUSEUP);  
		}
		else{ 
			obj.setCapture(); 
		}
	});
	$(document).bind("mousemove",function(e){
		if(canMoveWindow){
			currPoint.x=e.pageX;
			currPoint.y=e.pageY;
			LxDialog.move( topleftPoint.x+currPoint.x-oldPoint.x, topleftPoint.y+currPoint.y-oldPoint.y);
			getWindowPos();
		}
	})
	$(document).bind("mouseup",function(){
		canMoveWindow=false;
		if(window.captureEvents)window.releaseEvents(Event.MOUSEMOVE|Event.MOUSEUP);  
		else obj.releaseCapture();  
	});
};

//移动窗口至x,y坐标处
LxExt.Dialog.moveWnd = function(x,y){
	LxDialog.move(x,y);
};

//最大化窗口
LxExt.Dialog.showMaximized = function(){
	LxDialog.showMaximized();
};

//最小化窗口
LxExt.Dialog.showMinimized = function(){
	LxDialog.showMinimized();
};

//关闭当前窗口
LxExt.Dialog.closeWnd = function(){
	LxDialog.close();
};

//显示窗口
LxExt.Dialog.showNormal = function(){
	LxDialog.showNormal();
};

//当前窗口是否最小化
LxExt.Dialog.isMinimized = function(){
	return LxDialog.isMinimized();
};

//当前窗口是否最大化
LxExt.Dialog.isMaximized = function(){
	return LxDialog.isMaximized();
};

//当前窗口是否全屏
LxExt.Dialog.isMaximized = function(){
	return LxDialog.isMaximized();
};

//取得当前窗口限制的最小宽度
LxExt.Dialog.getMinWidth = function(){
	return LxDialog.minimumWidth();
};

//取得当前窗口限制的最大宽度
LxExt.Dialog.getMaxWidth = function(){
	return LxDialog.maximumWidth();
};

//取得当前窗口限制的最小高度
LxExt.Dialog.getMinHeight = function(){
	return LxDialog.minimumHeight();
};

//取得当前窗口限制的最大高度
LxExt.Dialog.getMaxHeight = function(){
	return LxDialog.maximumHeight();
};

//限制当前窗口最小宽度和最小高度
LxExt.Dialog.setMinimumSize = function(w,h){
	LxDialog.setMinimumSize(w,h);
};

//限制当前窗口最大宽度和最大高度
LxExt.Dialog.setMaximumSize = function(w,h){
	LxDialog.setMaximumSize(w,h);
};

//限制当前窗口最小宽度
LxExt.Dialog.setMinimumWidth = function(w){
	LxDialog.setMinimumWidth(w);
};

//限制当前窗口最小高度
LxExt.Dialog.setMinimumHeight= function(h){
	LxDialog.setMinimumWidth(h);
};

//限制当前窗口最大宽度和最大高度
LxExt.Dialog.setMaximumSize = function(h){
	LxDialog.setMaximumSize(w,h);
};

//限制当前窗口最大宽度
LxExt.Dialog.setMaximumWidth = function(w){
	LxDialog.setMaximumWidth(w);
};

//限制当前窗口最大高度
LxExt.Dialog.setMaximumHeight = function(h){
	LxDialog.setMaximumHeight(h);
};

//屏幕宽
LxExt.Dialog.getScreenWidth = function(){
	return window.screen.width;
};

//屏幕高
LxExt.Dialog.getScreenHeight = function(){
	return window.screen.height;
};

//窗口屏幕居中
LxExt.Dialog.centerWnd = function(){
	LxExt.Dialog.moveWnd((LxExt.Dialog.getScreenWidth - LxExt.Dialog.width)/2,(LxExt.Dialog.getScreenHeight - LxExt.Dialog.height)/2);
};

//显示窗口
LxExt.Dialog.showWnd = function(){
	LxDialog.show();
};

//隐藏窗口
LxExt.Dialog.hideWnd = function(){
	//
};

//重新加载UI资源
LxExt.Dialog.Reload = function(){
	LxDialog.reload();
};
//默认浏览器打开网址
LxExt.Dialog.openURL = function(addr){
	LxDialog.openUrl(addr);
};
//启动程序
LxExt.Dialog.exec = function(exeName){
	LxDialog.openUrl(exeName);
};

LxExt.Dialog.updateClientSize = function( objClient,offset ){
	objClient.height( document.documentElement.clientHeight - objClient.position().top - offset );
} 

/*
 功能:默认对最外层Div实现边框拖拽功能
  param:obj  		添加拖拽功能的对象
  pargm:int size	拖动感应区域 默认5 px;
*/
LxExt.Dialog.borderDrag=function(objBody,obj,size){
	var size= typeof(size)=="undefined"?10:size;
	var canMoveWindow =false;
	function Point(x,y){
		this.x=x;
		this.y=y;
	}
	function isMouseInBorder( obj,point ){
		var offset=obj.offset();
		if(point.x<=offset.left+size && point.y<=offset.top+size ){
				//左上角
				return true;
			}else if(point.x>=offset.left && point.x>offset.left+size && point.x<= obj.outerWidth(true)+offset.left-size && point.y<=offset.top+size){
				//上边
				return true;
			}else if(point.x>=offset.left && point.x>obj.outerWidth(true)+offset.left-size && point.x<= obj.outerWidth(true)+offset.left && point.y<=offset.top+size ){
				//右上角
				return true;
			}else if(point.x>obj.outerWidth(true)+offset.left-size && point.x<= obj.outerWidth(true)+offset.left && point.y>offset.top+size && point.y<= obj.outerHeight(true)+offset.top - size ){
				//右边
				return true;
			}else if(point.x>obj.outerWidth(true)+offset.left-size && point.x<= obj.outerWidth(true)+offset.left && point.y>obj.outerHeight(true)+offset.top-size && point.y<= obj.outerHeight(true)+offset.top ){
				//右下角
				return true;
			}else if( point.x>offset.left+size && point.x<= obj.outerWidth(true)+offset.left-size && point.y>obj.outerHeight(true)+offset.top-size && point.y<= obj.outerHeight(true)+offset.top ){
				//下角
				return true;
			}else if(point.x>=offset.left && point.x<=offset.left+size && point.y>obj.outerHeight(true)+offset.top-size && point.y<= obj.outerHeight(true)+offset.top ){
				//左下角
				return true;
			}else if(point.x>=offset.left && point.x<=offset.left+size && point.y>offset.top+size && point.y<= obj.outerHeight(true)+offset.top ){
				return true;
			}
			return false;
	}
	var oldPoint;
	var pointFlag=-1;
	var windowWidth=0;
	var windowHeight=0;
	//绑定边框拖动的事件
	if(obj){
		//鼠标按下
		obj.bind("mousedown",function(e){
			if(LxExt.Dialog.canDragBorder){
				
				oldPoint=new Point( e.pageX,e.pageY);
				canMoveWindow = isMouseInBorder( obj,oldPoint );
				windowWidth=document.documentElement.clientWidth;
				windowHeight=document.documentElement.clientHeight;				
			}
			if(window.captureEvents){
				window.captureEvents(Event.MOUSEMOVE|Event.MOUSEUP);  
			}
			else{ 
				obj.setCapture(); 
			}
		});
		//鼠标移动
		$(document).bind("mousemove",function(e){
			//如果启动边框拖动，改变窗体大小
			if(LxExt.Dialog.canDragBorder){
				//获取当前窗体坐标
				var newPoint=new Point( e.pageX,e.pageY);
				var offset = obj.offset();
				
				//设置鼠标在对应区域中的样式
				//判断鼠标位置
				if(!canMoveWindow){
					if(newPoint.x<=offset.left+size && newPoint.y<=offset.top+size ){
						//左上角
						pointFlag=0;
						obj.css("cursor","nw-resize");
					}else if(newPoint.x>=offset.left && newPoint.x>offset.left+size && newPoint.x<= obj.outerWidth(true)+offset.left-size && newPoint.y<=offset.top+size){
						//上边
						pointFlag=1;
						obj.css("cursor","n-resize");
					}else if(newPoint.x>=offset.left && newPoint.x>obj.outerWidth(true)+offset.left-size && newPoint.x<= obj.outerWidth(true)+offset.left && newPoint.y<=offset.top+size ){
						//右上角
						pointFlag=2;
						obj.css("cursor","ne-resize");
					}else if(newPoint.x>obj.outerWidth(true)+offset.left-size && newPoint.x<= obj.outerWidth(true)+offset.left && newPoint.y>offset.top+size && newPoint.y<= obj.outerHeight(true)+offset.top - size ){
						//右边
						pointFlag=3;
						obj.css("cursor","e-resize");
					}else if(newPoint.x>obj.outerWidth(true)+offset.left-size && newPoint.x<= obj.outerWidth(true)+offset.left && newPoint.y>obj.outerHeight(true)+offset.top-size && newPoint.y<= obj.outerHeight(true)+offset.top ){
						//右下角
						pointFlag=4;
						obj.css("cursor","se-resize");
					}else if( newPoint.x>offset.left+size && newPoint.x<= obj.outerWidth(true)+offset.left-size && newPoint.y>obj.outerHeight(true)+offset.top-size && newPoint.y<= obj.outerHeight(true)+offset.top ){
						//下角
						pointFlag=5;
						obj.css("cursor","s-resize");
					}else if(newPoint.x>=offset.left && newPoint.x<=offset.left+size && newPoint.y>obj.outerHeight(true)+offset.top-size && newPoint.y<= obj.outerHeight(true)+offset.top ){
						//左下角
						pointFlag=6;
						obj.css("cursor","sw-resize");
					}else if(newPoint.x>=offset.left && newPoint.x<=offset.left+size && newPoint.y>offset.top+size && newPoint.y<= obj.outerHeight(true)+offset.top ){
						//左边
						pointFlag=7;
						obj.css("cursor","w-resize");
					}
					else{
						//恢复默认
						obj.css("cursor","default");
					}
				}
				//1.左上角，右下角图标
				

				//调整窗体大小
				if(canMoveWindow){
					//获取当前窗体大小
					switch(pointFlag){
						case 0:
						//左上角
							//设置TopLeft位置到当前
							var offsetX=newPoint.x - oldPoint.x;
							var offsetY=newPoint.y - oldPoint.y;
							windowWidth=windowWidth- offsetX;
							windowHeight=windowHeight - offsetY;
							LxExt.Dialog.initWndWH(windowWidth ,windowHeight );
							LxDialog.move(LxDialog.getTopLeftX()+offsetX,LxDialog.getTopLeftY()+offsetY);
							break;
						case 1:
						//上边
							var offsetX=newPoint.x - oldPoint.x;
							var offsetY=newPoint.y - oldPoint.y;
							windowHeight=windowHeight - offsetY;
							LxExt.Dialog.initWndWH(windowWidth ,windowHeight );
							LxDialog.move(LxDialog.getTopLeftX(),LxDialog.getTopLeftY()+offsetY);
							break;
						case 2:
						//右上角
							var offsetX=newPoint.x - oldPoint.x;
							var offsetY=newPoint.y - oldPoint.y;
							windowHeight=windowHeight - offsetY;
							LxExt.Dialog.initWndWH(windowWidth + offsetX ,windowHeight );
							LxDialog.move(LxDialog.getTopLeftX(),LxDialog.getTopLeftY()+offsetY);
							break;
						case 3:
						//右边
							LxExt.Dialog.initWndWH(windowWidth+ (newPoint.x - oldPoint.x) ,windowHeight );
							break;
						case 4:
						//右下角
							LxExt.Dialog.initWndWH(windowWidth+ (newPoint.x - oldPoint.x) ,windowHeight+ (newPoint.y - oldPoint.y) );
							break;
						case 5:
						//下边
							LxExt.Dialog.initWndWH(windowWidth,windowHeight+ (newPoint.y - oldPoint.y) );
							break;
						case 6:
						//左下角
							var offsetX=newPoint.x - oldPoint.x;
							var offsetY=newPoint.y - oldPoint.y;
							windowWidth=windowWidth- offsetX;
							LxExt.Dialog.initWndWH(windowWidth ,windowHeight+offsetY );
							LxDialog.move(LxDialog.getTopLeftX()+offsetX,LxDialog.getTopLeftY());
							break;
						case 7:
						//左边
							var offsetX=newPoint.x - oldPoint.x;
							var offsetY=newPoint.y - oldPoint.y;
							windowWidth=windowWidth- offsetX;
							LxExt.Dialog.initWndWH(windowWidth ,windowHeight );
							LxDialog.move(LxDialog.getTopLeftX()+offsetX,LxDialog.getTopLeftY());
							break;
						case -1:
							break;
					}
					LxExt.Dialog.updateClientSize( objBody,12 );
				}
				
			}
		});
		//鼠标抬起
		$(document).bind("mouseup",function(){
			if(LxExt.Dialog.canDragBorder){
				canMoveWindow=false;
				obj.css("cursor","default");
				pointFlag=-1;
			}
			if(window.captureEvents){
				window.releaseEvents(Event.MOUSEMOVE|Event.MOUSEUP); 
			}else{ 
				obj.releaseCapture();
			} 		
		});
		
	}
};