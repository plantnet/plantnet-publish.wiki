# Installation on Ubuntu 20.04

## install system packages

```
curl -fsSL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```


```
sudo apt install apache2 imagemagick libapache2-mod-php git mongodb mongodb-clients php-curl php-gd php-imagick php-intl php-mongodb php-tidy php-cli php-xml php-mbstring php-mysql varnish nodejs
```

```
sudo npm install -g less
sudo ln -s /usr/bin/node /usr/bin/nodejs
sudo ln -s /usr/lib/node_modules /usr/local/lib/node_modules
```

## install Composer

See https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-20-04-fr

## configure Apache

```
sudo a2enmod rewrite
sudo systemctl restart apache2
```

```
sudo adduser admin www-data
```
log out / log in again

## install and configure app

```
git clone https://github.com/plantnet/plantnet-publish
cd plantnet-publish
```

```
mkdir app/cache && chmod 777 app/cache && sudo chgrp www-data app/cache && sudo chmod g+s -R app/cache
mkdir app/logs && chmod 777 app/logs && sudo chgrp www-data app/logs && sudo chmod g+s -R app/logs
```

```
composer install
```

### check Symfony config
```
php app/check.php
```

## restore prod data

### create superuser if needed
```
php app/console fos:user:create
php pp/console fos:user:promote admin ROLE_SUPER_ADMIN
```