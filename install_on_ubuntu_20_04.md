# Installation on Ubuntu 20.04

## install system packages

```
curl -fsSL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```


```
sudo apt install apache2 imagemagick libapache2-mod-php git mongodb mongodb-clients php-curl php-gd php-imagick php-intl php-mongodb php-tidy php-cli php-xml php-mbstring php-mysql php-zip varnish nodejs
```

```
sudo npm install -g less
sudo ln -s /usr/bin/node /usr/bin/nodejs
sudo ln -s /usr/lib/node_modules /usr/local/lib/node_modules
```

## install Composer v.2.2

See https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-20-04-fr

**WARNING** versions greater than 2.2.x will **not** work; when running `php composer-setup.php` use for ex. `--version=2.2.9` switch to install a compatible version.

## configure Apache

```
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### create virtualhost

```
sudo ln -s /PATH/TO/plantnet-publish /var/www/publish
```

Create a simple VirtualHost in `/etc/apache2/sites-available/001-publish.conf` on this model
```
<VirtualHost *:80>
        ServerName publish.plantnet.org
        ServerAdmin webmaster@localhost
        ServerSignature off

        DocumentRoot /var/www/publish/web

        ErrorLog ${APACHE_LOG_DIR}/publish_error.log
        CustomLog ${APACHE_LOG_DIR}/publish_access.log combined
</VirtualHost>
```

```
sudo a2ensite 001-publish.conf
sudo systelctl restart apache2
```

### adjust permissions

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
mkdir -p web/media/cache
sudo chgrp -R www-data web/media
```

```
composer install
```

### check Symfony config
```
php app/check.php
```

## restore prod data from Bourgeais

### on Bourgeais: dump mongodb databases

```
mkdir mongodb-dump
cd mongodb-dump
/opt/mongodb-linux-x86_64-2.4.3/bin/mongodump -o . -v
```
(or use `mongodump -o . -d database_name` to dump a single base; you'll need at least: `publish_prod` and one project database like `publish_prod_adventilles`)

### on new machine: restore mongodb databases

Get dump data from Bourgeais using `sftp`.

Restore databases using [restore-mongodb2-dumps.sh](https://github.com/plantnet/plantnet-publish/blob/master/restore-mongodb2-dumps.sh)

### on new machine: copy media

Copy the following data from Bourgeais using `sftp`:
 * `/opt/www/org.plantnet-project.publishv2/prod/shared/web/banners/` to `plantnet-publish/web/banners`
 * `/opt/www/org.plantnet-project.publishv2/prod/shared/web/uploads/` to `plantnet-publish/web/uploads`

## finalize installation

### edit config

edit `app/config/parameters.yml`
set `mdb_base` to `publish_prod`

### create superuser if needed
```
php app/console fos:user:create
php app/console fos:user:promote admin ROLE_SUPER_ADMIN
```

### generate assets
```
php app/console assets:install --symlink
php app/console assetic:dump --env=prod
```

### clear cache

```
php app/console cache:clear --env=prod
```

### fix a few permissions
```
sudo chown www-data:www-data -R web/banners
sudo chown www-data:www-data web/uploads
sudo chown www-data:www-data src/Plantnet/DataBundle/Resources
```
### increase PHP memory and execution time limits for exports and geo search
edit `web/.htaccess`
```
php_value memory_limit 2048M
php_value max_execution_time 300
```

## done

Ready to run
