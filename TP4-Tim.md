# **TP4 : Mise en place et sécurisation du DNS public**

## **Introduction**

A présent que vous disposez de ressources matérielles permettant l’hébergement de services publics, nous allons pouvoir commencer la mise en place de ces derniers au bénéfice de l’entreprise fictive WoodyToys. Nous allons démarrer par un service essentiel : un serveur de nom pour la zone DNS publique de l’entreprise. En effet, c’est grâce à lui que les autres services pourront être rendus disponibles aux utilisateurs. Nous verrons également comment le sécuriser, et mettrons notamment en place le DNSSEC pour authentifier les ressources records

## **1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS**

**1.1. Préparation**

**Pour commencer, définissez ensemble votre cadre de travail sur vos VPS :**

J'ai choisit de crée dans mon vps de crée un dossier dns avec un dossier zones qui sera composé des fichiers de zones dns et un dossier conf qui contient les fochiers de configuration BIND

**Quelle sera votre hiérarchie de répertoires?**

Nous vous conseillons de vous définir un utilisateur unix non privilégié avec lequel tout le groupe pourra travailler (vous pouvez l’associer à plusieurs clés publiques pour l’accès). Pour vous faciliter la vie et éviter de taper un mot de passe root à chaque commande docker, ajoutez cet utilisateur au groupe docker.

**Creation de l'utilisateur user et des fichiers**

     sudo adduser user

     sudo usermod -aG docker user

     su - user

     mkdir -p ~/dns/conf ~/dns/zones

**AVEC MDP 1234**

**Voir les utilisateurs**

     ls /home

<img width="330" height="41" alt="image" src="https://github.com/user-attachments/assets/246e882d-8703-4308-84a7-c9c251b47e0b" />

**Voir les fichiers crée**
 
     ls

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

**Puis on commit :**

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

**Ca ne marche pas, il faut ajouter cette commande**

      sudo apt update && sudo apt install dnsutils -y

**On teste avec :**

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

Accepter les qyestions : allow-query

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



     $TTL 86400
     @   IN  SOA ns.12-4.ephec-ti.be. admin.12-4.ephec-ti.be. (
                2026030401 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400)     ; Minimum TTL
     @   IN  NS  ns.12-4.ephec-ti.be.

     ns IN A     91.134.138.162
     www IN A    91.134.138.162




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


**Dans le dossier dns je crée le Dockedrfile**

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


**Envoyez vos Resource Records par mail à votre professeur de TP. Comptez quelques jours de délai pour que ce soit réalisé.**
**Vérifiez que l’encodage a été correctement réalisé en interrogeant le serveur OVH sur laquelle la zone parente est hébergée : dig @ns110.ovh.net lx-y.ephec-ti.be devrait vous donner le RR NS et le Glue Record.**
**Si cette étape est fonctionnelle, vous devriez à présent pouvoir utiliser vos noms de domaines. Vous pouvez alors tester depuis n’importe quelle machine :**

**NS Record : l2-4.ephec-ti.be. IN NS ns.l2-4.ephec-ti.be.**

**Glue Record (A) : ns.l2-4.ephec-ti.be. IN A 91.134.138.162**

Le NS permet d'indiquer le nom du serveur responsable de la zone

Le A donne l'adresse IP

Puis dans ce fichier dans le dossier zones on remplace par ça dans ce fichiers db.l2-4.ephec-ti.be


     $TTL 86400
     @   IN  SOA ns.12-4.ephec-ti.be. admin.12-4.ephec-ti.be. (
                2026030401 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400)     ; Minimum TTL

     ; Reccord NS
     @   IN  NS  ns.12-4.ephec-ti.be.
     
     ;Reccord A
     ns IN A     91.134.138.162
     www IN A    91.134.138.162



**On relance le serveur**

      docker restart dns

**On teste**

     dig @ns110.ovh.net l2-4.ephec-ti.be 

<img width="798" height="467" alt="image" src="https://github.com/user-attachments/assets/2f5eb2ef-2257-4d60-bea0-340af8568b73" />

