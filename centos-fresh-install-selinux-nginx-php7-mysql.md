### ssh 修改端口及禁止Root登录
```
vi /etc/ssh/sshd_config
#Port 22  
Port 9999 
#PermitRootLogin yes  
PermitRootLogin no 
```
