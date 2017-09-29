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


