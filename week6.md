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
`
$ docker run centos:centos7.9.2009 echo "hello"
`