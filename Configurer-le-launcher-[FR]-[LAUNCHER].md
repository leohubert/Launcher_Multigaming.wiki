### Avant de faire cela vous devez suivre ce tutoriel !!
https://github.com/MrDarkSkil/Launcher_Multigaming/wiki/Intall-guide-for-DEBIAN-8-%5BFR%5D-%5BPANEL%5D


Pour commencer téléchargez Visual Studio 2017 [https://www.visualstudio.com/fr/](https://www.visualstudio.com/fr/)

Une fois Visul Studio d'installé sur votre PC, télécharger le Launcher Mutligaming [ici](https://github.com/MrDarkSkil/Launcher_Multigaming/releases/tag/v5.0), décompressez le .zip et déplacez vous dedans.
Normalement vous apercevrez plusieurs dossier dont un nommé " Launcher ", déplacez vous dedans et lancez le fichier " LauncherArma3.sln " avec VisualStudio.

Une fois le projet ouvert cherchez le fichier "Program.cs" [Link to this file ](https://github.com/MrDarkSkil/Launcher_Multigaming/blob/master/LauncherArma3/LauncherArma3/Program.cs) et éditez le.

```c#
/* GENERAL OPTIONS */

string communityName = "Emodyz";  /* Your serverName */
string apiUrl = "http://ipdevotrepanel/"; /* Link to API launcher Arma 3 */

bool modDev = true; /* enable or disable modDev */

```
Vous devez changer ces trois variables.
La variable "communityName" c'est le nom de votre communauté ;)
La variable "apiUrl" est très importante, c'est grâce à celle ci que le launcher va pouvoir se connecter au panel, changez sa valeur par "http://ipdevotrepanel/"
Le "modeDev" sert à désactiver la vérification automatique des mises à jours du launcher à son lancement. 

Une fois le tout configuré, n'oubliez pas de changer les logos qui se trouve sur le launcher ;)
puis compilez le tout.

Une fois compiler, n’oubliez pas d'upload le launcher depuis le panel dans l'onglet "Settings", si il y a une erreur uploadez la grâce à FileZilla, dans le dossier "/var/www/html/games/launcher/" et renomer votre launcher en "launcher.exe"