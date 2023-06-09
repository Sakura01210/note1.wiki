# 連接網路磁碟機
### 安裝所需要的套件包，用來做第三方的軟體資料庫
``` html
yum install epel-release
```
### 進行所有套件更新
``` html
yum update
```
### 安裝套件包httpd
``` html
yum install httpd
```
### 檢查http是否有支援Webdav
``` html
httpd -M | grep dav
```
![webdav-1](https://github.com/Sakura01210/note1/assets/79677919/48fa0d4f-b893-4ac8-8e32-5366ee8cb7d7)
### 到 html 資料夾下
``` html
cd /var/www/html
```
### 創建 webdav 資料夾
``` html
mkdir webdav
```
### 修改擁有者及使用者權限
``` html
chown -R apache:apache /var/www/html

chmod -R 755 /var/www/html 
```
### 編輯配置檔
``` html
vim /etc/httpd/conf.d/webdav.conf

DavLockDB /var/www/html/DavLock
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/webdav/
    ErrorLog /var/log/httpd/error.log
    CustomLog /var/log/httpd/access.log combined
    Alias /webdav /var/www/html/webdav
    <Directory /var/www/html/webdav>
        DAV On
        #AuthType Basic
        #AuthName "webdav"
        #AuthUserFile /etc/httpd/.htpasswd
        #Require valid-user
        </Directory>
</VirtualHost>
```
### 啟動httpd
``` html
systemctl start httpd
```
### 打開windows的網路磁碟機，連上linux的ip位置，輸入http:\192.168.160.223即可找到
![webdav-2](https://github.com/Sakura01210/note1/assets/79677919/21ccc1f2-081a-4050-81fd-8842659a0587)
# Linux三劍客 ```awk```/```grep```/```sed```
[Linux sed 字串取代用法與範例](https://shengyu7697.github.io/linux-sed/)