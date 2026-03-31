## **TP8 : Haute disponibilité et optimisation des performances**

Dans le cadre des travaux pratiques en salle avec encadrement et explications orals par le professeur, une [version épurée de cet énoncé](https://epheclln.github.io/admin-II/tps/TP8-synopsis.html) est disponible pour vous permettre de suivre le déroulé sans vous laisser distraire par les explications textuelles. Pour vos révisions et approfondissement à domicile, référez-vous à la version longue pour avoir toutes les explications.

## **Introduction**

**Contexte**

L’entreprise WoodyToys dispose à présent grâce à vous des services de base pour son fonctionnement quotidien : elle dispose d’une zone DNS, d’un site Web dynamique et d’un service mail, tous les trois fonctionnels et sécurisé.

Le CEO se tourne à présent vers vous car il souhaite déployer une application de vente en ligne à grand échelle. Cette application a été développée par une société de consultance en développement, et il souhaite vous confier la mise en production. Son objectif est de garantir à l’utilisateur une expérience fluide et stable, tout en ayant de fortes ambitions pour ce service en terme d’audience.
Il vous demande donc expressément de garantir un site robuste, performant et prévu pour pouvoir monter en charge.

Vous allez prochainement recevoir le code de l’agence de consultance, déjà packagé pour pouvoir être déployé dans des conteneurs. A vous de prévoir une infrastructure d’hébergement qui réponde aux trois contraintes énoncées :

High Availability (HA) : Une application robuste aux pannes
High Throughput : Une expérience utilisateur fluide grâce à un site rapide
High Scalability : Une application prête pour la montée en charge
Hélas, vos premiers contacts avec l’entreprise de dev et vos premiers tests avec leur prototype applicatif indiquent que cela ne sera pas si simple à mettre en place…

**Objectifs**

A la fin de ce TP, vous devez être capable de :

Déployer une image Docker sur dockerHub
Initialiser un Docker Swarm
Exécuter et mettre à jour un service (ex : votre serveur web) sur votre cluster
Ajouter de la redondance à un service pour garantir sa robustesse (HA)
Analyser les performances d’un service et comprendre ses “bottlenecks”
Optimiser l’architecture du service pour optimiser ses performances (High Throughput)
Prérequis techniques
Avant de pouvoir réaliser ce TP, assurez-vous d’avoir :

sécurisé votre VPS, notamment par la mise en place de l’authentification par clé SSH (cfr TP3)
mis en place votre zone DNS, notamment via la délégation (cfr TP4)
avoir idéalement 3 VPS à votre disposition.
1. Découverte Docker Swarm
1.1. Présentation de Docker Swarm
Jusqu’ici, dans le cadre des TPs, vous avez utilisé des conteneurs de façon manuelle : vous les démarrez et arrêtez vous-même, via le client Docker en ligne de commande. Docker Compose vous permet de regrouper les conteneurs par applications, mais une intervention humaine reste nécessaire en cas de plantage. Cela reste gérable pour des petites applications limitées à une seule machine, mais assez vite, il peut devenir nécessaire de répartir les containers sur plusieurs serveurs. La gestion de ces conteneurs devient alors très complexe : il faut surveiller les pannes, équilibrer la charge et gérer les mises à jour sans interruption de service.

L’orchestration résout ces problèmes en agissant comme un pilote automatique qui maintient en permanence l’état désiré de votre système : si un conteneur plante, il est redémarré instantanément ; si la demande augmente, de nouvelles instances sont créées automatiquement. Ce système assure une résilience accrue et la possibilité d’appliquer des mises à jour incrémentielles sans temps d’arrêt, ce qui est essentiel pour les environnements de production.

La solution d’orchestration actuellement la plus utilisée est Kubernetes. Néanmoins, dans le cadre de ce cours, nous allons nous concentrer sur la solution d’orchestration native de Docker, à savoir Docker Swarm.

Docker Swarm est donc un outil d’orchestration de conteneurs Docker qui facilite la gestion et la mise à l’échelle de l’infrastructure Docker existante. Il permet une haute disponibilité en utilisant un groupe (cluster) d’hôtes Docker fonctionnant en “mode Swarm”. Dans ce cadre, certains de ces hosts (nodes) vont agir en tant que managers(pour gérer le cluster, également parfois appelé swarm) et d’autres vont uniquement agir en tant que workers.

<img width="956" height="516" alt="image" src="https://github.com/user-attachments/assets/a4fcb48f-4959-46dd-97fe-cf2931531d37" />

<img width="908" height="519" alt="image" src="https://github.com/user-attachments/assets/1a98251c-b1d1-4e06-9416-9b618d9bb57d" />









## **1.2. Environnement de travail et organisation**

Nous allons, dans ce module, déployer un service Web composé de plusieurs containers, qui seront répartis sur différentes machines, à savoir vos VPS.

Chacun de vos VPS sera donc un node dans un cluster Docker Swarm, de type manager ou worker. Il est indispensable d’avoir plusieurs managers pour des raisons de robustesse : s’il n’y en a qu’un, il constitue un single point of failure, et empêche l’objectif de haute disponibilité. Notez qu’il n’est pas non plus toujours conseillé d’avoir trop de managers car cela augmente la charge globale. Cependant, pour atteindre un maximum de haute disponibilité, nous devons avoir un minimum de 3 managers. Si vous n’avez que 2 VPS à votre disposition, le TP reste faisable mais notez que votre solution sera moins robuste (pour les curieux, c’est lié au concept de [quorum](https://docs.docker.com/engine/swarm/admin_guide/)).

Afin de vous faciliter la vie dans la gestion de vos machines, nous vous conseillons de modifier le nom d’hôte de vos VPS pour un nom plus lisible. Vous pouvez effectuer cette modification à l’aide de la commande suivante :

     sudo hostnamectl set-hostname <votre hostname>

Normalement, le changement est également visible dans le fichier /etc/hosts. Si ce n’est pas le cas et que vous voyez des warnings, vous pouvez l’éditer manuellement.



**PAS FAIT AS FIAT**


