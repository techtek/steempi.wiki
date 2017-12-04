How to install SteemPi on an Ubuntu system
or
How to install SteemPi as developer
======


## First of all, you need:

- Running Apache / NGINX (or another Webserver)
- PHP (PHP 7 is prefered)
- GIT

For PHP 7 you need
- php7.0-mbstring

```bash
sudo apt-get install php-mbstring php7.0-mbstring php-gettext libapache2-mod-php7.0
```

```bash
sudo systemctl restart apache2
```

## 1. Checkout the repository

```bash
git clone git@github.com:techtek/steempi.git .
or
git clone http://github.com/techtek/steempi .
```


## 2. Download Composer (PHP Package Manager)

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

```bash
php -r "if (hash_file('SHA384', 'composer-setup.php') === '544e09ee996cdf60ece3804abc52599c22b1f40f4323403c44d44fdfdd586475ca9813a858088ffbc1f233e9b180f061') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```bash
```bash
php composer-setup.php
```
```bash
php -r "unlink('composer-setup.php');"
```

```bash
php composer.phar update
```


## 3. Creating Settings

```bash
mkdir etc/
```

Create Configuration:

```bash
nano etc/conf.ini.php
```

and copy the following content to conf. ini. php:

```bash
;<?php exit; ?>

[steempi]
language = "en_EN"
modulesOrder = "feed,dtube,spectacles,steemstream,steemsupply,discord,WhaleSonar,Steemitpond,stats,issLive,bitcoinexplorer,duckduckgo,MontereyBayAquarium,openhab,raspberrypiorg,tedcom,settings"

[steemit]
username = ""

[modules]
feed = 1
issLive = 0
settings = 1
stats = 1
Steemitpond = 1
WhaleSonar = 1
discord = 1
bitcoinexplorer = 0
dtube = 1
duckduckgo = 0
MontereyBayAquarium = 0
openhab = 0
raspberrypiorg = 0
spectacles = 1
steemstream = 1
steemsupply = 1
tedcom = 0
```

## 4. Then run an update

```bash
sudo ./steempi update
```
