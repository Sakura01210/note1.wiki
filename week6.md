# Docker
Docker是一個開源的容器化平台，可以打包應用程序及其相依的環境成為獨立且可攜帶的容器。它提供輕量級的虛擬化技術，使應用程序能在不同環境中快速部署和運行。使用Docker，您可以輕鬆構建、部署和管理應用程序，提高可靠性和可攜性。
1. 安裝docker
``` html
yum install -y yum-utils

yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```
2. 開啟 Docker
``` html
systemctl start docker
```
3. 抓取 Docker的鏡像檔
``` html
docker pull centos:centos7.9.2009
```
4.運行docker(這邊使用的是簡單的指令，也沒有跑bash，所以跑完它就關閉了)
``` html
$ docker run centos:centos7.9.2009 echo "hello"
```
5.查看docker process
``` html
$ docker ps     # 查看目前執行的行程(查看容器狀態)
$ docker ps -a  # 查看有執行過的行程
```
6.docker刪除容器或鏡像或是行程
``` html
$ docker rm [name]
$ docker rm [ID]  # ID 可以只打前面幾個就好

$ docker pull busybox  # 只有寫容器名稱，就會抓下來最新的 latest
$ docker run -it busybox sh  # -it=iterative terminal (背景執行)  sh=shell
$ docker run -it --name b1 busybox sh   # 給容器b1的名字，docker ps可以看到
```
7.開啟其他terminal，產生新的鏡像，保存舊鏡像做的更動
``` html
$ docker commit b1 busybox:0.1  # 把目前b1的container產生新鏡像，名稱為busybox:0.1
$ docker run -it --name b2 busybox:0.1 sh  # 跑新鏡像
```
8.刪除所有執行過的container
``` html
$ docker rm -f `docker ps -a -q`  # 顯示所有ID，然後刪掉所有docker container
```
9.docker可以執行本地端沒有的套件，可以直接讓我們直接使用複雜的環境
``` html
$ docker pull python:3.9.16-slim
$ mkdir test-python3; cd test-python3
$ vim test.py
```
10.`-v`是把外面的Linux映射到docker裡面，這裡把`/root/test-python3`映射到docker的`/tmp`，這樣就可以到docker的tmp執行Linux裡面的python檔案
``` html
$ docker run -it -v /home/user/class/test_python:/tmp python:3.9.16-slim bash

$ docker run -it --name web centos:7.9.2009 bash
$ yum install httpd
```
11.使用另一個terminal
``` html
$ docker commit web centos:0.01
```