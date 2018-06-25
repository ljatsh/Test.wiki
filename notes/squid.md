Squid笔记
========

修改历史：

1. 2018-06-25：初始版本

上个星期，因为公司电信网抽风，导致很多网站上不去，特别影响心情。在VPN受限制情况下，决定利用现有外部机器，做个Web代理服务器。目前Squid的配置仅仅先于能够使用，有关高级配置和安全配置等待后续跟进。

安装
---

1. Ubuntu上安装还是很省心的，直接通过apt安装最新版本

   ```bash
   sudo apt-get install -y squid
   ```

2. 确认安装正确

   ```bash
   squidclient  http://www.baidu.com
   ```

配置
---

1. 默认情况，squid不监听ipv4连接，配置/etc/squid/squid.conf，更改http_port
  
   [[img/squid_01.png]]

FAQ
---

* 实际在外网部署，squid出现莫名其妙和外网app出现冲突的情况，squid启动出错显示它竟然去读取不相关app的文件的信息。没有深究的情况下，临时先删除了被动冲突的app

TODO
----

* 容许的客户端限制

Reference
---------
> [[squid|http://www.squid-cache.org/]]
> [[squid_install|https://wiki.squid-cache.org/SquidFaq/InstallingSquid]]
