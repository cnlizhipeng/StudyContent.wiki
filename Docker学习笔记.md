# 环境说明
1. 阿里云服务器
2. 操作系统centos 7.0+

***

# 一小时DOCKER教程

https://blog.csphere.cn/archives/22

# DOCKER安装
**安装**

`yum install docker`

**设置阿里云DOCKER加速器**

网址：https://cr.console.aliyun.com/

pt4x96lu

命令行内容：
`sudo mkdir -p /etc/docker`

`sudo tee /etc/docker/daemon.json <<-'EOF'`

`{`

  `"registry-mirrors": ["https://xxxxx.mirror.aliyuncs.com"]`

`}`

`EOF`

`sudo systemctl daemon-reload`

`sudo systemctl restart docker`

# DOCKER下载包安装

 寻找stable版本： https://download.docker.com/linux/centos/7/x86_64/stable/Packages/

使用wget下载软件包

使用 `sudo yum install /path/to/package.rpm` 安装软件

`systemctl start docker#启动服务`

`systemctl enable docker #加入启动项`

# DOCKER-COMPOSE安装

使用PIP安装

`pip install docker-compose`
