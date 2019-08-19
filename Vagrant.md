# Vagrant

### Содержание
1. [Общие сведения](#intro)
2. [Установка в Debian 10](#install_debian10)
3. [Создание Vagrant-проекта](#first_prj)
4. [Редактирование `Vagrantfile`](#vagrantfile)
5. [Ссылки на полезные ресурсы](#resources)

### 1. Общие сведения <a name="intro"></a>
Vagrant — это простой и удобный в использовании инструмент, позволяющий легко управлять виртуальными машинами из командной строки.
Vagrant из коробки поддерживает VirtualBox, Hyper-V, Docker, а также имеет возможность управлять другими типами машин, как например VMWare или Amazon EC2, с помощью других так называемых [провайдеров](https://www.vagrantup.com/docs/providers/).


### 2. Установка в Debian 10 <a name="install_debian10"></a>

```console
# apt update && apt upgrade -y && apt install -y vagrant
```
Текущей на момент написания данной статьи версией Vagrant является 2.2.5.
```console
$ dpkg -s vagrant | grep -i ver
Version: 2.2.3+dfsg-1
Ruby-Versions: all
```
Стандартные шаблоны виртуальных машин в Vagrant называются боксами. Список общедоступных боксов для Vagrant может быть найден на [странице поиска боксов](https://app.vagrantup.com/boxes/search).
```console
$ vagrant box add debian/buster64
$ vagrant box add centos/7
```
```console
$ vagrant box list
centos/7        (virtualbox, 1905.1)
debian/buster64 (virtualbox, 10.0.0)
```
### 3. Создание Vagrant-проекта <a name="first_prj"></a>
Сперва необходимо создать диреторию, где будет храниться проект:
```console
$ mkdir -p ~/develop/vagrant-projects/tutorial
$ cd ~/develop/vagrant-projects/tutorial
```
Далее необходимо создать Vagrant-окружение внутри созданной директории:
```console
$ vagrant init debian/buster64
$ vagrant init centos/7
```
Команда `vagrant init` создает в текущей директории файл `Vagrantfile`, в котором описывается тип необходимой для проекта машины, каким образом ее сконфигурировать и какие ресурсы выделить.

Для запуска Vagrant-окружения необходимо выполнить команду:
```console
$ vagrant up
```
Команда `vagrant up` создает, настраивает и запускает виртуальную машину исходя из параметров заданных в `Vagrantfile`. При первом запуске она автоматически скачивает необходимый Vagrant-бокс из репозитория и выделяет соответствующие ресурсы для новой виртуальной машины.
```console
$ vagrant ssh
```
```console
$ vagrant status
```

### 4. Редактирование `Vagrantfile` <a name="vagrantfile"></a>
Базовый Vagrant-файл:
```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "debian/buster64"
end
```

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
    # config.vm.box = "centos/7"

    config.vm.define "web1" do |web|
        web.vm.box = "centos/7"
        web.vm.hostname = "web-srv1"

        config.vm.provider "virtualbox" do |web|
            web.name = "web-server1"
            web.cpus = 1
            web.memory = "1024"
        end

        web.vm.provision "shell", path: "script_centos.sh"

    end

    config.vm.define "web2" do |web|
        web.vm.box = "debian/buster64"
        web.vm.hostname = "web-srv2"

        config.vm.provider "virtualbox" do |web|
            web.name = "web-server2"
            web.cpus = 2
            web.memory = "2048"
        end

        web.vm.provision "shell", path: "script_debian.sh"

    end
end
```
```console
vagrant validate
```


```bash
#!/usr/bin/env bash

# Подготовка системы
yum update -y
yum install -y epel-release
yum install -y htop lshw mc

```

### 5. Ссылки на полезные ресурсы <a name="resources"></a>
[https://www.vagrantup.com](https://www.vagrantup.com) — Официальный сайт Vagrant<br />
[https://www.vagrantup.com/docs/index.html](https://www.vagrantup.com/docs/index.html) — Официальная документация Vagrant<br />
[https://www.vagrantup.com/intro/getting-started/index.html](https://www.vagrantup.com/intro/getting-started/index.html) — Руководство по началу работы<br />
[https://app.vagrantup.com/boxes/search](https://app.vagrantup.com/boxes/search) — Официальный репозиторий box'ов<br />
[https://github.com/iJackUA/awesome-vagrant](https://github.com/iJackUA/awesome-vagrant) — Много полезного по Vagrant<br />
[http://vagrant-lists.github.io/](http://vagrant-lists.github.io/) — Большой список plugin'ов<br />
[https://packer.io](https://packer.io) — Создание box'ов<br />
[https://tinyurl.com/ya97pbys](https://tinyurl.com/ya97pbys) — Статья на Хабре по работе с Packer<br />
[https://github.com/lalbrekht/vagrant/tree/master](https://github.com/lalbrekht/vagrant/tree/master) — шаблон Vagrant-файла<br />
[https://github.com/AnwarYagoub/RHCSA-RHCE-Lab-Environment/blob/master/Vagrantfile](https://github.com/AnwarYagoub/RHCSA-RHCE-Lab-Environment/blob/master/Vagrantfile) —
[https://help.ubuntu.ru/wiki/vagrant](https://help.ubuntu.ru/wiki/vagrant) — Русскоязычная документация на сайте Ubuntu