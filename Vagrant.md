# Vagrant

### Общие сведения
Vagrant — это простой и удобный в использовании инструмент, позволяющий легко управлять виртуальными машинами из командной строки.
Vagrant из коробки поддерживает VirtualBox, Hyper-V, Docker, а также имеет возможность управлять другими типами машин, как например VMWare или Amazon EC2, с помощью других так называемых [провайдеров](https://www.vagrantup.com/docs/providers/).


### Установка в Debian 10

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

### Ссылки на полезные ресурсы
[https://www.vagrantup.com](https://www.vagrantup.com) — Официальный сайт Vagrant<br />
[https://www.vagrantup.com/docs/index.html](https://www.vagrantup.com/docs/index.html)— Официальная документация Vagrant<br />
[https://app.vagrantup.com/boxes/search](https://app.vagrantup.com/boxes/search) — Официальный репозиторий box'ов<br />
[https://github.com/iJackUA/awesome-vagrant](https://github.com/iJackUA/awesome-vagrant) — Много полезного по Vagrant<br />
[http://vagrant-lists.github.io/](http://vagrant-lists.github.io/) — Большой список plugin'ов<br />
[https://packer.io](https://packer.io) — Создание box'ов<br />
[https://tinyurl.com/ya97pbys](https://tinyurl.com/ya97pbys) — Статья на Хабре по работе с Packer<br />
[https://github.com/lalbrekht/vagrant/tree/master](https://github.io/lalbrekht/vagrant/tree/master) — шаблон Vagrant-файла<br />
[https://github.com/AnwarYagoub/RHCSA-RHCE-Lab-Environment/blob/master/Vagrantfile](https://github.com/AnwarYagoub/RHCSA-RHCE-Lab-Environment/blob/master/Vagrantfile) — 