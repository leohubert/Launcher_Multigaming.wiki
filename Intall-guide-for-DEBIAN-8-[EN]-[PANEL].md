For install this panel you need to have a little VPS or more biggest and you need to have DEBIAN 8 on this VPS


Reccomended minimal specs required: https://www.ovh.com/fr/vps/vps-ssd.xml

When you have setup a VPS you can connect to it using SSH. On Windows you can use [PUTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) or on Linux you can just use the `ssh` commands.

Once connected, follow the steps below.

1. Write this command in the terminal `apt-get update; apt-get upgrade`
2. Copiez cette commande dans le terminal <br>
```
echo "deb http://packages.dotdeb.org jessie all" > /etc/apt/sources.list.d/dotdeb.list
wget -O- https://www.dotdeb.org/dotdeb.gpg | apt-key add - apt update
```
3. Copiez cette commande dans le terminal `apt install php7.0 libapache2-mod-php7.0 php7.0-mysql php7.0-curl php7.0-json php7.0-gd php7.0-mcrypt php7.0-msgpack php7.0-memcached php7.0-intl php7.0-sqlite3 php7.0-gmp php7.0-geoip php7.0-mbstring php7.0-xml php7.0-zip apache2 unzip`
4. Write this command in the terminal `apt-get install mysql-server` and follow install page.  
5. Write this command in the terminal `apt-get install phpmyadmin` and follow install page.
6. Edit this file (/etc/apache2/apache2.conf) with this command `sudo nano /etc/apache2/apache2.conf` search this line:

```
<Directory /var/www/>
  Options Indexes FollowSymLinks
  AllowOverride None
  Require all granted
</Directory>
```
edit to
```
<Directory /var/www/>
  Options Indexes FollowSymLinks
  AllowOverride All
  Require all granted
</Directory>
```
7. Write this command in the terminal `a2enmod rewrite`
8. Write this command in the terminal `service apache2 restart`
9. Go to `/var/www` folder and write this command `rm -rf html`
10. Next download the webpanel with this command `wget https://github.com/MrDarkSkil/Launcher_Multigaming/archive/webpanel.zip; unzip webpanel.zip; mv Launcher_Multigaming-webpanel  html`
11. Write this command in the terminal `chown -R www-data:www-data /var/www/html/games/; chmod -R 777 /var/www/html/configs/`
12. In your browser, go to your VPS or other IP and follow the installation steps