# DNS Server
要連到 www.a.com

電腦先到 /etc/hosts 檢查有沒有 www.a.com 對應的IP

若沒有，再檢查 DNS cache 進行搜尋，若有查詢過，在本地端會有一份備份

若沒有，才會用 DNS Server 進行查詢 www.a.com 的IP

### DNS Server 使用的埠號為 53 ，使用的協定為 UDP
檢查53號埠有沒有被使用
``` html
netstat -tunlp | grep 53

# 被使用的話使用以下指令刪除
kill -9 6101 # 上圖 右邊的數字
```
![243344055-5846184c-0853-4ee6-9b18-8949498f276b](https://github.com/Sakura01210/note1/assets/79677919/f824596d-b525-477d-8d6a-388b451f3125)
### 在 Windows 上 Ping Linux 的IP試試看能否成功
``` html
 在虛擬機內
ifconfig
# 在Windos命令提示字元
Ping ens38的IP位址
```
### 安裝 bind、bind-chroot、bind-utils
``` html
yum install bind bind-chroot bind-utils 

systemctl status named -> systemctl start named -> systemctl status named(確認狀態)
```
### 開啟配置檔
``` html
vim /etc/named.conf

	listen-on port 53 { any; };
	
	allow-query     { any; };
:wq
```
### 啟動 Server
``` html
systemctl restart named
```
### 在 Windows 的 cmd 中進行查詢
```html
nslookup www.nqu.edu.tw 192.168.56.141
# 前為想查詢的網站 、 後為虛擬機的IP位址
```
管理網域 : 反向解析
### 切換到 /var/named 目錄
``` html
cd /var/named
```
### 編輯 a.com.zone
``` html
vim a.com.zone

$TTL 600 ;10 minutes

@ IN SOA	@ s110910507@student.nqu.edu.tw ( # 此處改為自己的gmail
		2021031803 ;serial
		10800      ;refresh
		900        ;retry
		604800     ;expire
		86400      ;minimum
		)
@		NS    dns1.a.com.
dns.com.	A     192.168.56.141 # 虛擬機所在的IP位址
dns1		A     192.168.56.141 # 同上為虛擬機所在的IP位址
www		A     192.168.56.100 # 以下第3個198，都要跟本機(上面的dns.com.)所在的網路一樣
eshop		CNAME www
ftp		A     192.168.56.200
abc		A     192.168.56.150

"wq
```
### 編輯 /etc/named.rfc1912.zones 在最後增加以下
``` html
vi /etc/named.rfc1912.zones

zone "a.com" IN {
	type master;
	file "a.com.zone";
	allow-update { none; };
};

:wq
```
### 檢查配置檔是否有問題
``` html
named-checkconf
```
### 重啟 named
``` html
systemctl restart named
```
### 在Windows的cmd中進行查詢
``` html
nslookup www.a.com 192.168.198.130 
# 前為想查詢的網站 、 後為詢問的伺服器位址(虛擬機的IP)
```
管理網域 : 反向解析
### 編輯 /etc/named.rfc1912.zones 在最後增加以下
``` html
gedit /etc/named.rfc1912.zones

zone "198.168.192.in-addr.arpa" IN { # 第一個數要改成自己所在的網域的第三個數
	type master;
	file "198.168.192.in-addr.arpa.zone"; # 複製此處的198.168.192.in-addr.arpa.zone，等等會用到
	allow-update { none; };
};
```
### 編輯 /var/named/198.168.192.in-addr.arpa.zone
``` html
gedit /var/named/198.168.192.in-addr.arpa.zone

@ IN SOA	@ ramy1231863.gmail.com (
		2021031803 ;serial
		10800      ;refresh
		900        ;retry
		604800     ;expire
		86400      ;minimum
		)
# 以下兩行第一個數都要改成自己所在的網域
198.168.192.in-addr.arpa.    IN  NS dns1.a.com.
198.168.192.in-addr.arpa.    IN  NS dns2.a.com.
# 以下兩行第二個數都要改成自己所在的網域
100.198.168.192.in-addr.arpa. IN PTR www.a.com.
150.198.168.192.in-addr.arpa. IN PTR abc.a.com.
200.198.168.192.in-addr.arpa. IN PTR ftp.a.com.
```
### 檢查配置檔是否有問題
``` html
named-checkconf
```
### 重啟 named
``` html
systemctl restart named
```
### 在 Windows 的 cmd 中進行查詢
``` html
nslookup 192.168.198.100 192.168.198.130
# 前為想查詢的網站 、 後為詢問的伺服器位址(虛擬機的IP)
```