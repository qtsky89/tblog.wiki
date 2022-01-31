## Install
```shell
$ sudo yum -y install bzip2-devel libffi-devel openssl-devel
$ wget https://www.python.org/ftp/python/3.9.10/Python-3.9.10.tgz
$ tar -xzvf Python-3.9.10.tgz
$ cd Python-3.9.10
$ ./configure --with-ssl --enable-optimizations --prefix /home1/irteam/user/wonheejang/usr/local/python3.9.10
$ make altinstall -j
$ python3.9 -m venv /home1/irteam/tblog
$ . /home1/irteam/tblog/bin/activate
$ pip install --upgrade pip
$ pip install django django-restframework
```

## Django setting
```shell
$ django-admin startproject tblog_django
```

## Current pip installed version
```shell
$ pip freeze
asgiref==3.5.0
Django==4.0.1
django-restframework==0.0.1
sqlparse==0.4.2
```
