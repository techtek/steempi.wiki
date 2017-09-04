SteemPi with PHP7, Lighthttp on a Raspberry (1,2,3)
======

The complete Installation process is via the CLI (console). 
Please login, into your pi or open your console. All commands are in `command`

`sudo raspi-config`

- Select: **7. Adcanced Options**
- Select: **A1 Expand Filesystem**
- Select: **Reboot**


Installation
======

`sudo apt-get update`
`sudo apt-get upgrade`

If an upgrade exists, type `Y`


Install lighttpd (Webserver)
------

`sudo apt-get install lighttpd`

Install php7
------

```bash
sudo echo "deb http://httpredir.debian.org/debian stretch main contrib non-free" | tee /etc/apt/sources.list.d/debian-stretch.list
```

`sudo apt-get update -y`

`sudo apt install php7.0 php7.0-fpm php7.0-mbstring -t stretch -y`

`sudo rm /etc/apt/sources.list.d/debian-stretch.list`

`sudo apt-get update -y`


Enable fastcgi and tell Lighttpd where to find PHP.
------
```bash
sudo tee /etc/lighttpd/conf-enabled/php.conf > /dev/null <<EOF
fastcgi.server += (".php" => ((
        "socket" => "/var/run/php/php7.0-fpm.sock"
)))
EOF
```

`sudo lighttpd-enable-mod fastcgi`

`sudo /etc/init.d/lighttpd force-reload`


SteemPi Installation
------

`cd /var/www/html/`

`sudo rm index.lighttpd.html`

`sudo apt-get install git -y`

`sudo git clone https://github.com/techtek/steempi.git .`

`sudo git checkout -b dev origin/dev`

```bash
sudo wget https://raw.githubusercontent.com/composer/getcomposer.org/1b137f8bf6db3e79a38a5bc45324414a6b1f9df2/web/installer -O - -q | sudo php -- --quiet
```

`sudo php composer.phar update`


Set permissions
------

`sudo chown -R www-data:www-data /var/www/html`



Make an update
------

`sudo git fetch`

`sudo git reset --hard origin/dev`

`sudo php composer.phar update`

`sudo chown -R www-data:www-data /var/www/html`