Pour le momment la commande dig @ns110.ovh.net l2-4.ephec-ti.be renvoie un NSDOMAIN car le serveur n'est pas relié au domaine principal.


Envoyez vos Resource Records par mail à votre professeur de TP. Comptez quelques jours de délai pour que ce soit réalisé.
Vérifiez que l’encodage a été correctement réalisé en interrogeant le serveur OVH sur laquelle la zone parente est hébergée : dig @ns110.ovh.net lx-y.ephec-ti.be devrait vous donner le RR NS et le Glue Record.

     dig @ns110.ovh.net l2-4.ephec-ti.be

<img width="775" height="520" alt="image" src="https://github.com/user-attachments/assets/1192898e-17a1-4629-a9df-dd0c78aa4203" />

Si cette étape est fonctionnelle, vous devriez à présent pouvoir utiliser vos noms de domaines. Vous pouvez alors tester depuis n’importe quelle machine 

     ping www.l2-4.ephec-ti.be

<img width="839" height="325" alt="image" src="https://github.com/user-attachments/assets/6462009e-38f7-4608-b9aa-58f7be162e49" />





## **1.4. Validation du serveur autoritaire**

Pour vérifier si votre zone est correctement configurée, il existe des outils en ligne qui vérifient plusieurs critères, comme par exemple [Zonemaster](https://www.zonemaster.net/). Testez votre domaine à l’aide de Zonemaster 

l2-4.ephec-ti.be

<img width="722" height="675" alt="image" src="https://github.com/user-attachments/assets/f0f6ef8f-c4cb-485e-8aad-66bc5a0212e3" />


**Expliquez avec vos mots ce que signifie chaque test**
**Faites le bilan de cette validation sur votre zone : quels sont les points d’amélioration ? Si vous pouvez les réaliser, documentez les changements réalisés et montrez bien les screenshots du test de validation avant et après les modifications.**

**Signification des test**

_System et Basic_ permetent de confirmer que le DNS est en ligne

_Adress et Connectivity_ sert à valider les adresses ipv4 et ipv6

_Dnssec_ sert à analyser la présence de la sécurite DnSSEC

_Consstency_ et Syntax servent à s'assurer que les fichiers de zones sont sans faute et cohérent

**Bilan**

Maintenant, le serveur est opérationel mais il y a qq point rouge comme par exemple la chaine de confiance DNSSEC est rompue car le DS RECCORD  n'est pas publié chez le parent. Et le point orange montre les optimisations manquantes sur l'IPV6.







## **2. Sécurisation DNSSEC**

**2.1. Génération des clés et signature de la zone**

**La sécurisation DNSSEC a été présentée lors du cours théorique. Le DNSSEC consiste, en résumé, à fournir, pour chaque Resource Record de la zone, une signature cryptographique (RRSIG).**

**Dans le dossier dns/conf, on modifie le fichier named.conf, on modifie la partie zones par celle-ci. Cela permet de créer un fichier séparer pour ne pas polluer le fichier zones**

Modification de la partie zones dans ce code dns/conf/named.conf




     zone "12-4.ephec-ti.be" {
          type master;
          file "/etc/bind/db.12-4.ephec-ti.be";
          inline-signing yes;
          dnssec-policy default;
          allow-transfer { none; };
     };


**La gestion des permissions**

     sudo chown -R 104:105 ~/tps-admin-ii-2026-2tl2-4/dns/zones

     sudo chmod -R 775 ~/tps-admin-ii-2026-2tl2-4/dns/zones

     docker restart dns


<img width="993" height="66" alt="image" src="https://github.com/user-attachments/assets/caf2ae5f-7779-4fbc-930d-8023211d8acd" />

      docker run -d --name=dns --network=host 

     --mount type=bind,source=$(pwd)/dns/conf/named.conf,target=/etc/bind/named.conf 

     --mount type=bind,source=$(pwd)/dns/zones/db.l2-4.ephec-ti.be,target=/etc/bind/db.l2-4.ephec-ti.be  

      internetsystemsconsortium/bind9:9.18

      sudo chown -R 104:105 $(pwd)/dns/zones

     docker exec dns /bin/sh -c "dnssec-dsfromkey /var/cache/bind/K*.key"

<img width="1014" height="91" alt="image" src="https://github.com/user-attachments/assets/91d05260-17a3-471d-a519-42b2d9c3ead0" />


Donc, pour l'analyse de resulat de focntionment, la commande docker 

     exec dns /bin/sh -c "dnssec-dsfromkey /var/cache/bind/K*.key" 

montre que le BIND9 est actifs et que les clés ont été généré avec succés. 





## **2.2. Validation de la clé publique via la zone parente**

**Pour garantir la validité de la clé publique, il faut, comme déjà mentionné plus haut, utiliser une chaîne de confiance. Le DNSSEC se base sur la structure hiérarchique du DNS pour cela : la racine du DNS sera la racine de la chaîne de confiance. La racine se portera garante des TLDs en fournissant une signature validant leurs clés publiques dans un RR de type DS. Les TLDs, quant à eux, contiendront, dans leur fichier de zone, des records DS pour leurs sous-domaines, et ainsi de suite.**

**Dans le cadre de votre projet, vous devez donc fournir un RR DS à votre domaine parent.**

J'ai remis la même captire que précedenmenty car j'ai répond plus tôt dans la question précednte

     docker exec dns /bin/sh -c "dnssec-dsfromkey /var/cache/bind/K*.key"

<img width="1014" height="91" alt="image" src="https://github.com/user-attachments/assets/91d05260-17a3-471d-a519-42b2d9c3ead0" />







## **2.3. Tester la sécurisation d’une zone DNS**

Pour tester la sécurisation DNSSEC d’une zone DNS, plusieurs options existent :

Ces outils en ligne (https://dnssec-analyzer.verisignlabs.com/ et https://dnsviz.net) vous permettront de vérifier la configuration DNSSEC de votre zone. Normalement, tout devrait être “OK”, à l’exception du RR DS dans la zone parente, pour les raisons mentionnées ci-dessus.
Vous pouvez également utiliser Dig pour valider le DNSSEC (voir par exemple [ce tuto](https://developers.cloudflare.com/dns/dnssec/troubleshooting/)):
Vérifiez avec dig si votre RR pour www est signé en récupérant son RRSIG en même temps que son record A. Vérifiez les flags de la réponses : la présence de ad indique que la validation dnssec a réussi. Son absence montre qu’il y a eu un souci de validation. La requête ci-dessous vous montre une requête DNSSEC validée.
Récupérez avec dig la clé publique de votre zone (Record DNSKEY)
Vérifiez la chaîne de confiance : Depuis la racine jusqu’à votre parent, pouvez-vous trouver les records DS?
Enfin, notez que l’outil delv permet de rapidement vérifier la validité d’un record ou d’un domaine.

 dig @1.1.1.1 +dnssec www.nixcraft.com

; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @1.1.1.1 +dnssec www.nixcraft.com

; (1 server found)

;; global options: +cmd

;; Got answer:

;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48221

;; flags: qr rd ra ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:

; EDNS: version: 0, flags: do; udp: 1232

;; QUESTION SECTION:

;www.nixcraft.com. IN A

;; ANSWER SECTION:

www.nixcraft.com. 1 IN A 54.184.50.208

www.nixcraft.com. 1 IN RRSIG A 13 3 1 20240220232858 20240220212857 47309 nixcraft.com. 

JS2HP/njLvZt4j2wkjS96PMRE4NkHrckHe6sBI1kM/heuMzCBkM+vbIp 6+09J2BKnQ06Hjq0Yy4MzXFBRlwdaw==

;; Query time: 17 msec

;; SERVER: 1.1.1.1#53(1.1.1.1)

;; WHEN: Tue Feb 20 22:28:57 UTC 2024

;; MSG SIZE  rcvd: 169

 delv www.nixcraft.com

; fully validated

www.nixcraft.com. 1 IN A 54.184.50.208

www.nixcraft.com. 1 IN RRSIG A 13 3 1 20240220233505 20240220213504 47309 nixcraft.com. 

jUu7QEBb/7Z/aNUNFaB56gNDk2RsUO2s638xP1R+tEGFxlUIMiV/iCBm 8KEl0Sft8omY4CKgut1fkVR8EC6jNQ==

Utilisez les trois outils ci-dessous pour valider votre configuration DNSSEC, documentez et commentez les résultats obtenus.


**Ces commandes permet de faire que le serveur DNS focntione partout**

     sudo chmod -R 777 $(pwd)/zones 

     docker run -d --name=dns --network=host

     -v $(pwd)/conf/named.conf:/etc/bind/named.conf

     -v $(pwd)/zones:/var/cache/bind

     internetsystemsconsortium/bind9:9.18 



**J'ai utiliser DIG pour valider le DNSEEC, le screen ontient bien le rrsig = A**

     dig @localhost www.l2-4.ephec-ti.be +dnssec

<img width="853" height="512" alt="image" src="https://github.com/user-attachments/assets/bfa4c1c8-148e-4c4b-bbb2-f0012a3da3bc" />

**J'ai utilisé cette commade pour récupérer la clé publique avec le DNSKEY**

     dig @localhost l2-4.ephec-ti.be DNSKEY

<img width="870" height="466" alt="image" src="https://github.com/user-attachments/assets/3b52bb98-16f4-4610-9ee8-9abdca320c17" />

**Test sur le site https://dnssec-analyzer.verisignlabs.com/ mais le DS est rouge car ma clé n'est pas encore déclaré**

<img width="696" height="256" alt="image" src="https://github.com/user-attachments/assets/240c4546-f136-4334-b069-61a53a44cb08" />


**J'ai utilisé l'outil delv pour testé la validité**

     delv @91.134.138.162 www.l2-4.ephec-ti.be

<img width="999" height="171" alt="image" src="https://github.com/user-attachments/assets/419975e6-dafb-48bc-abcf-b05b0e1648c8" />







## **2.4. Configurer un résolveur pour valider le DNSSEC**

Fournir des signatures DNSSEC dans les serveurs autoritaires est essentiel, mais si personne ne prend la peine de les vérifier, le mécanisme n’apportera pas la sécurisation espérée.

Si, ultérieurement, vous êtes amenés à mettre en place un résolveur DNS, il faudra le configurer de manière à ce qu’il effectue de la validation DNSSEC. Notez que, dans ses versions les plus récentes, Bind9 active la validation DNSSEC par défaut. De la sorte, lorsqu’il reçoit une réponse DNSSEC non valide lors d’une résolution, il répondra au client par un message d’erreur “SERVFAIL” plutôt que de lui transmettre des informations DNS malicieuses.



**Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?**

Pour cela, on modifi le fichier named.conf dans dns/conf/named.conf pour ajouter dnssec-validation auto; et dnssec-validation yes; et dnssec-validation no;




     options {
          directory "/var/cache/bind";
          version "not currently available";
          allow-query any; };
          allow-query-cache {none; }; recursion no;
          dnssec-validation auto;
     };
     zone "12-4.ephec-ti.be" {
          type master;
          file "/var/cache/bind/db.12-4.ephec-ti.be"; 
          allow-transfer { none; };
          inline-signing yes;
          auto-dnssec maintain;};
     };


     docker restart dns

**Cette commande permet de verifier la présence de la clé**

     dig @localhost l2-4.ephec-ti.be DNSKEY

<img width="1049" height="499" alt="image" src="https://github.com/user-attachments/assets/bd3b3b0e-68ae-42bd-897b-b75497345822" />

**Permet de verifier la présence du dnssec**

     dig @localhost www.l2-4.ephec-ti.be +dnssec

<img width="991" height="537" alt="image" src="https://github.com/user-attachments/assets/a236c9d7-802c-49e9-b982-cef0d8e7326a" />















# **Guide et info pour le groupe**

**Arboressence des fochiers**

docker-compose.yml Lance le serveur BIND  Étudiant A

bind/conf/ Fichiers de configuration BIND Étudiant B

bind/zones/ Fichiers de zones DNS Étudiant C

README.md Guide d'installation rapide Tout le groupe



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








## **Récap des lignes de codes**

**Se connecter au VPS**

     ssh -p 54321 debian@91.134.138.162

Timo2006$$$$

**Arrêter un DNS existant**

Si bind tourne :

     docker stop bind9
     sudo systemctl stop bind9

ou vérifier :

     sudo ss -tulnp | grep :53

Voir les containers en cours utilisation

     docker ps

**Supprimer un container**

     docker rm -f  nomcontainerutilise

**Créer le dossier du projet**

     mkdir dns-test
     cd dns-test

**Créer les dossiers :**
     mkdir conf
     mkdir zones

**Structure finale :**
dns-test
 ├ Dockerfile
 ├ conf
 │   └ named.conf
 └ zones
   |__db.l2-4.ephec-ti.be



**Créer la configuration DNS**

     named.conf
     nano conf/named.conf

**Contenu :**

      options {
         directory "/tmp";
         recursion no;
         allow-query { any; };
         allow-query-cache { none; };
         listen-on { any; };
         listen-on-v6 { any; };
     };

     zone "l2-4.ephec-ti.be" {
         type master;
         file "/etc/bind/db.l2-4.ephec-ti.be";
         allow-transfer { none; };
     };

**Créer le fichier de zone**

     nano zones/db.l2-4.ephec-ti.be

**Contenu :**

     $TTL 86400
     @   IN SOA ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
             2026031501
             3600
             1800
             604800
             86400
     )

     @    IN NS ns.l2-4.ephec-ti.be.
     ns   IN A 91.134.138.162
     test IN A 91.134.138.162
     www  IN A 91.134.138.162

**Créer le Dockerfile**

     nano Dockerfile

**Contenu :**

     FROM internetsystemsconsortium/bind9:9.18
     COPY conf/named.conf /etc/bind/named.conf
     COPY zones/db.l2-4.ephec-ti.be /etc/bind/db.l2-4.ephec-ti.be
     RUN chmod 755 /etc/bind \
          && chmod 644 /etc/bind/named.conf /etc/bind/db.l2-4.ephec-ti.be
     ENTRYPOINT ["/usr/sbin/named"]
     CMD ["-g", "-c", "/etc/bind/named.conf"]

**Construire l’image Docker**

     docker build -t dns-test .


**Lancer le container DNS**

**DNS utilise TCP et UDP**

     docker run -d \
     --name dns-test \
     -p 53:53/udp \
     -p 53:53/tcp \
     dns-test

**Vérifier que le container tourne**

     docker ps éventuellement -a
     docker logs dns-test

**Tester le DNS**

**Installer dig si besoin :**
     sudo apt install dnsutils

     dig @127.0.0.1 test.l2-4.ephec-ti.be
     dig @91.134.138.162 test.l2-4.ephec-ti.be

**Vérifier les logs (si problème)**

     docker logs dns-test

     docker rm -f dns-test

     docker rm -f dns-test

     docker run --rm --entrypoint /usr/sbin/named dns-test -g -c /etc/bind/named.conf

     docker restart dns-test

     docker stop web-server-tp5

     rm -r nom_du_dossier

http://test.l2-4.ephec-ti.be/



**Modifier le html**

     docker exec -i web-server-tp5 sh -c 'cat > /var/www/html/www/index.html' <<'EOF'
     <!DOCTYPE html>
     <html>
     <head>
     <meta charset="UTF-8">
     <title>TP Nginx - Ephec</title>
     </head>
     <body>
     <h1>Bienvenue sur test.l2-4.ephec-ti.be</h1>
     <p>Page modifiée simplement depuis Docker.</p>
     </body>
     </html>
     EOF
