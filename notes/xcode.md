XCode笔记
========

修改历史：

1. 2018-10-22：初始版本
2. 2018-11-10：Unsupported Architechtures
3. 2019-01-15: Memory Profile

Instruments
-----------

* Memory Instrument
  * [Ref1](https://medium.com/@jayantjaiswal/profiling-your-ios-app-in-xcode-9df65e1f7277) and [Ref2](https://medium.com/@kazmiekr/what-every-ios-developer-should-be-doing-with-instruments-d1661eeaf64f)

FAQ
---

XCode9的cocos2d正常项目，在升级为XCode10后，有两个抱怨，一个是'Invalid Architechtures‘，另外一个是图标有Alpha Channel。解决方案是，调整Deployment Target和去掉icon的alpha通道。

* [升级Deplyment Target](https://stackoverflow.com/questions/52427687/invalid-architectures-xcode-10)
* [利用imagemagic批量去掉alpha channel](https://stackoverflow.com/questions/46585809/error-itms-90717-invalid-app-store-icon)

引入第三方库如果碰到抱怨Unsupported Architechtures错误，可以尝试在编译阶段去掉不用的架构指令，可以静态删除

* [编译删除](http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/)
* 静态删除
  ```bash
  #!/bin/bash
  for i in `find ./SDK -name "*.framework"`
  do
    echo $i
    export name1=${i##*/}
    export name=${name1%.framework}

    export fw=$i/Versions/A/$name

    echo process $fw
    lipo -info $fw
    lipo -remove i386 $fw -o $fw
    lipo -remove x86_64 $fw -o $fw
    echo after ...
    lipo -info $fw
  done
  ```
