# **TP3 : Sécurisation des VPS**

**Bonus :**

Pour me connecter j'ai utilisé PUTTY

<img width="586" height="533" alt="image" src="https://github.com/user-attachments/assets/b4a261f5-34e6-42b3-a154-0b1aea5d45e8" />



## **1. Mise en oeuvre de la procédure de sécurisation proposée par OVH**

**•	Mettre à jour le système d’exploitation**

       sudo apt update

<img width="785" height="340" alt="image" src="https://github.com/user-attachments/assets/c4e139d8-0246-453a-ac00-392afaa98bd6" />


**Modifier le port d’écoute SSH par défaut. Cela vous amènera à modifier la configuratiion du serveur SSH : vous verrez que cela est similaire à ce que vous avez fait au premier semestre dans les TP Admin**

<img width="758" height="138" alt="image" src="https://github.com/user-attachments/assets/fd5f929c-a152-4a59-88e1-74acbbbd2395" />


     ssh-keygen -t ed25519 -C "ovh-key"
     ssh-copy-id debian@91.134.138.162
     sudo nano /etc/etc/ssh/sshd_config
     port 55555
     sudo ufw allow 55555/tcp
     sudo ufw enable


<img width="926" height="156" alt="image" src="https://github.com/user-attachments/assets/be566bba-d625-4626-86ab-0593b50b2c3c" />


**•	Créer un utilisateur avec des droits restreints : vous travaillerez au quotidien de préférence à partir de cet utilisateur (principe du moindre privilège). Notes :**

**Ajoutez ce nouvel utilisateur au groupe “docker” pour vous faciliter la vie par la suite.**

     sudo adduser tim

     sudo usermod -aG sudo tim

     sudo usermod -aG docker tim


**Vérifiez bien que ce nouvel utilisateur peut se connecter en SSH avant d’effectuer l’étape suivante!**

    groups tim

<img width="430" height="47" alt="image" src="https://github.com/user-attachments/assets/6452b6ba-7d1d-4ea9-9d3e-c320027fe9d3" />


**Désactiver l’accès SSH de l’utilisateur root**


        sudo nano/etc/ssh/sshd_config

        PermitRootLogin no



**•	Configurer le pare-feu : dans un premier temps, contentez-vous de laisser passer le traffic vers votre port SSH et vers les ports DNS. Nous rajouterons d’autres ports par après. Note : Le tutoriel OVH propose d’utiliser iptables, mais n’hésitez pas à lui préférez ufw, qui est nettement plus facile d’utilisation.**
**Utilisez nmappour vérifier que votre pare-feu fonctionne et qu’il n’y a pas de ports non nécessaires encore accessibles.**

     sudo ufw default deny incoming

     sudo ufw default allow outgoing

     sudo ufw allow 55555/tcp

     sudo ufw allow 53/tcp

     sudo ufw allow 53/udp

     sudo ufw enable

     Test

      sudo ufw status numbered

<img width="663" height="243" alt="image" src="https://github.com/user-attachments/assets/607e694e-80e4-4b51-b9c0-e1c03181fab2" />


**Netstat peut également vous être utile pour identifier des services qui tournent de manière superflues : une fois identifiés, si vous êtes sûr qu’ils sont inutiles, vous pouvez les éteindre.**

          sudo ss -tupan
	
**Eteindre**

	  sudo systemctl stop apache2
  
	  sudo systemctl disable apache2
 


**•	Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH. Vous rajouterez ultérieurement d’autres services au fur et à mesure de leur mise en place.**
**Les deux dernières étapes listées dans le tutoriel ne seront pas réalisables car vous n’avez pas accès à l’interface de gestion OVH. Elles ne sont donc pas reprises ici.**

     sudo apt update

     sudo apt install fail2ban -y

<img width="667" height="143" alt="image" src="https://github.com/user-attachments/assets/1385fbd6-3bec-4e8a-b147-d59072bef84c" />


### _**Activer sécurité ban 10 min**_
  
     sudo nano /etc/fail2ban/jail.local

<img width="230" height="264" alt="image" src="https://github.com/user-attachments/assets/d0d38536-e707-4dd9-b048-4b9e9c5a17d6" />


      [DEFAULT]
      bantime  = 10m
      findtime = 10m
      maxretry = 3
      backend  = systemd

      [sshd]
      enabled = true
      port    = 55555


     sudo systemctl restart fail2ban

     sudo systemctl status fail2ban


<img width="1862" height="307" alt="image" src="https://github.com/user-attachments/assets/a2ca3557-68b5-47c2-b7ee-74943fd3cba6" />


**Mise en place de l'authentification par clé Ssh et désactivation de l'authentification par mot de passe.**

**C'est une technique qui est importante de maîtriser. A nouveau, nous nous basons sur la documentation OVH, en suivant du tutoriel, créer et utiliser des clés ssh.**



**Génération de la clé sur Windows (PowerShell)**

    ssh-keygen -t ed25519 -C "tp3-windows"


