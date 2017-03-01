http://www.cnblogs.com/yyhh/p/5140852.html
1. Fiddler 抓包简介

Fiddler是通过改写HTTP代理，让数据从它那通过，来监控并且截取到数据。当然Fiddler很屌，在打开它的那一瞬间，它就已经设置好了浏览器的代理了。当你关闭的时候，它又帮你把代理还原了。所以chrome使用代理插件时，会屏蔽了fiddler的代理，因此无法监听到请求了。
