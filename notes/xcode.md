XCode笔记
========

修改历史：

1. 2018-10-22：初始版本

XCode9的cocos2d正常项目，在升级为XCode10后，有两个抱怨，一个是'Invalid Architechtures‘，另外一个是图标有Alpha Channel。解决方案是，调整Deployment Target和去掉icon的alpha通道。

* [升级Deplyment Target](https://stackoverflow.com/questions/52427687/invalid-architectures-xcode-10)
* [利用imagemagic批量去掉alpha channel](https://stackoverflow.com/questions/46585809/error-itms-90717-invalid-app-store-icon)
