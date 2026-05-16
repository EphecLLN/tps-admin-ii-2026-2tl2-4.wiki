
# Rapport de résolution de bug 

- Nom du groupe : 2TL2-4
- Auteurs du rapport : Timothee, Oumou et William
- [Lien vers l'issue Github](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-2/issues/2) du bug considéré

## 1. Retour sur la reproduction du bug 
Il m'a été très compliquer de reproduire le bug a cause de bug l'ors du lancement du compose. Réglé ses probleme m'aura même pris plus de temps que de m'occuper du bug initial. Mais mis a part cela, un fichier de zone et une infrastructure mail était bien fournis. La description du bug était bien expliqué et l'explication pour voir l'erreur était claire.

## 2. Analyse du problème

*Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément :* 
- *la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)*
- *le résultat obtenu  (screenshot)*
- *la conclusion que vous tirez de cette étape d'analyse*
*Pensez à choisir vos outils de manière adéquate, et n'oubliez pas d'aller consulter les logs, de faire des traces Wireshark et de tester les connectivités à toutes les couches (ping, netstat, nmap, dig, ... )*

### *Exemple de premier symptôme*
- *Commande : depuis un poste client sur Internet, effectuer un ```ping www.lx-y.ephec-ti.be```.* 
- *Résultat obtenu : 100% de perte, request timeout*
- *Conclusions :* 
	- *Le ping a pu partir vers une adresse IP => La résolution DNS a renvoyé une adresse*
	- *Le ping n'est pas revenu => l'hôte est down ou les messages ICMP sont filtrés.*  
### *Second symptome*
- *Commande : ....*
- *Résultat obtenu : ...* 
- *Conclusions : ....* 

## 3. Explication du problème 

*Détaillez ici ce qui posait problème  :* 
- *Le bug en lui-même : ligne de config erronnée, opération non effectuée, ...* 
	- *Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone*
- *L'explication : pourquoi cette erreur a mené aux symptômes observés.*  
	- *Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.*  

# 4. Correction du bug
*Donner les étapes pour corriger le bug.* 

# 5. Validation

## Procédure
*Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.*  
1.  *Commande 1 - résultat attendu*
2. *Commande 2 - résultat attendu*
3. *...* 
## Vérification
- *Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.*  

<img width="1920" height="315" alt="image" src="https://github.com/user-attachments/assets/649a6cb8-6456-423b-96e6-0e5214e00cd9" />
