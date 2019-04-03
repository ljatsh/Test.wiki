
cocos2dx笔记
===========

修改历史：

1. 2018-12-05：初始版本(iphonex适配问题)
2. 2019-03-26: UserDefault问题
3. 2019-04-03: Android刘海

iphonex适配
----------

如果采取全屏适配方案，iphonex的顶部刘海会覆盖某些关键UI。cocos2dx 3.17版本为了适配iphonex的[安全区](https://raw.githubusercontent.com/cocos2d/cocos2d-x-docs/master/en/installation/iOS-img/iPhoneXSafeArea.png)而提供了接口Director::getSafeAreaRect。全屏UI的大小是能在安全区内适配，另外提供全屏背景图，使其能够充满全屏。

```lua
  local visible_size = cc.Director:getInstance():getVisibleSize()
  local safe_area = cc.Director:getInstance():getSafeAreaRect()

  if (visible_size.height - safe_area.height) < 10 then
    -- 全屏幕居中
    self:makeFullScreen()
    self:center()
  else
    -- 调整为安全区大小
    self:setSize(safe_area.width, safe_area.height)
    self:setPosition(safe_area.x, safe_area.y)
  end
```

UserDefault
-----------

Mac平台和ios平台中，UserDefault的设置不再是以文件形式，而是以[NSUserDefaults](https://developer.apple.com/documentation/foundation/nsuserdefaults)形式存储。其对应的实体文件在~/Library/Preferences/{bundle identifier}.plist, 貌似直接删除这文件并不能生效，通过defaults delete {bundle identifier}可以完全删除，通过defaults read {bundle identifer}可以读取内容。

Reference
---------

* >[国内手机刘海识别](https://blog.csdn.net/DJY1992/article/details/80688802)

### Fonts
* >[ComputerFont](https://en.wikipedia.org/wiki/Computer_font#BITMAP)
* >[FreeType](https://github.com/rougier/freetype-py)
* >[FontForge](http://fontforge.github.io/en-US/)
* >[BMFont Generator](http://www.angelcode.com/products/bmfont/)

### TODO
* >[CameraComponent](http://www.cocos2d-x.org/docs/creator/manual/en/render/camera.html)
* >[HTML5 Canvas](http://www.w3school.com.cn/tags/html_ref_canvas.asp)
* >[?](http://2youyou2.com/2017/01/20/choochoo/)
* >[GraphicsComponent](http://www.cocos2d-x.org/docs/creator/manual/en/render/graphics/)

### Game Resources
* >[GameDev](https://www.gamedev.net/)