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
添加端口
firewall-cmd --zone=public --add-port=1522/tcp --permanent
### selinux 
```
yum install policycoreutils-python  
```
此工具有 semanage 命令

