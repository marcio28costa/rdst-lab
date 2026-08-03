# MySQL Community Server

## Connect

```bash
vagrant ssh mysql
```

## Install MySQL

```bash
wget https://dev.mysql.com/get/mysql-apt-config_0.8.39-1_all.deb

sudo apt update

sudo apt install -y gnupg lsb-release ca-certificates wget

sudo dpkg -i mysql-apt-config_0.8.39-1_all.deb

sudo apt update

sudo apt install mysql-server
```

## Install Sakila

```bash
wget https://downloads.mysql.com/docs/sakila-db.zip

unzip sakila-db.zip

cd sakila-db

mysql -uroot -prootlab < sakila-schema.sql

mysql -uroot -prootlab < sakila-data.sql
```

## Install Sysbench

```bash
sudo apt install -y sysbench
```
