
Unity3D
=======

History
-------

1. 2018-09-13: 添加unity3D和cocos2d共存的解决方案


Tips
----

### 合并unity3D和cocos2d游戏

某次需要将unity3D游戏和cocos2d游戏包装在一起，按需启动。cocos2d作为主工程，unity3d嵌入进来。手动添加unity3d资源进来，编译倒是顺利，但是运行有若干崩溃。在不熟悉unity3d在ios上启动逻辑情况下，借助google，我认为下面几个设置值得记录：

* [DisplayManager Crash](https://answers.unity.com/questions/1113427/display-manager-null-exception-on-ios-build.html#comment-1114359)
* [Metal Relevant Crash](https://stackoverflow.com/questions/46323219/unity3d-game-crashes-in-xcode-9-ios-11)
