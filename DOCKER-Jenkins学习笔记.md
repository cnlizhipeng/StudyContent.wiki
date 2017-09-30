# Jenkins学习笔记

***
# DOCKER下安装

` docker pull jenkins`

# DOCKER下启动和配置

https://store.docker.com/images/jenkins

# DOCKER下启动

`docker run --detach \`

`-p 8080:8080 -p 50000:50000 \`

`--name gitlab \`

`--restart always \`

`-v /srv/jenkins_home:/var/jenkins_home \`

`jenkins`