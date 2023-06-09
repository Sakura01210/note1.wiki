# DockerFile
1.建立 test-dockerfile 資料夾
```
mkdir test-dockerfile
```
2.進入 test-dockerfile 資料夾
```
cd test-dockerfile
```
3.建立 DockerFile 檔案
```
gedit Dockerfile
```
```
FROM centos:7.9.2009
RUN yum -y install httpd
EXPOSE 80
ADD index.html /var/www/html
```
4.建立首頁
```
echo "Roy" > index.html
```
5.執行 Docker
```
systemctl start docker
```
6.執行建構
`.` 代表第3步建立的 Dockerfile
```
docker build -t roy:httpd .
```
7.查看鏡像檔
```
docker images
```
8.執行鏡像檔
```
docker run -d -p 8888:80 roy:httpd /usr/sbin/apachectl -DFOREGROUND
```
9.列出當前正在運行的 Docker 容器
```
docker ps
```
![dockerserver-1](https://github.com/Sakura01210/note1/assets/79677919/8e494938-ec98-4052-b732-a8ea98dae5ec)

10.查看IP
```
ifconfig
```
11.在瀏覽器上輸入 IP位置
# Docker-Compose
1.下載stable release的docker-compose binary
```
curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
2.給予執行權限
```
chmod +x /usr/local/bin/docker-compose
```
3.測試安裝是否完成
```
docker-compose --version
```
4.建立 test-dockercompose 資料夾
```
mkdir test-dockercompose
```
5.進入 test-dockercompose 資料夾
```
cd test-dockercompose
```
6.建立 docker-compose.yml 檔案
```
gedit docker-compose.yml
```
```
version: '3'
services:
  web:
    image: "roy:httpd"
    ports: 
      - "8899:80"
    command: "/usr/sbin/apachectl -DFOREGROUND"
```
7.執行 docker-compose
```
docker-compose up -d
```
8.查看運行中的 docker-compose
```
docker-compose ps
```
9.查看IP
```
ifconfig
```
10.在瀏覽器上輸入 IP位置

11.停止 docker-compose
* 要在使用 `docker-compose up` 的資料夾下使用才能執行
```
docker-compose down
```
# JumpServer
* 開源的基於Web的SSH控制台，提供集中和安全的遠程服務器和設備訪問
* 可紀錄帳號密碼，用於管理機器
* 可記錄每個帳號分別做過的事和時間，可錄影
* 可設定讓某些危險指令無法使用，例如 rm -f
* 可製作防火牆，只允許從 jumpserver 連入
* 手機網路無法負荷
1.下載安裝
```
git clone --depth=1 https://github.com/wojiushixiaobai/Dockerfile.git
```
```
cd Dockerfile
```
```
cp config_example.conf .env
```
```
docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose-init-db.yml up -d
```
```
docker exec -i jms_core bash -c './jms upgrade_db'
```
```
docker exec -i jms_core bash -c './jms upgrade_db'
```
```
docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose.yml up -d
```
![jumpserver-1](https://github.com/Sakura01210/note1/assets/79677919/39c1ebc1-0105-4866-997b-2239424a6b40)
2.確認 80 埠沒被占用
* 在第一步的最後一個指令前使用
```
netstat -tunlp | grep 80
```
3.查看IP
```
ifconfig
```
4.在瀏覽器上輸入 IP位置

5.初始登入
```
用戶名 : admin
密碼 : admin
```
* 第一次需要更改
```
用戶名 : admin
密碼 : 123456
```
![jumpserver-2](https://github.com/Sakura01210/note1/assets/79677919/3b035692-5d43-4d28-90d3-851e9e9adb74)
> 系統簡介
* Administrator(系統管理者) : 進行管理配置設定、稽核，所有權力他都有

* Audlit(稽核者) : 查看誰做了什麼事

* User(一般使用者)

  * 創建新使用者
    ```
    Name : Tom             # 可以不用跟虛擬機上的名字一樣
    Username : Tom
    Email : tom@abc.com
    
    Password : 123456      # 要6位數
    MFA : Disable          # MFA : 多重認證
    System roles : User
    Is active : open
    ```
* Assets(資產) : 需要管理的東西
  * 創建新資產
    ```
    Hostname : centos7-2
    IP(HOST) : 192.168.198.133   # 需要被管理的虛擬機IP而非jumpserver所在的虛擬機IP
    Platform : Linux             # 可管理不同作業系統，例如Windows、路由器、交換機等等 
    Protocols : ssh 22埠         # 進行遠端登入的埠號
    Node : Default               # 一般節點
    ```
* System Users
  * create
    ```
    Name : user
    Protocol : SSH
    Username : user
    passward : user
    ```
* Asset permissions
  * create
    ```
    Name : TomForCentos7-2
    ```