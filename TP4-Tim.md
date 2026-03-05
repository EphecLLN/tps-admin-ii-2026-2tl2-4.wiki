# **TP4 : Mise en place et sécurisation du DNS public**

## **Introduction**

A présent que vous disposez de ressources matérielles permettant l’hébergement de services publics, nous allons pouvoir commencer la mise en place de ces derniers au bénéfice de l’entreprise fictive WoodyToys. Nous allons démarrer par un service essentiel : un serveur de nom pour la zone DNS publique de l’entreprise. En effet, c’est grâce à lui que les autres services pourront être rendus disponibles aux utilisateurs. Nous verrons également comment le sécuriser, et mettrons notamment en place le DNSSEC pour authentifier les ressources records

## **1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS**

**1.1. Préparation**

Pour commencer, définissez ensemble votre cadre de travail sur vos VPS :

**Quelle sera votre hiérarchie de répertoires?**

Nous vous conseillons de vous définir un utilisateur unix non privilégié avec lequel tout le groupe pourra travailler (vous pouvez l’associer à plusieurs clés publiques pour l’accès). Pour vous faciliter la vie et éviter de taper un mot de passe root à chaque commande docker, ajoutez cet utilisateur au groupe docker.

**Creation de l'utilisateur user et des fichiers**

     sudo adduser user

     sudo usermod -aG docker user

     su - user

     mkdir -p ~/dns/conf ~/dns/zones

**Voir les utilisateurs**

<img width="330" height="41" alt="image" src="https://github.com/user-attachments/assets/246e882d-8703-4308-84a7-c9c251b47e0b" />

**Voir les fichiers crée**

<img width="379" height="105" alt="image" src="https://github.com/user-attachments/assets/816fd862-0366-45d8-97fb-0bd61c019df8" />

**Quelle structure allez-vous donner au repository et au wiki ?**

Dans ce dossier tps-admin-ii-2026-2tl2-4, avec le compte user, je crée un dossier dns avec dedans un dossier conf et zones

     mkdir -p dns/conf dns/zones

## **Méthode de configuration**

**Quelle procédure de gestion des configurations votre groupe a-t’il choisi ?**


J'ai choisit d'utiliser pour la mise en place, des Bind Mount car cette méthode permet aprés un redémarage du conteneur de voir les modofications sur le VPS

Pour la mise en production nous allons utiliser un Dockerfile

Pour la maintenance nous allons utilisez un Bind Mount

## **Nom de domaine**

Pour pouvoir disposer d’un DNS public, il faut avant tout disposer d’un nom de domaine. Nous utiliserons comme domaine parent le domaine ephec-ti.be, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : [l|m][1|2]-[#groupe].ephec-ti.be. Par exemple, le groupe 2TL1-1 disposera du nom de domaine l1-1.ephec-ti.be.

     touch dns/conf/named.conf

     touch dns/zones/db.l2-4.ephec-ti.be

Puis on commit :

     git add .

     git commit -m "Creation de fichers"

     git push

     git pull





## **1.2. Mise en place du serveur autoritaire**

## **1.2.1 Premier test du container**

Voici la commande Docker à utiliser pour démarer un container Bind destiné à devenir serveur autoritaire.

     docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        internetsystemsconsortium/bind9:9.18

**Cette commande va mapper les ports DNS du container sur les ports 53 du VPS.**

**Testez-le depuis votre VPS :**

Ca ne marche pas, il faut ajouter cette commande

      sudo apt update && sudo apt install dnsutils -y

On teste avec :

      dig @localhost www.google.com

<img width="836" height="433" alt="image" src="https://github.com/user-attachments/assets/65ac5d3e-3400-4267-bbb1-80b9d9250593" />

**Qu’observez-vous comme comportement pré-défini dans ce serveur Bind? Indiquez vos observations et vos conclusions.**

J'observe que le statut est serfail et answer et vide. Donc le serveur est installé mais sécurisé part défaut. Le serveur est bien joignable par le port 53 mais n'a aucune donnée.





## **1.2.2. Configuration du mode autoritaire**

La résolution de noms n’est pas le mode souhaité pour notre container, puisque nous voulons un serveur de noms pour notre zone. Notre serveur DNS doit plutôt être configuré avec les fonctionnalités suivantes :

Interdiction de la récursion et de la mise en cache
Requêtes acceptées depuis tout l’Internet (nous souhaitons définir une zone publique)
Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser.
Nous n’avons actuellement qu’un seul serveur autoritaire (serveur primaire). Il faut donc désactiver le transfert de zone puisqu’il n’y a pas de serveur secondaire.

Voici un exemple de fichier named.confqui remplit ce cahier des charges :

options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "<your-zone>.ephec-ti.be." {
  type master;
  file "/etc/bind/<yourzone>.zone";
  allow-transfer {
    none;
  };
};

**Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre?**

Nous pouvons bloqué les recgerhces sur internet avec le phénoméne de récursion : recursion no

Accepter les qyestions : allow-querry

Le serveur est le chef de la zone : type master

**Pourquoi interdit-on la récursion ?**

On l'interdit pour la sécurité pour pas que le serveur cerhce des sites qui pourrait attaquer le réseau.

**Devez-vous configurer une zone inverse pour votre sous-domaine ? Pourquoi ?**

Nous ne devons pas configurer une zone inverse car l'IP appartient à OVH, donc c'est eux qui gére.

**Fichier du VPS : dans dns/conf/named.conf**

options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-4.ephec-ti.be" {
  type master;
  file "/etc/bind/db.l2-4.ephec-ti.be";
  allow-transfer {
    none;
  };
};

