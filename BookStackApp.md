
---------------------------------------------------------------------------------------------------------
1. 安裝 unbuntu 18
---------------------------------------------------------------------------------------------------------
2. 開啟 ssh
https://sites.google.com/site/linuxcooltea/home/ubuntu-she-dingssh-yuan-duan-lian-xian-gong-neng

sudo apt-get install openssh-server

sudo nano /etc/ssh/sshd_config 
開 port 22
listenIp 0.0.0.0
 sudo /etc/init.d/ssh  restart
---------------------------------------------------------------------------------------------------------
3. my sql 5.7
sudo apt install mysql-server

sudo add-apt-repository universe
sudo apt update

sudo mysql -u root -p

https://www.howtoforge.com/tutorial/how-to-install-bookstack-on-ubuntu-1604/

systemctl mysql
----------------------

-----------------------------------------------------------------------------------
3. php
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update

4. libzip4  bookstackapp 會用到
sudo add-apt-repository universe
sudo apt update
---------------------------------------------------------------------------------------------------------
4. 安裝 BookStackApp
wget https://raw.githubusercontent.com/BookStackApp/devops/master/scripts/installation-ubuntu-18.04.sh
chmod a+x installation-ubuntu-18.04.sh

改了
DB_PASS="OOXX112233"
mysql -u root -p "OOXX112233" --execute="CREATE DATABASE bookstack;"
mysql -u root -p "OOXX112233" --execute="CREATE USER 'bookstack'@'localhost' IDENTIFIED BY '$DB_PASS';"
mysql -u root -p "OOXX112233" --execute="GRANT ALL ON bookstack.* TO 'bookstack'@'localhost';FLUSH PRIVILEGES;"


sudo ./installation-ubuntu-18.04.sh
----------------------------------------------

---------------------------------------------------------------------------------------------------------




1. 分組通訊  (team+)
2. KM Doc (BookStackApp)
3. 需要 版控的文件 (git)

https://askubuntu.com/questions/1048389/package-php7-2-mbstring-missing-in-ubuntu-18-04
https://www.howtoing.com/how-to-install-bookstack-on-ubuntu-1604


https://askubuntu.com/questions/1062160/package-php7-2-mbstring-unmet-dependencies-in-ubuntu-18-04


https://downloads.mariadb.org/mariadb/repositories/#mirror=ossplanet&distro=Ubuntu&distro_release=bionic--ubuntu_bionic
==============================================================
下載  ubuntu 18.04.1
https://www.ubuntu.com/download/server/thank-you?country=TW&version=18.04.1&architecture=amd64




網卡
三張網卡要裝
http://jimc1682000.blogspot.com/2015/09/centos-7-virtualbox.html
http://kanchengzxdfgcv.blogspot.com/2015/10/oracle-vm-virtualbox.html



firewall
https://blog.gtwang.org/linux/centos-7-firewalld-command-setup-tutorial/

開啟ssh
https://dotblogs.com.tw/michaelchen/2015/01/06/centos_install_ssh


从你描述的现象诊断，你的ssh服务侦听到 127.0.0.1上面了，请修改配置文件，使ssh服务侦听到0.0.0.0或者192.168.171.1
ListenAddress 0.0.0.0    #监听所有ipv4地址,改动这个就行了么，，环境在家里，目前没法试?

https://hk.saowen.com/a/25109030066ebf3adbe0fc4090d07465361386e6a297f6f26e754dae1c771c22
https://stevenitlife.blogspot.com/2014/12/scientific-linux-telnet-ssh_21.html

VB工具
https://nanxiao.me/en/install-virtualbox-guest-additions/


BookStackApp
https://deviant.engineer/2017/02/bookstack-centos7/

mysql
https://blog.gtwang.org/linux/centos-7-install-mariadb-mysql-server-tutorial/

