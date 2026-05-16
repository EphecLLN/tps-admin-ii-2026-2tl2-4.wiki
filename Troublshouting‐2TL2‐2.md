
# Rapport de résolution de bug 

- Nom du groupe : 2TL2-4
- Auteurs du rapport : Timothee, Oumou et William
- [Lien vers l'issue Github](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-2/issues/2) du bug considéré

## 1. Retour sur la reproduction du bug 
Il m'a été très compliquer de reproduire le bug a cause de bug l'ors du lancement du compose. Réglé ses probleme m'aura même pris plus de temps que de m'occuper du bug initial. Mais mis a part cela, un fichier de zone et une infrastructure mail était bien fournis. La description du bug était bien expliqué et l'explication pour voir l'erreur était claire.

## 2. Analyse du problème

La premiere chose que j'ai tester est d'envoyer un mail pour constater le bug personnelement.  
<img width="1920" height="630" alt="image" src="https://github.com/user-attachments/assets/e89d1fe4-f4bc-4356-b378-fd658a3cb74b" />  
En effet, je n'ai aucun message en retours me disant que mon utilisateur n'existe pas.  
Je peut donc aller dans les logs pour voir si j'ai un **Bounce** avec postfix (`docker logs mailserver | grep postfix`).
<img width="1920" height="975" alt="image" src="https://github.com/user-attachments/assets/285e6e55-b0d3-4ef5-a3d9-a50655030ad0" />

Nous avons aucun bounce mais que des `status=sent` donc nous n'avons aucun rejet de SMTP.

## 3. Explication du problème 

*Détaillez ici ce qui posait problème  :* 
- *Le bug en lui-même : ligne de config erronnée, opération non effectuée, ...* 
	- *Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone*
- *L'explication : pourquoi cette erreur a mené aux symptômes observés.*  
	- *Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.*  

Comme dit plustot, nous n'avons aucun rejet SMTP, donc aucun message d'erreur ne peux arriver sur Outlook.  
Pour réglé le probleme, nous devons rejeter les requete vers les utilisateur inconnue.

# 4. Correction du bug
*Donner les étapes pour corriger le bug.* 
Le probleme vient du ficher `mailserver.env` qui resemble pour le moment a cela : 
```env
# SSL Type - Crucial pour Let's Encrypt
SSL_TYPE=
ENABLE_SSL=0

# Nom de domaine
DOMAINNAME=l2-4.ephec-ti.be

# FQDN complet
OVERRIDE_HOSTNAME=mail.l2-4.ephec-ti.be

# Enable SSL/TLS
ENABLE_SSL=yes

# Pour la livraison des emails
ENABLE_POSTFIX_VIRTUAL_TRANSPORT=yes

# Fuseau horaire
TZ=Europe/Brussels
```
Il nous suffit juste de rajouter cette ligne en plus pour rejeter automatiquement les mail vers les utilisateur qui ne sont pas présant sur ce domaine : `POSTFIX_REJECT_UNKNOWN_USER=1`

# 5. Validation

## Procédure
*Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.*  
1.  *Commande 1 - résultat attendu*
2. *Commande 2 - résultat attendu*
3. *...* 
## Vérification
- *Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.*  
Maintenant, quand nous essayons d'envoyer des mails a des utilisateur inconnue sur le domaine, nous ressevons un mail de retours pour nous prevenir que cette adresse n'existe pas.
<img width="1920" height="315" alt="image" src="https://github.com/user-attachments/assets/649a6cb8-6456-423b-96e6-0e5214e00cd9" />
