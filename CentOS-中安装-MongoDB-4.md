- By Using .rpm Packages

> Create a /etc/yum.repos.d/mongodb-org-4.0.repo

```sh
[mongodb-org-4.0]
name=MongoDB Repository
baseurl=http://repo.mongodb.org/yum/redhat/7Server/mongodb-org/4.0/x86_64/
# baseurl=http://mirrors.aliyun.com/mongodb/yum/redhat/7Server/mongodb-org/4.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
```

> Install MongoDB 4

```sh
sudo yum install -y mongodb-org
```

> 局域网设置

```sh
vim /etc/mongod.conf
bindIp: 127.0.0.1 -> bindIp: 0.0.0.0
```

> Start MongoDB

```sh
systemctl start mongod
```