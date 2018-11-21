
vm 網卡
https://blog.yowko.com/virtualbox-centos-7/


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

網頁預設帳密
admin@admin.com
password

