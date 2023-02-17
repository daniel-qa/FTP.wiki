## 安裝vsftpd與設定FTP帳號


> /opt/lampp/lampp stopftp  

``` 
apt-get install vsftpd -y
```  
 
 * nano /etc/vsftpd.conf
 
```
anonymous_enable=NO   #取消匿名用戶  (注意是否有重覆設定，並不要有中文)
local_enable=YES         #使用linux帳戶登入
chroot_local_user=YES #設定只能在自己的home目錄下
local_umask=000
write_enable=YES
allow_writeable_chroot=YES     # 3.0 版後，allow_writeable_chroot 設為 true，才能存取家目錄
```

```
1.新增群組
# groupadd ies_tw
2.新增帳號
# useradd -g ies_tw -s /bin/bash ies_tw
3.設定密碼
# passwd ies_tw
密碼設ies0605
3.修改FTP 目錄
# nano /etc/passwd
ies_tw:x:1001:1001::/nasmnt/cms/ies:/bin/bash

```
