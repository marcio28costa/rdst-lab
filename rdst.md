# RDST

## Connect

```bash
vagrant ssh rdst
```

## Install

```bash
sudo apt update

sudo apt install -y python3 python3-pip python3-venv pipx

pipx ensurepath

source ~/.bashrc

pipx install rdst
```

## Configure

```bash
export MYSQL8_PASSWORD=rdstlab

echo 'export MYSQL8_PASSWORD=rdstlab' >> ~/.bashrc

source ~/.bashrc

rdst
```

Configuration

| Parameter | Value |
|-----------|-------|
| Target | mysql8 |
| Engine | MySQL |
| Host | mysql |
| Port | 3306 |
| Database | sakila |
| User | rdst |

## Benchmark

Prepare

```bash
sysbench oltp_read_write \
  --db-driver=mysql \
  --mysql-host=localhost \
  --mysql-port=3306 \
  --mysql-user=root \
  --mysql-password=rootlab \
  --mysql-db=sakila \
  --tables=10 \
  --table-size=100000 \
  prepare
```

Run

```bash
sysbench oltp_read_write \
  --db-driver=mysql \
  --mysql-host=localhost \
  --mysql-port=3306 \
  --mysql-user=root \
  --mysql-password=rootlab \
  --mysql-db=sakila \
  --tables=10 \
  --table-size=100000 \
  --threads=8 \
  --time=300 \
  --report-interval=10 \
  run
```

Monitor

```bash
rdst top --target mysql8
```

Web

```bash
rdst web --host 0.0.0.0 --port 8787 --no-browser
```
