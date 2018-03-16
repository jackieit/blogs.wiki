### ssh 修改端口及禁止Root登录
```
vi /etc/ssh/sshd_config
#Port 22  
Port 9999 
#PermitRootLogin yes  
PermitRootLogin no 
```
### 密钥登录
生成 id_rsa 
修改 id_rsa.pub 为 authorized_keys
### 开启防火墙
systemctl start firewalld
添加端口、服务
```
firewall-cmd --zone=public --add-port=5122/tcp --permanent
firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-service=https --permanent
firewall-cmd --reload
```
### selinux 
```
yum install policycoreutils-python  
```
此工具有 semanage 命令
修改 sshd 端口 
```
semanage port -a -t ssh_port_t -p tcp 5122
```

### 安装Nginx
下载对应当前系统版本的nginx包(package)
``` 
# wget  http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm


建立nginx的yum仓库
# rpm -ivh nginx-release-centos-7-0.el7.ngx.noarch.rpm


下载并安装nginx
# yum install nginx

Nginx 开启Gzip
```
gzip on;
gzip_disable "msie6";

gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_buffers 16 8k;
gzip_http_version 1.1;
gzip_min_length 256;
gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript application/vnd.ms-fontobject application/x-font-ttf font/opentype image/svg+xml image/x-icon;
```
HTTP 自动跳转HTTPS
```
server{
   server_name  www.pin361.com pin361.com  www.wfhao.com;
   return 301 https://www.pin361.com$request_uri;
}
server{

    listen  443 ssl;
    server_name  pin361.com;
    return 301 https://www.pin361.com$request_uri;
    ssl_certificate      /etc/nginx/cert/xxx.crt;
    ssl_certificate_key  /etc/nginx/cert/xxx.key;
}
```
启动nginx服务
systemctl start nginx
```
### 安装Mysql数据库
```
yum install -y mariadb-server.x86_64
```
### 安装PHP
```
yum -y install epel-release
wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm 
rpm -Uvh remi-release-7*.rpm
yum -y install php72-php php72-php-cli php72-php-common php72-php-fpm php72-php-intl php72-php-json php72-php-mbstring php72-php-opcache php72-php-pdo php72-php-pecl-imagick php72-php-pecl-mcrypt  php72-php-pecl-mysql php72-php-xml
#这个源默认无php命令
ln -s /usr/bin/php72 /usr/bin/php
#php-fpm 名字与 php72w 不同
systemctl enable php72-php-fpm

```
