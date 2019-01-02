# Listes de problèmes connu et leurs Solutions

## Option de Suppression des Mods non fonctionnel
> `Cela signifie que votre Dossier de mods ne correspond plus à l'original crée ( Majuscule / Minuscule )`

> `Verifiez quand dans votre dossier Arma 3 le nom du dossier contenant vos mods correspond bien à celui défini dans les 
>  paramètres du Launcher ( CommunityName )`

## Le launcher affiche une erreur à l'ouverture
> `Cela signifie dans la plupart des cas que vous avez oublier d'upload votre .exe sur la panel`
> `Si l'erreur persiste, vérifiez que vous ayez suivi le tuto à 100% avant de contacter le Support`

## TaskForce Error's
> ![](https://cdn.discordapp.com/attachments/431901495894605824/431901608138244098/6AGzd1F.png)
> `Assurez-vous que le dossier TaskForce n'est pas vide`

## Erreur lors de la création d'un serveur
> ![](https://cdn.discordapp.com/attachments/382262072332779530/466252568587272193/Screenshot_1.png)<br>
> `Veuillez crée le fichier avec la commande :`<br><br>` nano /etc/mysql/conf.d/webpanel_mysql_disable.cnf`<br><br>
> `écrivez ceci à l'intérieur :`<br><br>
`[mysqld]`<br>
`sql_mode="";`<br><br>
> `Sauvegarder avec CTRL+X et faite ensuite cette commande : service restart mysql`