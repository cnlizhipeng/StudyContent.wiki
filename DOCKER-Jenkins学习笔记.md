# Jenkins学习笔记

***
# DOCKER下安装

` docker pull jenkins`

# DOCKER下启动和配置

https://store.docker.com/images/jenkins

# jenkins配置博文

http://www.cnblogs.com/JacZhu/p/6814848.html

# DOCKER下启动

`docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -u root -v /var/jenkins_home:/var/jenkins_home jenkins`