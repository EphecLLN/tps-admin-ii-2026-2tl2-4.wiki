# **TP3 : Sécurisation des VPS**

**Bonus :**

Pour me connecter j'ai utilisé PUTTY

<img width="586" height="533" alt="image" src="https://github.com/user-attachments/assets/b4a261f5-34e6-42b3-a154-0b1aea5d45e8" />



**1. Mise en oeuvre de la procédure de sécurisation proposée par OVH**
**•	Mettre à jour le système d’exploitation**

sudo apt update

**Modifier le port d’écoute SSH par défaut. Cela vous amènera à modifier la configuratiion du serveur SSH : vous verrezque cela est similaire à ce que vous avez fait au premier semestre dans les TP Admin**

ssh-keygen -t ed25519 -C »ovh-key » MODIFIER GUILLEMET

ssh-copy-id [debian@91.134.138.162](mailto:debian@91.134.138.162)

sudo nano /etc/ssh/sshd_config

port 55555

sudo ufw allow 55555/tcp

sudo ufw enable



**•	Créer un utilisateur avec des droits restreints : vous travaillerez au quotidien de préférence à partir de cet utilisateur (principe du moindre privilège). Notes :**
	**Ajoutez ce nouvel utilisateur au groupe “docker” pour vous faciliter la vie par la suite.**

sudo adduser tim

sudo usermod -aG sudo tim

sudo usermod -aG docker tim


**	Vérifiez bien que ce nouvel utilisateur peut se connecter en SSH avant d’effectuer l’étape suivante!**

groups tim

**Désactiver l’accès SSH de l’utilisateur root**

sudo nano /etc/ssh/sshd_config

PermitRootLogin no



**•	Configurer le pare-feu : dans un premier temps, contentez-vous de laisser passer le traffic vers votre port SSH et vers les ports DNS. Nous rajouterons d’autres ports par après. Note : Le tutoriel OVH propose d’utiliser iptables, mais n’hésitez pas à lui préférez ufw, qui est nettement plus facile d’utilisation.**
**o	Utilisez nmappour vérifier que votre pare-feu fonctionne et qu’il n’y a pas de ports non nécessaires encore accessibles.**

sudo ufw default deny incoming

sudo ufw default allow outgoing

sudo ufw allow 55555/tcp

sudo ufw allow 53/tcp

sudo ufw allow 53/udp

sudo ufw enable

Test

sudo ufw status numbered



**	netstatpeut également vous être utile pour identifier des services qui tournent de manière superflues : une fois identifiés, si vous êtes sûr qu’ils sont inutiles, vous pouvez les éteindre.**

sudo ss -tupan
	
	Eteindre 

	sudo systemctl stop apache2

	sudo systemctl disable apache2







**•	Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH. Vous rajouterez ultérieurement d’autres services au fur et à mesure de leur mise en place.**
**Les deux dernières étapes listées dans le tutoriel ne seront pas réalisables car vous n’avez pas accès à l’interface de gestion OVH. Elles ne sont donc pas reprises ici.**

sudo apt update

sudo apt install fail2ban -y

### _**Activer sécurité ban 10 min**_

sudo nano /etc/fail2ban/jail.local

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




**2. Mise en place de l’authentification SSH par clé**
**En plus des contre-mesures proposées dans le tutoriel ci-dessus, nous vous demandons également de mettre en place l’authentification par clé pour SSH, et de désactiver l’authentification par mot de passe, afin de renforcer la sécurité. L’utilisation de clés SSH est fréquente dans le cadre de l’administration de serveurs, c’est donc une technique qu’il est important de maîtriser.**
**A nouveau, nous nous baserons sur la documentation OVH, en suivant leur tutoriel [Créer et utiliser des clés SSH](https://help.ovhcloud.com/csm/fr-dedicated-servers-creating-ssh-keys?id=kb_article_view&sysparm_article=KB0043385#ajouter-des-cles-ssh-a-votre-serveur). Vous pouvez vous arrêter avant l’étape impliquant la gestion de clés dans l’espace client, puisque vous n’avez pas accès à ce dernier.**


**Génération de la clé sur Windows (PowerShell)**

ssh-keygen -t ed25519 -C "tp3-windows"


**Clés créées dans :**

C:\Users\Utilisateur\.ssh\id_ed25519

C:\Users\Utilisateur\.ssh\id_ed25519.pub



** Copie de la clé publique sur le VPS**

**Commande utilisée :**

type C:\Users\Utilisateur\.ssh\id_ed25519.pub | ssh -p 55555 debian@91.134.138.162 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"


**La clé publique est ajoutée dans :**

/home/debian/.ssh/authorized_keys


** Vérification sur le VPS**

cat /home/debian/.ssh/authorized_keys


**On voit bien la clé :**

ssh-ed25519 AAAA...



**Test de connexion sans mot de passe**

ssh -p 55555 debian@91.134.138.162

Connexion réussie sans mot de passe.



**Désactivation du mot de passe côté serveur**

**Modification du fichier :**

sudo nano /etc/ssh/sshd_config


**Paramètres appliqués :**

PasswordAuthentication no

PubkeyAuthentication yes

PermitRootLogin no


**Puis redémarrage :**

sudo systemctl restart ssh

**Vérification finale**
**Test forcé par mot de passe :**

ssh -p 55555 debian@91.134.138.162 -o PreferredAuthentications=password


**Résultat :**

Permission denied (publickey).

L’authentification par mot de passe est bien désactivée.

 Configuration **PuTTYGEN **(clé au format .ppk)

Génération d’une clé PuTTY :

	Type : EdDSA

	Format : Ed25519


**Sauvegarde :**

C:\Users\Utilisateur\.ssh\putty_new.ppk

Ajout de la clé publique générée dans :

/home/debian/.ssh/authorized_keys

Configuration PuTTY :

•	Host : 91.134.138.162

•	Port : 55555

•	Username : debian

•	Private key : putty_new.ppk

**Résultat :**
Connexion réussie sans mot de passe.

### **Désactiver le ,mdp**
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
PasswordAuthentication yes NO
sudo systemctl restart ssh




**3. Prise en main du VPS**
**Une fois l’accès à votre VPS sécurisé, vous pouvez commencer à l’utiliser.**
**•	Docker est normalement pré-installé sur le VPS : vérifiez-le par exemple en testant l’exemple “Hello World” du TP1.**

docker –version

docker run hello-world


**•	Ensuite, essayez de déployer un site web statique dans un container Docker, et faites en sorte de que ce site web soit joignable publiquement, en utilisant l’adresse IP de votre VPS.**

docker run -d --name web -p 80:80 nginx

sudo ufw allow 80/tcp

**Test**

sudo ufw status

docker ps

curl -I http://localhost/

http://91.134.138.162/
   
<img width="533" height="184" alt="image" src="https://github.com/user-attachments/assets/abeb5d41-b977-4aec-8ae6-4c085cee912b" />

<img width="398" height="143" alt="image" src="https://github.com/user-attachments/assets/7a8b8ef8-4038-49e5-8478-04c05488955c" />


Modification du site

mkdir ~/mon_site

nano ~/mon_site/index.html

<h1>TP3 - VPS Timothée </h1>

<p>Docker + Nginx fonctionnent correctement.</p>


docker stop web

docker rm web

docker run -d -p 80:80 --name web -v ~/mon_site:/usr/share/nginx/html nginx