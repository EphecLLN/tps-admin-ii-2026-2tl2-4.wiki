# TP3 : Sécurisation des VPS
## Objectif :  
L'objectif de ce TP est de sécuriser notre VPS. Pour cela, nous allons utiliser le [guide disponible sur le site d'OVH](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708#aller-plus-loin) (l'hebergeur de notre VPS).

Après avoir sécurisé le VPS, nous pourrons aussi le prendre en main et y mettre un site web statique grâce à Docker.

### étapes a suivre :  
- Mettre à jour le système d’exploitation,
- Modifier le port d’écoute SSH par défaut,
- Créer un utilisateur avec des droits restreints,
- Désactiver l’accès SSH de l’utilisateur root,
- Configurer le pare-feu,
- Installer Fail2ban et le configurer,
- Mise en place de l’authentification SSH par clé,
- Tester l’exemple “Hello World” du TP1,
- Déployer un site web statique dans un container Docker.

***

## Mettre à jour le système d’exploitation :  
Pour faire cela, il suffit juste de faire la commande : `sudo apt upgrade` et `sudo apt update` pour mettre à jour Debian et les app installées.

Mise à jours de Debian : 
<img width="1456" height="475" alt="image" src="https://github.com/user-attachments/assets/9497a52b-e38e-4bb5-82e6-21fa98d8faaf" />

Mise à jours des app : 
<img width="1478" height="382" alt="image" src="https://github.com/user-attachments/assets/22024ee8-1c19-426b-8f50-efff052d0e8e" />

***

## Modifier le port d’écoute SSH par défaut : 
Il est tres important pour la sécurité de notre VPS de changer le port par défaut de SSH car pour s'y connecter il faut donc connaître le bon port ce qui reduit le risque de se faire piraté.

Pour le changé, il faut se rendre dans le fichier de configuration du SSH `sudo nano /etc/ssh/sshd_config`, et modifier la ligne avec `#Port 22` en retirant le commentaire et en mettant un numéro de port disponible (Ex : `Port 5678`)
<img width="1477" height="712" alt="image" src="https://github.com/user-attachments/assets/faa6f7e5-9dae-4ea1-8efb-09ccc16d4b6e" />

apres avoir changé le port, vous devez redémarrer SSH en utilisant la commande `sudo systemctl restart sshd`. essayez de vous connecter en utilisant un autre terminal, sans fermer l'ancien pour s'assurer que tout fonctionne bien.  Maintenant pour se connecter nous devons préciser le port que nous utilisons en ajoutant ` -p le_nouveau_port` (Ex : `ssh moi@1.1.1.1 -p 5678`).

***

## Créer un utilisateur avec des droits restreints : 
Pour des raisons de sécurité, il faut éviter d'utiliser des utilisateurs avec des droits administrateur si nous n'en n'avons pas besoin, car utiliser l'utilisateur **Root** ou un equivalant au quotidien peux être très dangereux en cas de piratage. C'est pour cela que nous allons créé un utilisateur avec des droits restreints.

Pour faire cela, il faut faire `sudo adduser Nom_de_l_utilisateur`, ensuite, entré le mot de passe. apres cela, il demandera plein d'informations qu'on peut passer en appuyant sur **Enter** plusieurs fois.
```
debian@vps-12de907d:~$ sudo adduser userexemple
Adding user `userexemple' ...
Adding new group `userexemple' (1002) ...
Adding new user `userexemple' (1002) with group `userexemple (1002)' ...
Creating home directory `/home/userexemple' ...
Copying files from `/etc/skel' ...
New password:
Retype new password:
passwd: password updated successfully
Changing the user information for userexemple
Enter the new value, or press ENTER for the default
        Full Name []:
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n]
Adding new user `userexemple' to supplemental / extra groups `users' ...
Adding user `userexemple' to group `users' ...
```

Apres l'avoir créé, on peut l'ajouter au groupe docker avec : `sudo usermod -aG docker userexemple`. maintenant, il faut vérifier si on a bien été rajouté au groupe grâce à la commande `groups userexemple` et les différents groupes devraient s'afficher (`userexemple : userexemple docker`).

une fois fait, il faut tester que la connection SSH avec le nouvelle user fonctionne bien.

***

## Désactiver l’accès SSH de l’utilisateur root : 
Pour s'assurer qu'on ne puisse pas se connecter en tant que root sur notre VPS, il est important d'empêché la connection de l'utilisateur **Root** par SSH pour qu'on puisse devenir Root seulement si l'on est deja connecté sous un autres utilisateur.

Pour ce faire, nous allons retourné dans le fichier de configuration du SSH `sudo nano /etc/ssh/sshd_config` et mettre le `PermitRootLogin` sur **no**.
<img width="1472" height="704" alt="image" src="https://github.com/user-attachments/assets/1d2af990-74a1-4a3c-9890-31e9831753dd" />

Puis on redémarrer SSH avec `sudo systemctl restart ssh`. Pensez bien à testé que tout fonctionne avant de vous déconnectés.

***

## Configurer le pare-feu : 

***

## Installer Fail2ban et le configurer : 

***

## Mise en place de l’authentification SSH par clé : 

***

## Tester l’exemple “Hello World” du TP1 : 

***

## Déployer un site web statique dans un container Docker : 