**Pour tester :**

dig @localhost www.l2-4.ephec-ti.be

<img width="1172" height="491" alt="image" src="https://github.com/user-attachments/assets/bc73bce6-b89a-4727-ad32-18a639ea9a27" />

**Ensuoite dans le fichier dans /zones/db.l2-4.ephec-ti.be ont met l'IP :**

**Voici le code :**

<img width="592" height="263" alt="image" src="https://github.com/user-attachments/assets/161e4442-10f6-4980-a291-d3231ab31bc5" />

**On supprimee l'ancien container :**

docker rm -f dns :

     docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        --mount type=bind,source=<host directory>/named.conf,target=/etc/bind/named.conf \
        --mount type=bind,source=<hostdirectory>/<zonefile>.zone,target=/etc/bind/<zonefile>.zone \
        internetsystemsconsortium/bind9:9.18

**Validation**
**Pour vérifier si votre container fonctionne, testez-le avec dig :**

      dig @localhost www.l2-4.ephec-ti.be

<img width="885" height="521" alt="image" src="https://github.com/user-attachments/assets/7c364525-de35-478b-a3f0-704915a10943" />

## **1.2.3. Construction d’une image pour votre serveur autoritaire**

Une fois que votre serveur autoritaire a l’air de fonctionner comme attendu, vous pouvez “figer” la configuration dans une image dédiée.

