# Zabbix LINE Notify
* [參考](https://dotblogs.com.tw/xerion30476/2019/08/28/153643)

1.開啟 https://notify-bot.line.me/zh_TW/ ，登入帳號，右上角的ID -> 個人頁面 -> 發行權杖 -> 透過1對1聊天接收LINE Notify的通知，取得權杖後要記錄下來，出現後便不再顯示
```
uD0vOlwoDzyW6H5cxO3PfnhzcRoHUt9sfqjKjgpKTq6
```
2.設定Scritp
```
cd /usr/lib/zabbix/alertscripts/
```
```
vim line_notify.sh
```
```
#!/bin/bash
# LINE Notify Token - Media > "Send to".
TOKEN="$1"

# {ALERT.SUBJECT}
# subject="$1"

# {ALERT.MESSAGE}
message="$1"

curl https://notify-api.line.me/api/notify -H "Authorization: Bearer ${TOKEN}" -F "message=${message}"
```
3.設定權限
```
chmod +x ./line_notify.sh
```
```
chown zabbix:zabbix line_notify.sh
```
4.測試
```
./line_notify.sh test "Sent from my Centos7"
```
![Zabbix LINE Notify-1](https://github.com/Sakura01210/note1/assets/79677919/133e9376-c816-448c-8a70-a62227baf188)
* Zabbix Ui 設定
5.Administration -> Media types -> Create media type
    * Media type
    ```
    Name : Line Notify
    Type : Script
    Script name : line_notify.sh
    Script parameters : {ALERT.SENDTO} 
    					    {ALERT.SUBJECT} 												 
    {ALERT.MESSAGE}
    ```
    * Message templates
    ```
    Problem
    Problem recovery
    ```
6.Administration -> Users -> Admin -> Media -> Add

    * 以下設定完成要記得按update

    ```
    Type : Line Notify
    Send to : XXX          # 第一步取得的權杖
    ```
7.Configuration -> Actions -> Create action

    * Action

    ```
    Name : LineNotify
    Conditions : Trigger severity is greater than or equals Warning
    ```

    * Operations

    ```
    Operation details : 
	    Send to user groups : Zabbix administrators
	    Send only to : Line Notify
    Operation details :
	    Send to user groups : Zabbix administrators
	    Send only to : Line Notify 
    ```

8.到 Client 端測試
```
cat /dev/urandom | md5sum
```
![Zabbix LINE Notify-2](https://github.com/Sakura01210/note1/assets/79677919/6ebbff68-9882-44cc-9077-ddc822d82a7c)
# Zabbix 無 surport 時的監控作法
* 在客戶端執行
1.切換到 zabbix 資料夾
```
cd /etc/zabbix
```
2.編輯 zabbix_agent.conf 檔
```
vim zabbix_agentd.conf
```
```
# 有無開啟httpd
# 第343行
UserParameter=test_param,curl 127.0.0.1> /dev/null 2>&1; if [ "$?" -eq "0" ]; then echo "1"; else echo "0"; fi 
```
3.重啟 zabbix-agent.service
```
systemctl restart zabbix-agent.service
```
4.在 Server 端測試
```
zabbix_get -s 192.168.198.136 -p 10050 -k "test_param"
```
![Zabbix-1](https://github.com/Sakura01210/note1/assets/79677919/be2fb2e4-e77a-4b0a-966b-fec05e9a9c2a)
![Zabbix-2](https://github.com/Sakura01210/note1/assets/79677919/de1b2626-8473-4422-bc47-49033f0b41b7)
> 查看有多少個連線到這台設備
* 此方法會在顯示時多1，是因為多了 Server 端詢問時的連線

* 在客戶端執行
1.切換到 zabbix 資料夾
```
cd /etc/zabbix
```
2.編輯 zabbix_agent.conf 檔
```
vim zabbix_agentd.conf
```
```
# 第343行
UserParameter=connections,netstat -an | grep "ESTABLISHED" | wc -l
```
3.重啟 zabbix-agent.service
```
systemctl restart zabbix-agent.service
```
4.在 Server 端測試
```
zabbix_get -s 192.168.198.136 -p 10050 -k "connections"
```
> 在 Zabbix 網頁新增控制項
1.Configuration -> Hosts -> 要新增控制項的主機的 items 欄位 -> Create item
```
Name : httpd_isrunning
Key : test_param
Type of information : Numeric (unsigned)
Update interval : 1s
Applications : General
```
2.Monitoring -> Hosts -> Centos7-3 -> Latest data -> General 的 httpd_isrunning 項的 Graph
![Zabbix-3](https://github.com/Sakura01210/note1/assets/79677919/2c966619-f6f6-4856-ab78-ab71894a048a)
![Zabbix-4](https://github.com/Sakura01210/note1/assets/79677919/76f9938b-3d15-4fe8-b92c-efec7e143341)
# 題目
* 監控 SSH 伺服器。如果已建立的 SSH 連線數超過 3 個，Zabbix 伺服器將會發送 Line Notify 或電子郵件通知，告知連線數量過大。
    * 在客戶端執行
    1.切換到 zabbix 資料夾
    ```
    cd /etc/zabbix
    ```
    2.編輯 zabbix_agent.conf 檔
    ```
    vim zabbix_agentd.conf
    ```
    ```
    # 第343行
    UserParameter=ssh_connections,netstat -an | grep 22 | grep ESTABLISHED | wc -l
    ```
    3.重啟 zabbix-agent.service
    ```
    systemctl restart zabbix-agent.service
    ```
    * 在 Zabbix 網頁新增控制項
    4.Configuration -> Hosts -> 要新增控制項的主機的 items 欄位 -> Create item
    ```
    Name : SSH_connections
    Key : ssh_connections
    Type of information : Numeric (unsigned)
    Update interval : 1s
    Applications : General
    ```
    5.Configuration -> Hosts -> 要新增控制項的主機的 Triggers 欄位 -> Create trigger
    ```
    Name : SSH_connections > 3
    Expression : {Centos7-3:ssh_connections.last()}>3
    ```
    ![Zabbix-5](https://github.com/Sakura01210/note1/assets/79677919/424e5a01-d78c-46b7-be5d-58d18cc9cec5)