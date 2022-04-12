# Installation on Ubuntu 20.04

## prepare system

```sh
sudo adduser admin www-data
```
log out / log in again

## install system packages

```sh
curl -fsSL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```


```sh
sudo apt install apache2 imagemagick libapache2-mod-php git mongodb mongodb-clients php-curl php-gd php-imagick php-intl php-mongodb php-tidy php-cli php-xml php-mbstring php-mysql varnish nodejs
```

```sh
sudo npm install -g less
```

## install Composer

See https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-20-04-fr

## configure Apache

```sh
sudo a2enmod rewrite
sudo systemctl restart apache2
```

## install and configure app
