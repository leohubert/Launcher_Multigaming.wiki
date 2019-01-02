Pour installer le panel, vous devez vous munir d'un VPS (VIRTUAL PRIVATE SERVER), muni de DEBIAN 9.x.

VPS recommandé (selon votre modspack): https://www.ovh.com/fr/vps/vps-ssd.xml

Quand vous avez votre VPS, vous pouvez vous y connecter en utilisant une connection SSH.<br />
Sur Windows vous pouvez utiliser [PUTTY] `http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html` <br />
Sur Linux vous pouvez utiliser la commande `ssh`.

Une fois connecté, suivez les étapes suivantes.

1. Copiez cette commande dans le terminal `apt update; apt upgrade`
2. Passont à l'installation de MYSQL Serveur, pour des besoins technique nous allons installer la version 5.7.<br />
2.1 Copiez cette commande dans le terminal `cd /tmp` <br />
2.2 Copiez cette commande dans le terminal `wget https://dev.mysql.com/get/mysql-apt-config_0.8.11-1_all.deb` <br />
2.3 Copiez cette commande dans le terminal `sudo dpkg -i mysql-apt-config*` et choisissez Mysql 5.7 puis **OK** <br />
2.4 Copiez cette commande dans le terminal `apt update`
3. Copiez cette commande dans le terminal `apt install apache2 unzip php7.0 php7.0-mysql php7.0-curl git`<br />
3.1 Copiez cette commande dans le terminal `apt install mysql-server`
4. Copiez cette commande dans le terminal `apt install phpmyadmin` et suivez le quide d'installation (en anglais).<br />
4.1 Copiez cette commande dans le terminal `apt install libfcgi-dev libfcgi0ldbl libjpeg62-turbo-dev libmcrypt-dev libssl-dev libc-client2007e libc-client2007e-dev libxml2-dev libbz2-dev libcurl4-openssl-dev libjpeg-dev libpng-dev libfreetype6-dev libkrb5-dev libpq-dev libxml2-dev libxslt1-dev`
5. Editez ce fichier (/etc/apache2/apache2.conf) avec cette commande `sudo nano /etc/apache2/apache2.conf` et cherchez cette ligne:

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
6. Copiez cette commande dans le terminal `a2enmod rewrite`
7. Copiez cette commande dans le terminal `service apache2 restart`
8. Copiez cette commande dans le terminal `rm -rf /var/www/html`
9. Puis, téléchargez le webpanel avec la command <br /> `cd /var/www && git clone https://github.com/MrDarkSkil/Launcher_Multigaming.git -b webpanel html` <br />
Ou pour la Bêta<br />
`cd /var/www && git clone https://github.com/MrDarkSkil/Launcher_Multigaming.git -b webpanel-test html`
10. Copiez cette comamnde dans le terminal `chown -R www-data:www-data /var/www/html/games/; chmod -R 777 /var/www/html/configs/;`
11. Dans votre navigateur, rendez-vous sur l'IP de votre VPS et suivez les étapes