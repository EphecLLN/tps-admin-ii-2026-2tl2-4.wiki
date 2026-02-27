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

## Mettre à jour le système d’exploitation :  
Pour faire cela il suffit juste de faire la commande : `sudo apt upgrade` et `sudo apt update` pour mettre a jour debian et les app installés.  
Mise a jours de debian : 
<img width="1456" height="475" alt="image" src="https://github.com/user-attachments/assets/9497a52b-e38e-4bb5-82e6-21fa98d8faaf" />
Mise a jours des app : 
<img width="1478" height="382" alt="image" src="https://github.com/user-attachments/assets/22024ee8-1c19-426b-8f50-efff052d0e8e" />
