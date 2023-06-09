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