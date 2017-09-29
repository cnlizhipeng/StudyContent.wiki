# Centos下安装

yum install nginx

***

# 1. 启动nginx  

systemctl start nginx

# 2. 设置开机启动 

systemctl enable nginx

# 3. 查看nginx 启动状态

systemctl status nginx

# 4. 端口监听查看

netstat -nplt

# 5. 如果端口被占用

kill <端口ID>

# 6. 测试

centos下尝试使用$curl http://127.0.0.1命令访问nginx。

如果能够成功获取到nginx的默认主页。

那么，问题基本出在防火墙上，centos 7的防火墙使用firewalld。

所以，你需要让firewalld放行80端口。

# 7. 关闭防火墙

在浏览器中输入 nginx 服务器的ip 地址 

备注：如果不能正常访问，关闭防火墙

systemctl stop firewalld.service #停止firewall

systemctl disable firewalld.service #禁止firewall开机启动

firewall-cmd --state #查看默认防火墙状态（关闭后显示notrunning，开启后显示running）

# 8. 或者开放端口，以80端口为例

centos7用的firewalld，我说iptables怎么没开。

firewalld默认已经安装并启用了，如果需要nginx可以访问需要执行以下命令：

`firewall-cmd --permanent --add-service=http`

`firewall-cmd --permanent --zone=trusted --add-port=80/tcp`

其他命令可以参考firewalld使用简介