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
