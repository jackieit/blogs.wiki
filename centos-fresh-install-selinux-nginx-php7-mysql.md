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
firewall-cmd --zone=public --add-port=5122/tcp --permanent
firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-service=https --permanent
firewall-cmd --reload
### selinux 
```
yum install policycoreutils-python  
```
此工具有 semanage 命令
修改 sshd 端口 
```
semanage port -a -t ssh_port_t -p tcp 5122
```
