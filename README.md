# RDST Lab

Hands-on laboratory for installing and evaluating **RDST** with **MySQL Community Server 8** on **Debian 12**.

## Lab Environment

- Oracle VirtualBox
- Vagrant
- Debian 12
- MySQL Community Server 8
- RDST (Python/pipx)
- Sakila Sample Database
- Sysbench

## Architecture

```
                   Windows Host

        Oracle VirtualBox + Vagrant
                    │
        ┌───────────┴───────────┐
        │                       │
   Debian 12               Debian 12
      mysql                   rdst
        │                       │
 MySQL Community 8         Python + RDST
 Sakila Database         Query Analysis
     Sysbench             Web Interface
```

## Quick Start

```bash
git clone <your-repository>
cd rdst-lab
vagrant up
```

Then follow:

- mysql.md
- rdst.md
