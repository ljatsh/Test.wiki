
### 修改历史 ###
1. 2018-06-05 初始记录

昨日开始接触[[gollum|https://github.com/gollum/gollum]]，打算把gollum作为PKM，主要缘由是内置在GitHub里面，资料天然存储在Git中，不用担心备份问题。

### 安装 ###

初始没有参考官方文档，参考GitLab上的提示直接安装`gem install gollum`，碰到了很多问题，然后根据具体的报错信息搜索相关解决方案，越陷越深，一度想放弃。后来突然醒悟，这么流行的安装包，上手不应该这么难，于是查看[官方安装文档](https://github.com/gollum/gollum/wiki/Installation)，问题顺利解决。这里得到一个教训，接触新鲜知识，先从官网入手，最好不要从杂乱无章的站点上开始。

1. 可以选择更换安装源，默认的官方安装源速度其实还是可以的
   ```bash
   gem sources --remove https://rubygems.org/
   gem sources --add https://gems.ruby-china.org/
   gem sources -l
   *** CURRENT SOURCES ***

   https://gems.ruby-china.org/
   ```
2. MacOS EI Captian和Mac OS High Sierra的安装步骤并不相同

### 工作流程 ###

理想的流程是编辑、查看本地变更是否生效、提交。可是gollum要求要先提交才能浏览变更，这一点着实让我不习惯。在线编辑肯定不合适，因此花了点时间查找是否有合适Markdown编辑器。最后实际体验了下[[mou|http://25.io/mou/]]，发现其对本地图片的引用、代码格式的支持都不好。考虑到gollum有扩展的语法，因此放弃搜寻其他编辑器。
目前的流程是编辑、粘贴到浏览器预览、修改小错误、提交。gollum能够预览本地变更的需求，后面计划定制[TODO].

### FAQ ###
