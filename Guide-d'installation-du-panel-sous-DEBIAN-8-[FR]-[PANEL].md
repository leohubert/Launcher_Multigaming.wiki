Pour installer le panel, vous devez vous munir d'un VPS (VIRTUAL PRIVATE SERVER), muni de DEBIAN 8.

VPS recommandé (selon votre modspack): https://www.ovh.com/fr/vps/vps-ssd.xml

Quand vous avez votre VPS, vous pouvez vous y connecter en utilisant une connection SSH. Sur Windows vous pouvez utiliser [PUTTY] (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) ou sur Linux vous pouvez utiliser la commande `ssh`.

Une fois connecté, suivez les étapes suivantes.

1. Copiez cette commande dans le terminal `apt-get update; apt-get upgrade`
2. Copiez cette commande dans le terminal <br>
```
echo "deb http://packages.dotdeb.org jessie all" > /etc/apt/sources.list.d/dotdeb.list
wget -O- https://www.dotdeb.org/dotdeb.gpg | apt-key add - apt update
```
3. Copiez cette commande dans le terminal `apt install php7.0 libapache2-mod-php7.0 php7.0-mysql php7.0-curl php7.0-json php7.0-gd php7.0-mcrypt php7.0-msgpack php7.0-memcached php7.0-intl php7.0-sqlite3 php7.0-gmp php7.0-geoip php7.0-mbstring php7.0-xml php7.0-zip apache2 unzip`
4. Copiez cette commande dans le terminal `apt-get install mysql-server` et suivez le quide d'installation (en anglais).  
5. Copiez cette commande dans le terminal `apt-get install phpmyadmin` et suivez le quide d'installation (en anglais).
6. Editez ce fichier (/etc/apache2/apache2.conf) avec cette commande `sudo nano /etc/apache2/apache2.conf` et cherchez cette ligne:

```
<Directory /var/www/>
  Options Indexes FollowSymLinks
  AllowOverride None
  Require all granted
</Directory>
```
puis éditez la
```
<Directory /var/www/>
  Options Indexes FollowSymLinks
  AllowOverride All
  Require all granted
</Directory>
```
7. Copiez cette commande dans le terminal `a2enmod rewrite`
8. Copiez cette commande dans le terminal `service apache2 restart`
9. Allez dans le dossier `/var/www` et tapez cette command `rm -rf html`
10. Puis, téléchargez le webpanel avec la command `wget https://github.com/MrDarkSkil/Launcher_Multigaming/archive/webpanel.zip; unzip webpanel.zip; mv Launcher_Multigaming-webpanel html`
11. Copiez cette comamnde dans le terminal `chown -R www-data:www-data /var/www/html/games/; chmod -R 777 /var/www/html/configs/;`
12. Dans votre navigateur, rendez-vous sur l'IP de votre VPS et suivez les étapes
13. A l'instant ou vous devrez insérez votre LocalPath il faudra que celui-ci soit au format `games/lenomchoisi`