**Clés créées dans :**

      C:\Users\Utilisateur\.ssh\id_ed25519

      C:\Users\Utilisateur\.ssh\id_ed25519.pub


**Copie de la clé publique sur le VPS**

**Commande utilisée :**



     type C:\Users\Utilisateur\.ssh\id_ed25519.pub | ssh -p 55555 debian@91.134.138.162 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >>~/.ssh/authorized_keys && chmod 600~/.ssh/authorized_keys"


**La clé publique est ajoutée dans :**

    /home/debian/.ssh/authorized_keys


**Vérification sur le VPS**

     cat /home/debian/.ssh/authorized_keys


**On voit bien la clé :**

     ssh-ed25519 AAAA...



**Test de connexion sans mot de passe**

     ssh -p 55555 debian@91.134.138.162

**Connexion réussie sans mot de passe.**


**Désactivation du mot de passe côté serveur**

**Modification du fichier :**

<img width="307" height="34" alt="image" src="https://github.com/user-attachments/assets/fbd86388-9fd3-42b0-ace5-99c4e31dcc2f" />


**Paramètres appliqués :**

     PasswordAuthentication no

     PubkeyAuthentication yes

     PermitRootLogin no


**Puis redémarrage :**

     sudo systemctl restart ssh

**Vérification finale**
**Test forcé par mot de passe :**

     ssh -p 55555 debian@91.134.138.162 -o PreferredAuthentications=password

<img width="1180" height="48" alt="image" src="https://github.com/user-attachments/assets/946a99fc-3cf1-4728-8c93-dff0b1954b40" />


**Résultat :**

Permission denied (publickey).

L’authentification par mot de passe est bien désactivée.

## **Configuration PuTTYGEN (clé au format .ppk)**

**Génération d’une clé PuTTY :**

	Type : EdDSA

	Format : Ed25519


**Sauvegarde :**

     C:\Users\Utilisateur\.ssh\putty_new.ppk

Ajout de la clé publique générée dans :

     /home/debian/.ssh/authorized_keys


**Configuration PuTTY :**

•	Host : 91.134.138.162

•	Port : 55555

•	Username : debian

•	Private key : putty_new.ppk

Ajout du nom utilisateur dans Putty puis DATA

<img width="545" height="294" alt="image" src="https://github.com/user-attachments/assets/7aca9d67-0cb0-4611-bd69-deb77f654399" />

Ajout de la clé privé dans Putty

<img width="526" height="407" alt="image" src="https://github.com/user-attachments/assets/c36c5447-750a-46fe-a131-1f889e75bbbe" />


**Résultat :**
Connexion réussie sans mot de passe. 

C'est la clé qui fait office de verouillage.

<img width="814" height="370" alt="image" src="https://github.com/user-attachments/assets/4b1e85e1-2059-4039-84b6-955e609ab64d" />


### **Désactiver le ,mdp**

     sudo nano /etc/ssh/sssh_config.d/50-cloud-init.conf
      
     PasswordAuthentication yes NO

     sudo systemctl restart ssh




## **3. Prise en main du VPS**

**Une fois l’accès à votre VPS sécurisé, vous pouvez commencer à l’utiliser.**
**•	Docker est normalement pré-installé sur le VPS : vérifiez-le par exemple en testant l’exemple “Hello World” du TP1.**

      docker --version

<img width="397" height="42" alt="image" src="https://github.com/user-attachments/assets/a0bc29fa-f6a9-4b65-88da-626e9d14af26" />

      docker run hello-world

<img width="1049" height="521" alt="image" src="https://github.com/user-attachments/assets/9bb9ba30-5233-4d5a-808b-4cfcaebc9ad9" />


**Ensuite, deployer un site web dans un container Docker,le site doit étre joignable avec l'IP du VPS.**


     docker run -d --name web -p 80:80 nginx

     sudo ufw allow 80/tcp

**Test**

     sudo ufw status

     docker ps
  
      curl -I http://localhost/

      http://91.134.138.162/

**Le serveur tourne sur localhost**

<img width="550" height="206" alt="image" src="https://github.com/user-attachments/assets/1a572f0a-3783-4dd9-ac03-5feaa716c4a6" />

**Le site par défault focntionne**

<img width="533" height="184" alt="image" src="https://github.com/user-attachments/assets/abeb5d41-b977-4aec-8ae6-4c085cee912b" />


### **Modification du site**

     mkdir ~/mon_site

     nano ~/mon_site/index.html

     <h1>TP3 - VPS Timothée </h1>

     <p>Docker + Nginx fonctionnent correctement.</p>


<img width="398" height="143" alt="image" src="https://github.com/user-attachments/assets/7a8b8ef8-4038-49e5-8478-04c05488955c" />


     docker stop web

     docker rm web

     docker run -d -p 80:80 --name web -v ~/mon_site:/usr/share/nginx/html nginx


<img width="1262" height="64" alt="image" src="https://github.com/user-attachments/assets/c02a6b0a-a271-45de-a155-fbf2dd08bd27" />


Nous avons utilisé un petit peu l'IA dans le but de nous débloquer à certain moment dans le TP.
