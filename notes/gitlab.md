
GitLab
======

修改历史

1. 2018-06-20 初始记录
2. 2018-06-25 升级

安装
---

为了简便起见，目前只接触[[GitLab Docker|http://docs.gitlab.com/omnibus/docker/]]运行模式

GitLab Docker
-------------

* 从[[阿里云|http://dev.aliyun.com/]]下载汉化版本:8.8
  * ```bash
    docker pull registry.cn-hangzhou.aliyuncs.com/lab99/gitlab-ce-zh
    ```

* 直接运行, 做简单的端口映射
  ```
        docker run --detach \  
        --publish 80:80 --publish 443:443 \  
        --restart always \  
        --name gitlab \  
        --volume /Users/**/Documents/docker/data/gitlab/config:/etc/gitlab \  
        --volume /Users/**/Documents/docker/data/gitlab/logs:/var/log/gitlab \  
        --volume /Users/**/Documents/docker/data/gitlab/data:/var/opt/gitlab \  
        registry.cn-hangzhou.aliyuncs.com/lab99/gitlab-ce-zh
  ```
  * 最好是单独配置数据卷，这里直接映射主机目录。没有把数据和容器放在一起，帮助了我从docker被误恢复到出厂设置的灾难中恢复了项目数据！

* 简单地址配置，方便资源访问
  * 设置external_url
    * [[img/gitlab_01.png]]
  * 重新生成配置
    * ```bash
      docker exec gitlab gitlab-ctl reconfigure
      ```
  * 重启服务，/etc/gitlab.yml的外部访问地址会生效
    * [[img/gitlab_02.png]]
  * 需要注意的是，端口80不能通过external_url来更改(http://192.168.0.130:80)

升级
---

从8.8.5汉化版本升级直接升级到latest tag(10.8.4)，做数据迁移时候，碰到了不能解决的难题，容器不能启动，因此没有机会运行`gitlab-ctl reconfigure`。[[GitLab Docker|http://docs.gitlab.com/omnibus/docker/#upgrade-gitlab-to-newer-version]]虽然直接说可以覆盖升级，可是实践下来，并非如此。在一度想放弃的情况下，偶然发现了推荐逐步升级的[[GitLab Maintenance Policy|https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/policy/maintenance.md]], 实践下来，顺利走通：

1. 8.8.5 -> 9.5.10 虽然碰到下面的错误，通过`gitlab-ctl reconfigure`顺利解决
   ```bash
   unrecognized configuration parameter "checkpoint_segments" in file "/var/opt/gitlab/postgresql/data/runtime.conf" line 14
   ```
2. 9.5.10 -> 10.8.4 数据自动迁移成功
3. 10.8.4 -> 11.0.0 数据自动迁移成功

TODO
----

* 数据备份
* docker的开发和运行

Reference
---------

> [[GitLab Doc|https://docs.gitlab.com/omnibus/README.html]]
> [[GitLab Maintenance Policy|https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/policy/maintenance.md]]
> [[GitLab Issue1|https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/doc/settings/configuration.md#configuring-the-external-url-for-gitlab]]