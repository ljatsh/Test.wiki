vscode
======

History
-------

1. 2019-03-18: initial version

csharp support
--------------

代码编辑插件支持采用插件[Roslyn](https://github.com/dotnet/roslyn)和[OminiSharp](https://www.omnisharp.net/)

FAQ
---

* Q:老版本的OminiSharp经常罢工导致Symbol跳转不能工作
  A:具体的原因没有深入去了解。后来的解决方案是手动升级vscode到最新版本，再升级OminiSharp。最新版本的插件可能并不兼容老版本的vscode

TODO
----

* Q:我的workspace里面有多个csproject，想要过滤某些项目，参考官网的介绍并不能达到目的

Reference
---------

* > [[vscode|https://code.visualstudio.com/docs]]
* > [[vscode-csharp|https://code.visualstudio.com/docs/languages/csharp]]