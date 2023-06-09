# Docker
```
$ systemctl start docker
```
1.執行上禮拜安裝好的有httpd image的docker
```
$ docker run -it 
```
2.`-d`是讓容器在背景執行，這邊下的是跑httpd伺服器，讓伺服器在前景執行
```
$ docker run -d  centos:0.01 /usr/sbin/apachectl -D FOREGROUND
```
3.先測試本地的port有沒有人用
```
$ netstat -tunlp | grep 8080
```
4.使用port binding讓docker和我們的host進行綁定，把docker裡面port 80的httpd綁到我們指定的port
```
$ docker run -d -p 8080:80 centos:0.01 /usr/sbin/apachectl -D FOREGROUND 
```
5.使用docker ps查看有沒有成功連線到本機
```
$ docker ps 
```
6.新增網頁
> * 進到容器裡面，然後進行編輯
> ```
> $ docker exec -it [name or container ID] bash
# docker exec -it b05 bash
$ cd /var/www/html
$ echo "hi 123" > hi.htm
```