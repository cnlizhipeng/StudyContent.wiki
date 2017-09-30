# 官方教程

https://docs.gitlab.com/omnibus/docker/README.html

# 配置语句

`sudo docker run --detach \` 

`--hostname gitlab.example.com \` 

`--publish 443:443 --publish 80:80 --publish 22:22 \` 

`--name gitlab \` 

`--restart always \` 

`--volume /srv/gitlab/config:/etc/gitlab \` 

`--volume /srv/gitlab/logs:/var/log/gitlab \` 

`--volume /srv/gitlab/data:/var/opt/gitlab \` 

`gitlab/gitlab-ce:latest` 

# 进入容器

`docker exec -it gitlab-ce bash`

# 重设密码

http://docs.gitlab.com/ce/security/reset_root_password.html

# gitlab系统设置说明

http://docs.gitlab.com/ce/api/settings.html

# gitlab数据表的一些操作

`gitlab-psql gitlabhq_production`

`UPDATE application_settings set signin_enabled=true;`

`\q`

`gitlab-ctl restart`

# postgresql 常用语句

`\h    #查看帮助命令`

`\l     #查看数据库`

`\dt   #查看多表`

`\d <表明>    #查看单表`

`\di    #查看索引`

`\q    #退出`


