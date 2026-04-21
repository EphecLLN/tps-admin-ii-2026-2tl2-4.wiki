## **TP11 IA : Construire un agent IA depuis zéro**

**Objectif **: 

Comprendre pourquoi chaque composant d’un agent existe, en le construisant vous-même.

Avant chaque bloc de code, lisez l’encart “Avant de coder”. Avant de passer à l’étape suivante, lisez “Ce que tu viens de construire”.

Note sur l’état de ce TP

Ce TP a été conçu et itéré pour fonctionner sur du matériel contraint — un VPS avec peu de RAM, un petit modèle, sans GPU. Plusieurs outils ont été testés et abandonnés en cours de route (npx/MCP Inspector, différentes versions d’AutoGen, d’autres frameworks d’orchestration) avant d’arriver à ce que vous avez sous les yeux.

Conséquence : les premières étapes ont été largement testées, les dernières (étape 6c et étape 7) moins. Il est possible que vous tombiez sur un comportement inattendu, une erreur de configuration, ou un passage du TP qui ne colle pas exactement à la réalité de votre machine.

Ne restez pas bloqués. L’objectif est de construire un agent — voire du multi-agent. Si une étape résiste, contournez-la, cherchez une alternative, adaptez. C’est exactement ce que vous ferez en production.

Et surtout : vos retours ont beaucoup de valeur. Ce qui a marché, ce qui a bloqué, ce qui était flou, ce qui vous a surpris — positif ou négatif. Ces retours serviront directement à améliorer le TP pour les prochaines sessions.


**Ce que vous savez déjà : **

Vous êtes administrateurs système. Les mécanismes ci-dessous vous sont familiers — ils réapparaissent sous une autre forme dans ce TP :

<img width="961" height="338" alt="image" src="https://github.com/user-attachments/assets/0cc61aa7-e0df-421c-9ea9-ed2ab13cd44d" />

<img width="989" height="397" alt="image" src="https://github.com/user-attachments/assets/c14508a5-0c0a-4721-bc6b-bbe33606e9fb" />








## **Étape 0 : Installer Ollama et charger le modèle**

Ollama est un service qui tourne en local et expose les LLMs via une API REST sur le port 11434. Vous le lancez avec Docker, comme n’importe quel autre service.

**1. Démarrer le service :**

     docker run -d -v ollama:/root/.ollama -p 11434:11434 -e OLLAMA_KEEP_ALIVE=-1 --name ollama ollama/ollama

<img width="1472" height="298" alt="image" src="https://github.com/user-attachments/assets/0754318f-8377-466e-bd5d-58574db6c8b3" />



**Attention :**

OLLAMA_KEEP_ALIVE=-1 : Par défaut, Ollama décharge le modèle de la RAM après 5 minutes d’inactivité pour libérer de la mémoire. Avec -1, le modèle reste chargé en permanence. Sur ce VPS où la RAM est limitée, ça évite d’attendre 20-30 secondes de rechargement à chaque exercice — mais si vous manquez de mémoire pour d’autres processus, retirez ce flag.


**RAM insuffisante ?** Créez un fichier de swap avant de continuer :

     sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile

Vérifiez avec free -h. Ce swap disparaît au redémarrage — suffisant pour la durée du TP.

<img width="1314" height="92" alt="image" src="https://github.com/user-attachments/assets/bb16477b-b0f3-4b55-9777-6d9b7dfa4447" />




**2. Vérifier quel modèle votre machine peut faire tourner**

     curl -fsSL https://llmfit.axjns.dev/install.sh | sh
     llmfit

<img width="1515" height="754" alt="image" src="https://github.com/user-attachments/assets/2f490ef9-f318-4a6f-9632-685893b514ac" />

llmfit analyse votre RAM et votre CPU, et liste les modèles compatibles classés par performance. Sur ce VPS, la RAM disponible limite le choix à qwen2.5:1.5b — c’est ce que vous utiliserez pour tout le TP.

En dehors de ce cours, les modèles disponibles sont nombreux : [Hugging Face](https://huggingface.co/models?pipeline_tag=text-generation&sort=trending) en recense des milliers, des plus légers (quelques centaines de Mo) aux plus puissants (plusieurs dizaines de Go). Le choix du bon modèle pour une tâche donnée est un sujet à part entière.



**3. Télécharger le modèle :**

      docker exec -it ollama ollama run qwen2.5:1.5b

Testez en lui posant une question dans le terminal. /bye pour sortir.

<img width="1464" height="315" alt="image" src="https://github.com/user-attachments/assets/ecbe74aa-21e0-4e17-946d-8b6c1d9dff27" />


**4. Vérifier que l’API répond :**

     curl http://localhost:11434/api/tags

Si vous voyez du JSON avec qwen2.5:1.5b dedans, c’est bon.

<img width="1449" height="160" alt="image" src="https://github.com/user-attachments/assets/87f3f1ae-96a4-4577-ab6f-1d18f2167891" />



