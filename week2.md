# 測試v6/hi.html
``` html
cd /var/www/html

echo "hi" >hi.htm
```
### 重啟httpd
``` html
systemctl restart httpd
```
# 建立憑證並且連上https
``` html 
sudo yum install epel-release mod_ssl certbot
```
### 申請IPV6的憑證
``` html 
certbot certonly --webroot -w /var/www/html -d starjay3.dns.army --email aass100010825231671@gmail.com --agree-tos
```
### 更換憑證
降certbot生成的.pem檔，更新至 /etc/httpd/conf.d/ssl.conf的 SSLCertificateFile、SSLCertificateKeyFile及SSLCACertificateFile 進行更改
``` html
gedit /etc/httpd/conf.d/ssl.conf
```
去裡免把原本的#號掉
```html
SSLCertificateFile /etc/letsencrypt/live/terbi.dns.army/cert.pem
SSLCertificateKeyFile /etc/letsencrypt/live/terbi.dns.army/privkey.pem
SSLCACertificateFile /etc/letsencrypt/live/terbi.dns.army/fullchain.pem
```
在連線 ``` https://terbi.dns.army/hi.htm ```