Voici une proposition de Dockerfile qui peut réaliser cela. Notez qu’on a écrasé la commande CMD disponible dans l’[image de départ](https://hub.docker.com/layers/internetsystemsconsortium/bind9/9.18/images/sha256-c08a28db9ce5302157bf76e14e5bb0f696bc6b092cba3eaacdb220dec128b00b?context=explore) en changeant le -fen -g, afin de rediriger les logs sur stderr et ainsi permettre à Docker de collecter les logs.

FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD <your-zone>.zone /etc/bind/<your-zone>.zone
RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

**Créez votre Dockerfile**

Testez-le pour en valider le bon fonctionnement.


**Dans le dossier dns je crée le Dockedrfile **

     nano Dockerfile

<img width="667" height="94" alt="image" src="https://github.com/user-attachments/assets/91400928-1a99-4682-86e4-f12e6daa8676" />

**Construction de l'image**

     docker build -t dns-l2-4 .

<img width="938" height="342" alt="image" src="https://github.com/user-attachments/assets/74afb12b-ed7d-4688-bf1c-1ffdc741dc8b" />

**On supprime l'ancien conteneur**

      docker rm -f dns 

**On lance le conteneur**

      docker run -d --name=dns -p 53:53/udp -p 53:53/tcp dns-l2-4

      dig @localhost www.l2-4.ephec-ti.be

<img width="841" height="465" alt="image" src="https://github.com/user-attachments/assets/a83b3ffb-1314-41bd-9b06-56133e4f9c38" />





## **1.3. Délégation de la zone**

Pour le moment, votre serveur de noms peut fournir les ressources records de la zone à condition de le consulter directement. Cela signifie qu’il faut connaitre l’adresse IP du serveur de nom pour pouvoir l’interroger. Pour rendre cette information publique, il faut se baser sur la structure du DNS, et demander à la zone parente de rediriger les requêtes vers notre serveur. Il s’agit d’une délégation de zone.

Pour effectuer cela, il faut envoyer deux Resource Records au domaine parent :

Le Resource Record de type NS pour indiquer le nom du serveur responsable de votre zone.
Le Resource Record de type A pour donner l’IP de votre serveur de nom (ce RR s’appelle le Glue Record)
Dans notre cas, le domaine parent est le domaine ephec-ti.be, dont la zone est gérée par l’équipe enseignante.

Voici à quoi devrait ressembler les ressources records que vous devrez envoyer pour la délégation :

lx-y    IN    NS    ns.lx-y.ephec-ti.be. 
ns.lx-y IN    A     1.2.3.4

**Attention à la notation utilisée : si vous utilisez des noms relatifs (comme ci-dessous), rappelez-vous que, dans ce cas, il s’agit de ressource records destinés à la zone parente et nom à votre zone. En cas de doute, utilisez plutôt les noms absolus (FQDN).**

**Envoyez vos Resource Records par mail à votre professeur de TP. Comptez quelques jours de délai pour que ce soit réalisé.**
**Vérifiez que l’encodage a été correctement réalisé en interrogeant le serveur OVH sur laquelle la zone parente est hébergée : dig @ns110.ovh.net lx-y.ephec-ti.be devrait vous donner le RR NS et le Glue Record.**
**Si cette étape est fonctionnelle, vous devriez à présent pouvoir utiliser vos noms de domaines. Vous pouvez alors tester depuis n’importe quelle machine :**

ping www.lx-y.ephec-ti.be

Le NS permet d'indiquer le nom du serveur responsable de la zone

Le A donne l'adresse IP

Puis dans ce fichier dans le dossier zones on remplace par ça dans ce fichiers db.l2-4.ephec-ti.be

<img width="551" height="268" alt="image" src="https://github.com/user-attachments/assets/82636ce5-01ed-4908-ac36-d02666431e64" />

On relance le serveur

      docker restart dns

On teste

     dig @ns110.ovh.net l2-4.ephec-ti.be 

<img width="798" height="467" alt="image" src="https://github.com/user-attachments/assets/2f5eb2ef-2257-4d60-bea0-340af8568b73" />

Pour le momment la commande dig @ns110.ovh.net l2-4.ephec-ti.be renvoie un NSDOMAIN car le serveur n'est pas relié au domaine principal.

### **EN ATTENTE DU MAIL DE LA PROF**

Envoyez vos Resource Records par mail à votre professeur de TP. Comptez quelques jours de délai pour que ce soit réalisé.
Vérifiez que l’encodage a été correctement réalisé en interrogeant le serveur OVH sur laquelle la zone parente est hébergée : dig @ns110.ovh.net lx-y.ephec-ti.be devrait vous donner le RR NS et le Glue Record.

     dig @ns110.ovh.net lx-y.ephec-ti.be

<img width="975" height="542" alt="image" src="https://github.com/user-attachments/assets/ae6622f8-e370-4b96-8d44-4bb4900ebbfa" />

Si cette étape est fonctionnelle, vous devriez à présent pouvoir utiliser vos noms de domaines. Vous pouvez alors tester depuis n’importe quelle machine 

     ping www.lx-y.ephec-ti.be

Bonjour,
Pour le TP4 d'Admin, j'ai terminé la configuration de mon serveur DNS.
Pourriez-vous reliez mon serveur au domaine ephec-ti.be pour mon groupe (L2-4) ?
NS Record : l2-4.ephec-ti.be. IN NS ns.l2-4.ephec-ti.be.
Glue Record (A) : ns.l2-4.ephec-ti.be. IN A 51.178.40.134
Mon serveur est actuellement configuré pour répondre à ces requêtes.
Merci d'avance,












## **1.4. Validation du serveur autoritaire**

Pour vérifier si votre zone est correctement configurée, il existe des outils en ligne qui vérifient plusieurs critères, comme par exemple [Zonemaster](https://www.zonemaster.net/). Testez votre domaine à l’aide de Zonemaster. .

Indiquez le screenshot avec l’état de validation de votre zone sur Zonemaster.

Expliquez avec vos mots ce que signifie chaque test
Faites le bilan de cette validation sur votre zone : quels sont les points d’amélioration ? Si vous pouvez les réaliser, documentez les changements réalisés et montrez bien les screenshots du test de validation avant et après les modifications.

**Pour le moment je ne peut pas le faire car j'aatend a réponsse par mail du prof pour tester https://www.zonemaster.net/**







## **2. Sécurisation DNSSEC**

**2.1. Génération des clés et signature de la zone**

La sécurisation DNSSEC a été présentée lors du cours théorique. Le DNSSEC consiste, en résumé, à fournir, pour chaque Resource Record de la zone, une signature cryptographique (RRSIG) pour s’assurer :

Que le ressource record n’a pas été modifié (grâce le hash fourni dans la signature),
Qu’il est bien issu de la zone indiquée, grâce au chiffrement du hash avec la clé privée de la zone. Le hash peut être déchiffré avec la clé publique, accessible via le record DNSKEY. Notez qu’une chaîne de confiance est nécessaire pour authentifier cette clé publique : la validation de cette dernière s’effectue avec un record DS inséré dans la zone parente.
Bind9 peut se charger de la génération de clés pour la zone, et de la signature des Resources Records.
Pour cela, il suffit d’indiquer les deux lignes suivantes dans votre zone :

     inline-signing yes;
     dnssec-policy default;

La première ligne indique que les signatures seront stockées dans un fichier séparé du fichier de zone original, sous le nom <filezone>.signed. Notez qu’il faut donc que le répertoire de la zone doit être accessible en écriture au processus Bind!

La seconde ligne indique que Bind va utiliser la politique par défaut pour le DNSSEC. Une politique DNSSEC consiste en l’ensemble de paramètres utilisés (ex : algorithme cryptographique, type de clés, durée de vie de la clé, …). La politique par défaut convient dans la plupart des cas. Notez que la durée de vie de la clé principale est illimitée. Si une autre valeur est indiquée, Bind génère alors une autre clé au bout du temps imparti, et se charge de tous les changements associés (à l’exception du DS record dans la zone parente).

Nous ne nous pencherons pas ici sur cette problématique de changement des clés, mais sachez que c’est une procédure non triviale pour laquelle il vaut mieux être bien formé. Cela sort du cadre de ce cours.

Pour en savoir plus sur la politique DNSSEC par défaut de Bind: https://kb.isc.org/docs/dnssec-key-and-signing-policy

Configurez le DNSSEC dans votre zone. N’oubliez pas de redémarrez votre serveur DNS.
Analysez les résultats de cette configuration.




**Dans le dossier dns/conf, on modifie le fichier named.conf, on modifie la partie zones par celle-ci. Cela permet de créer un fichier séparer pour ne pas polluer le fichier zones**

<img width="416" height="206" alt="image" src="https://github.com/user-attachments/assets/472918d3-7161-41db-8ef0-d8994108a91d" />

**La gestion des permissions **

     sudo chown -R 104:105 ~/tps-admin-ii-2026-2tl2-4/dns/zones

     sudo chmod -R 775 ~/tps-admin-ii-2026-2tl2-4/dns/zones

     docker restart dns

     ls -l ~/tps-admin-ii-2026-2tl2-4/dns/zones


















# **Guide et info pour le groupe**

**Arboressence des fochiers**

<img width="715" height="194" alt="image" src="https://github.com/user-attachments/assets/8821e763-2135-4791-8019-342a2b153b14" />

**Commande pour cloner git commit tt le monde (au debut d projet)**

     ssh-keygen

     cat /home/debian/.ssh/id_rsa.pub

**-> on copie et colle dans git ds setting**

     git clone git@github.com:EphecLLN/tps-admin-ii-2026-2tl2-4.git

**On travaille toujours avec user pour moi dans le vps tps-admin-ii-2026-2tl2-4**

**Mise en place du vps sur le PC DES AUTRES PB **

     user@vps-fae4cc15:~/tps-admin-ii-2026-2tl2-4$

**Changer utilisateur**

      su - user
