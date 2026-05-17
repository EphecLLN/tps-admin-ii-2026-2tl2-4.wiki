
**Troublshouting 2TL2-3**

# Rapport de résolution de bug 

**Groupe :** 2T2-4  

**Composition du groupe :** Timothee, Oumou, William  

- Usage des IAGs : Reverso pour la correction de l'orthographe et chat GPT pour m'aider a mettre en place l'infrastructure pour commencer le troubleshooting.
- [Lien vers l'issue Github](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-2/issues/2) du bug considéré

## 1. Retour sur la reproduction du bug 

Il m'a été très compliqué de reproduire le bug à cause du bug lors du lancement du composant. Régler ses problèmes m'aura même pris plus de temps que de m'occuper du bug initial. Mais mis à part cela, un fichier de zone et une infrastructure mail étaient bien fournis. La description du bug était bien expliquée et l'explication pour voir l'erreur était claire.

## 2. Analyse du problème

La première chose que j'ai testée est d'envoyer un mail pour constater le bug personnellement.  
<img width="1920" height="315" alt="image" src="https://github.com/user-attachments/assets/e89d1fe4-f4bc-4356-b378-fd658a3cb74b" />  

En effet, je n'ai aucun message en retour me disant que mon utilisateur n'existe pas.  
Je peux donc aller dans les logs pour voir si j'ai un **Bounce** avec Postfix (`docker logs mailserver | grep postfix`).
<img width="1920" height="975" alt="image" src="https://github.com/user-attachments/assets/285e6e55-b0d3-4ef5-a3d9-a50655030ad0" />

Nous n'avons aucun bounce mais que des `status=sent` donc nous n'avons aucun rejet de SMTP.

## 3. Explication du problème 

Comme dit plus tôt, nous n'avons aucun rejet SMTP, donc aucun message d'erreur ne peut arriver sur Outlook.  
Pour régler le problème, nous devons rejeter les requêtes vers les utilisateurs inconnus.

# 4. Correction du bug

Le problème vient du fichier `mailserver.env` qui ressemble pour le moment à cela :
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
Il nous suffit juste de rajouter cette ligne en plus pour rejeter automatiquement les mails vers les utilisateurs qui ne sont pas pressants sur ce domaine (`nano mailserver.env`) : `POSTFIX_REJECT_UNKNOWN_USER=1`.  

Une fois le .env corrigé, nous pouvons relancer le docker compose (`docker compose down`, `docker compose up`) et essayer d'envoyer un mail à un utilisateur inexistant du domaine (`...@l2-4.ephec-ti.be`).

# 5. Validation

Maintenant, quand nous essayons d'envoyer des mails à des utilisateurs inconnus sur le domaine, nous recevons un mail de retour pour nous prévenir que cette adresse n'existe pas.
<img width="1920" height="315" alt="image" src="https://github.com/user-attachments/assets/649a6cb8-6456-423b-96e6-0e5214e00cd9" />

***Your message to blabla@l2-4.ephec-ti.be couldn't be delivered. blabla wasn't found at l2-4.ephec-ti.be.***
