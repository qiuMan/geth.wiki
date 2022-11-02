# 切换目录
cd /usr/local
# 下载安装包
wget https://studygolang.com/dl/golang/go1.19.2.linux-amd64.tar.gz
# 解压安装包
tar -zxvf go1.19.2.linux-amd64.tar.gz

mkdir -p /home/go/bin

cd /home/go

mkdir pkg

mkdir src
#打开配置，进入普通模式
vim /etc/profile
#在最下面添加
export GOROOT=/usr/local/go

export GOPATH=/home/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
#配置生效
source /etc/profile