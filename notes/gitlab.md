
GitLab
======

修改历史

1. 2018-06-20 初始记录
2. 2018-06-25 升级
3. 2018-07-18 解决远程push缓冲区溢出错误
4. 2018-08-14 git添加文件自动替换换行符
5. 2018-12-05 git clone碰到库太大的错误
6. 2019-04-28 docker因日志过大罢工
7. 2019-05-09 docker碰到too many open files
8. 2019-07-10 从mac迁移到ubuntu
9. 2021-04-15 配置email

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

从Mac到Ubuntu的迁移
-----------------

升级Ubuntu 17到Ubuntu 18.04.2 LTS

  * 更换国内[更新源](https://blog.csdn.net/m0_37601622/article/details/82968780), 这里面需要特别注意，地址里有不同版本的开发代号
  * 控制台上[升级](https://www.linuxbabe.com/ubuntu/upgrade-ubuntu-16-10-17-04-to-ubuntu-18-04)
  * Ubuntu上安装[Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/), 添加加速器地址

初始迁移逻辑是，直接拷贝数据到Linux平台，但是container一直抱怨各种权限受限制错误。后面只能尝试备份和恢复

  * 备份，官方的看[这里](https://docs.gitlab.com/ee/raketasks/backup_restore.html)，实际为了图省事，直接参考了[这份资料](https://copdips.com/2018/09/backup-and-restore-gitlab-in-docker.html)，备份过程很顺利
  * 恢复，Linux上初始遭遇读取备份权限不够的问题，缘故是容器起来后，才拷贝备份，文件Owner不是git，手动更改后恢复正常。但是运行```gitlab-rake gitlab:check SANITIZE=true```提示tmp目录有权限问题，根据提示更改权限即可

email的配置
----------

参考[官方](https://docs.gitlab.com/omnibus/settings/smtp.html), 实际采用腾讯的企业邮箱， 需要配置安全密码， 而不是邮箱的登录密码

FAQ
---

### Q：push远程仓库错误

  * Git: fatal: The remote end hung up unexpectedly
  * gitlab error: RPC failed; HTTP 413 curl 22 The requested URL returned error: 413 Request Entity Too Large

### A：调整客户端和服务器对http缓冲区的设置
  * [http.postBuffer](https://git-scm.com/docs/git-config)
  * [client_max_body_size](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)

  注意，client_max_body_size如果涉及到reverse_proxy，也需要调整，参考[这里](https://stackoverflow.com/questions/7489813/github-push-error-rpc-failed-result-22-http-code-413)

  * 2018-08-14第一次推送仓库，有碰到这个错误，client_max_body_size设置成0和1000M都不起作用。``` docker logs --tail 1000 nginx_1.14.0 ```查看反向代理日志，有如下错误：  
    ```bash
    2018/08/14 10:05:18 [error] 51#51: *69366 upstream timed out (110: Connection timed out) while reading response header from upstream, client: 172.17.0.1, server: localhost, request: "POST /longjun/herox.git/git-receive-pack HTTP/1.1", upstream: "http://172.17.0.2:80/longjun/herox.git/git-receive-pack", host: "192.168.0.130"
    2018/08/14 10:05:18 [error] 51#51: *69366 client intended to send too large body: 668907198 bytes, client: 172.17.0.1, server: localhost, request: "POST /longjun/herox.git/git-receive-pack HTTP/1.1", upstream: "http://172.17.0.2:80/longjun/herox.git/git-receive-pack", host: "192.168.0.130" 172.17.0.1 - longjun [14/Aug/2018:10:05:18 +0000] "POST /longjun/herox.git/git-receive-pack HTTP/1.1" 413 199 "-" "git/2.15.2 (Apple Git-101.1)" "-"
    ```
    尝试修改代理超时限制，获得成功，参考[这里](https://confluence.atlassian.com/bitbucketserverkb/git-push-fails-fatal-the-remote-end-hung-up-unexpectedly-779171796.html)
    ```bash
    proxy_read_timeout 120s;
    proxy_send_timeout 120s;
    ```

### Q: Git-warning: CRLF will be replaced by LF in XXX
### A: 参考[这里](https://git-scm.com/docs/git-config)设置不同环境的换行符设置
    ```bash
       git config --local core.safecrlf false
       git config --local core.autocrlf false
    ```

### Q: clone比较大的库时候（是否是库过大，暂不确定），碰到错误fatal: early EOF
### A: 参考[这里](https://stackoverflow.com/questions/21277806/fatal-early-eof-fatal-index-pack-failed)
      ```bash
      git config --global core.compression 0
      git clone --depth 1 <your url>
      git fetch --unshallow
      git pull --all
      ```

      clone成功后， 发现本地库不能看不到所有的分支信息，参考[这里](https://stackoverflow.com/questions/12762922/git-cannot-see-new-remote-branch)更改./git/config的fetch配置信息

### Q: Mac上镜像和容器存放在一个虚拟机的磁盘上，默认大小是64G，容易长时间运行后产生大量的日志，磁盘容易被占满。占满后的处理方式
### A: 在Docker正常运行时，调整虚拟磁盘大小，尽量让容器产生大量的日志；在Docker罢工后，参照[Mac修复](https://www.colabug.com/1081876.html)和[Linux修复](http://windowbios.com/article/51.html)并未取得成功。 无奈重置Docker，幸好数据是在主机磁盘上，而且容器容易再恢复。

### Q: 网页访问正常，但是git库访问提示protocol error。通过docker logs过滤错误信息，提示too many open files
### A: docker运行支持调整[unlimit参数](https://github.com/elastic/elasticsearch/issues/18022)

TODO
----

* docker的开发和运行

Reference
---------

> [[GitLab Doc|https://docs.gitlab.com/omnibus/README.html]]
> [[GitLab Maintenance Policy|https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/policy/maintenance.md]]
> [[GitLab Issue1|https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/doc/settings/configuration.md#configuring-the-external-url-for-gitlab]]