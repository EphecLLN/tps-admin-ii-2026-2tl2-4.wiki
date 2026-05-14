## **TP11 IA : Construire un agent IA depuis zéro**

**Objectif :**

Comprendre pourquoi chaque composant d’un agent existe, en le construisant vous-même.

Avant chaque bloc de code, lisez l’encart “Avant de coder”. Avant de passer à l’étape suivante, lisez “Ce que tu viens de construire”.

**Note sur l’état de ce TP**

Ce TP a été conçu et itéré pour fonctionner sur du matériel contraint — un VPS avec peu de RAM, un petit modèle, sans GPU. Plusieurs outils ont été testés et abandonnés en cours de route (npx/MCP Inspector, différentes versions d’AutoGen, d’autres frameworks d’orchestration) avant d’arriver à ce que vous avez sous les yeux.

Conséquence : les premières étapes ont été largement testées, les dernières (étape 6c et étape 7) moins. Il est possible que vous tombiez sur un comportement inattendu, une erreur de configuration, ou un passage du TP qui ne colle pas exactement à la réalité de votre machine.

Ne restez pas bloqués. L’objectif est de construire un agent — voire du multi-agent. Si une étape résiste, contournez-la, cherchez une alternative, adaptez. C’est exactement ce que vous ferez en production.

Et surtout : vos retours ont beaucoup de valeur. Ce qui a marché, ce qui a bloqué, ce qui était flou, ce qui vous a surpris — positif ou négatif. Ces retours serviront directement à améliorer le TP pour les prochaines sessions.


**Ce que vous savez déjà :**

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











## **Étape 1 : Premier appel API**

Avant de coder

Ollama écoute sur le port 11434 et expose une API REST. Vérifiez-le avant d’écrire du Python :

     curl http://localhost:11434/api/generate -d '{
       "model": "qwen2.5:1.5b",
       "prompt": "Dis bonjour en une phrase.",
       "stream": false
     }'

Vous obtenez du JSON avec un champ response. C’est un POST HTTP, comme n’importe quelle API.

(Note : /api/generate prend un prompt simple. Dans le code Python du TP, on utilisera /api/chat qui prend un tableau de messages, ce qui permet de gérer l’historique.)


<img width="1453" height="255" alt="image" src="https://github.com/user-attachments/assets/6bfd5030-84de-4f7f-b8b1-41fc192c7437" />


**Ce que tu viens de réaliser**

Le modèle tourne sur votre machine. Aucune requête ne part sur internet — vérifiez avec Wireshark si vous doutez. C’est pour cette raison que les hôpitaux et les administrations font tourner les LLMs en local.






## **Questions de réflexion**

**Deux avantages et deux inconvénients du LLM local face à une API cloud ?**

**Avantages :**

Les données ne quittent jamais l'infrastructure du VPS ce qui garenti la confidentialité. 

Une fois que l'on as payé le matériel, ont peux faire 1 million de requêtes sans payer de frais de "tokens" supplémentaires.


**Inconvénients :**

Un modèle local (comme qwen2.5:1.5b) sera toujours moins "intelligent" et moins riche en connaissances qu'un modèle cloud massif comme GPT-4o qui tourne sur des milliers de GPU.

C'est à nous (l'admin sys) de gérer la disponibilité du service, les mises à jour et de s'assurer que le matériel ne sature pas.



**Un hôpital veut déployer un assistant IA pour ses médecins. Quelles contraintes légales et techniques orienteraient le choix vers un LLM local plutôt que cloud ?**

Les contraintes Légales (RGPD / Secret Médical) car les données de santé sont extrêmement protégées. Envoyer des diagnostics ou des noms de patients sur un cloud public est souvent interdit ou nécessite des contrats de conformité. Le fait d'avoir les données en local garantit que les données reste dans l'enceinte sécurisée de l'hôpital.

Les contraintes Techniques sont qu'en cas de coupure internet, un médecin doit toujours pouvoir accéder à son assistant. Le fait d'étre en local assure un service fonctionnel même en mode dégradé (réseau interne uniquement).


**À l’inverse, une startup de 3 personnes qui lance un chatbot client — même raisonnement ?**

Dans cxe cas le raisonnement est inversé, car pour une petite startup, le choix s'orientera presque toujours vers le Cloud.

Ils n'ont pas le budget pour acheter des serveurs avec GPU ni le temps de gérer l'administration système complexe. Une API cloud se branche, elle en 5 minutes.

Ils ont besoin du modèle le plus "intelligent" possible pour satisfaire leurs clients immédiatement, sans se soucier des limites de RAM d'un petit VPS. 










## **Étape 2 : Mémoire de conversation**

**Prérequis :**

Les étapes suivantes utilisent Python. Créez un environnement virtuel pour isoler les dépendances :

## **PB ICI J4AJOUTE CA**
     sudo apt update && sudo apt install -y python3.11-venv

     # Supprime le dossier .venv raté s'il existe
     rm -rf .venv

     # Crée le nouvel environnement
     python3 -m venv .venv

     # Active l'environnement (le prompt devrait changer et afficher (.venv))
     source .venv/bin/activate

**iIC ON REPREND**

     python3 -m venv .venv
     source .venv/bin/activate   # à relancer à chaque nouvelle session terminal
     pip install requests mcp









Avant de coder

Un LLM est amnésique par conception. Chaque appel API repart de zéro — le modèle n’a aucun souvenir de l’appel précédent. La “mémoire” de ChatGPT n’est pas dans le modèle — c’est une liste de messages que l’application renvoie à chaque appel. Quand vous cliquez “Nouvelle conversation”, cette liste est vidée.




**Avant d’écrire la moindre ligne : Comment feriez-vous, en Python pur, pour qu’un programme “se souvienne” de ce qui a été dit lors des appels précédents à une fonction ? Décrivez la structure de données que vous utiliseriez. ** 

Pour qu'un program se souvienne de ce qui a été dit précédement, on peut stoquer les information dans un objet comme les utilisateur, le contexte et le résumer. cela permet de donner les information des ancienne discutions.




Les trois rôles de l’API Ollama : | Rôle | Qui parle | Quand l’utiliser | |——|———–|—————–| | "system" | Personne — c’est vous, le développeur | Instructions permanentes données au modèle (personnalité, règles, format) | | "user" | L’humain qui utilise le programme | Ce que l’utilisateur vient de taper | | "assistant" | Le modèle lui-même | Ce que le modèle a répondu lors d’un tour précédent |

Ces trois rôles sont identiques sur OpenAI, Anthropic et Ollama — c’est un standard de fait.




**Créez assistant.py :**

On crée un dossier nomé ia
```py
import requests

# Configuration
OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

# Initialisation de la mémoire (Buffer applicatif)
messages = [
    {
        "role": "system", 
        "content": "Tu es un assistant technique concis. Réponds en 2 phrases maximum."
    }
]

print("=== Assistant IA Démarré (tapez 'quit' pour quitter) ===")

while True:
    # Lecture de l'entrée utilisateur
    user_input = input("\nVous: ")
    
    if user_input.lower() in ['quit', 'exit']:
        print("Fin de session.")
        break

    # 🎯 ÉTAPE 2 : On ajoute le message de l'utilisateur à la liste
    messages.append({"role": "user", "content": user_input})

    # Préparation de l'envoi (on envoie TOUTE la liste messages)
    payload = {
        "model": MODEL, 
        "messages": messages, 
        "stream": False
    }

    try:
        # Envoi de la requête à l'API Ollama
        response = requests.post(OLLAMA_URL, json=payload)
        response.raise_for_status()
        
        # Récupération de la réponse
        data = response.json()
        bot_reply = data["message"]["content"]
        
        print(f"\nAgent: {bot_reply}")

        # 🎯 ÉTAPE 3 : On ajoute la réponse de l'IA à la liste pour le prochain tour
        messages.append({"role": "assistant", "content": bot_reply})
        
    except Exception as e:
        print(f"\nErreur : {e}")
        break
```




**Les deux append ont la même structure : {"role": ..., "content": ...}.**

**Pour (2) : qui parle à ce moment-là ? **

C'est l'humain (l'utilisateur du programme).


**L’humain. Quel rôle lui correspond dans le tableau ci-dessus ? **

Le rôle "user"



**Et content, c’est quoi exactement ?**

C'est la variable user_input. Elle contient le texte brut que tu as tapé dans ton terminal juste après le prompt Vous:



**Pour (3) : qui vient de parler ?**

**Qui vient de parler ?**

C'est le modèle (le LLM qwen2.5).



**Quel rôle lui correspond ? **

Le rôle "assistant".




**Test :** 

Dites “Je m’appelle Alice”, puis “Comment je m’appelle ?”. L’agent doit s’en souvenir.


     cd ia 
     python3 assistant.py


Ca a marché

<img width="932" height="229" alt="image" src="https://github.com/user-attachments/assets/b30aa4e8-1695-4491-8d24-5aa1a44c7d21" />




**Ensuite, ajoutez cette ligne dans la boucle et relancez :**

     print(f"  [DEBUG] Historique : {len(messages)} messages en mémoire")

Observez le compteur croître à chaque échange.


```py
import requests

# Configuration
OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

# Initialisation de la mémoire
messages = [
    {
        "role": "system", 
        "content": "Tu es un assistant technique concis. Réponds en 2 phrases maximum."
    }
]

print("=== Assistant IA Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    
    if user_input.lower() in ['quit', 'exit']:
        print("Fin de session.")
        break

    # Ajout du message utilisateur
    messages.append({"role": "user", "content": user_input})

    # 🔍 LIGNE DE DEBUG : Observer la croissance de la mémoire
    print(f"  [DEBUG] Historique : {len(messages)} messages en mémoire")

    payload = {
        "model": MODEL, 
        "messages": messages, 
        "stream": False
    }

    try:
        response = requests.post(OLLAMA_URL, json=payload)
        response.raise_for_status()
        
        data = response.json()
        bot_reply = data["message"]["content"]
        
        print(f"\nAgent: {bot_reply}")

        # Ajout de la réponse assistant
        messages.append({"role": "assistant", "content": bot_reply})
        
    except Exception as e:
        print(f"\nErreur : {e}")
        break
```

**Ce que tu viens de construire**

Ajoutez print(messages) juste avant l’appel API. Ce que vous voyez s’afficher, c’est la totalité de ce que le modèle “sait” de votre conversation — une liste Python. Tous les chatbots, ChatGPT inclus, fonctionnent comme ça sous le capot.

<img width="996" height="378" alt="image" src="https://github.com/user-attachments/assets/349675de-1999-4b54-90d4-d0c63c72f519" />


## **Questions de réflexion**

Le compteur de messages augmente indéfiniment. Que se passe-t-il quand la liste dépasse la fenêtre de contexte du modèle ? Quelles stratégies permettraient de limiter la taille sans perdre les informations importantes ?
Imaginez que la conversation dure 2 heures et contient 200 échanges. L’utilisateur pose une question sur quelque chose dit au début. Renvoyer les 200 messages entiers est coûteux — comment feriez-vous pour ne renvoyer que les messages pertinents pour la question en cours ? Quel mécanisme vous permettrait de mesurer cette pertinence ?

Si nous faisons trop de requete, la fenêtre de contexte peut vite être saturer. a cause de cela, les informations peuvent être écraser et donc oublier. il est possible aussi qu'il ne sois plus possible de parler dans cette même fenêtre.

voici les stratigie qui sont utiliser pour éviter cela : 
- le plus simple est de faire une fenetre glissante. cela consiste a oublier volontairement les vieux message. mais donc on ne peut pas réutiliser des information qui ont été dite il y a longtemps.
- une autre technique consiste a compresser les message de la fenetre.
- une autres mettode consiste a stoquer les inforation en externe sur une db et de ne repasser que les information pertinante.
- il est aussi possible que faire un résumer de l'ancienne fenêtre de contexte et de le mettre dans une nouvelle vide.





## **3a — Le problème : le parsing de chaîne est fragile**

Modifiez le System Prompt et ajoutez la gestion d’outil dans assistant.py :

**Dans assistant.py**

```py
import requests
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

# Configuration du système pour forcer un mot-clé
messages = [
    {
        "role": "system", 
        "content": "Si l'utilisateur demande l'heure, réponds UNIQUEMENT par le texte <GET_TIME>. Ne dis rien d'autre."
    }
]

print("=== Test de fragilité (Parsing Texte) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    payload = {"model": MODEL, "messages": messages, "stream": False}
    response = requests.post(OLLAMA_URL, json=payload).json()
    
    bot_reply = response["message"]["content"]
    
    # Affichage de la sortie brute pour debug
    print(f"  [DEBUG RAW LLM]: '{bot_reply}'")

    if "<GET_TIME>" in bot_reply:
        heure = datetime.datetime.now().strftime("%H:%M:%S")
        print(f"  [OUTIL] Heure système → {heure}")
        
        messages.append({
            "role": "user",
            "content": f"[SYSTÈME - Résultat Outil] Heure : {heure}. Formule ta réponse finale."
        })
        
        response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False}).json()
        final_reply = response2["message"]["content"]
        messages.append({"role": "assistant", "content": final_reply})
        print(f"\nAgent: {final_reply}")
    else:
        # Si le modèle a raté le mot-clé exact, on tombe ici
        messages.append({"role": "assistant", "content": bot_reply})
        print(f"\nAgent (Raté) : {bot_reply}")
```

**Demandez l’heure 3 fois de suite. Notez les sorties brutes du modèle avant le if. Sont-elles identiques ?**


<img width="1046" height="615" alt="image" src="https://github.com/user-attachments/assets/93bc0045-b197-4783-bb4c-301d809d62a2" />


## **3b — La solution : forcer une sortie JSON**

```py
import requests
import json
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": """Tu es un assistant. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide, rien d'autre.
Format si l'utilisateur veut l'heure : {"action": "GET_TIME"}
Format pour toute autre réponse   : {"action": "RESPOND", "message": "ta réponse ici"}"""}]

print("=== Agent IA en mode JSON (Étape 3b) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    # "format": "json" force Ollama à produire du JSON syntaxiquement valide
    payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
    
    try:
        response = requests.post(OLLAMA_URL, json=payload).json()
        raw_reply = response["message"]["content"]
        messages.append({"role": "assistant", "content": raw_reply})

        # --- DÉBUT DU BLOC À COMPLÉTER (4) ---
        data = json.loads(raw_reply) # On transforme le texte JSON en dictionnaire Python

        if data["action"] == "GET_TIME":
            import datetime
            heure = datetime.datetime.now().strftime("%H:%M:%S")
            print(f"  [OUTIL] Heure système → {heure}")
            
            # On réinjecte la donnée réelle pour que l'IA puisse conclure
            messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Formule ta réponse en JSON."})
            
            response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
            final_data = json.loads(response2["message"]["content"])
            
            # On enregistre la réponse finale dans l'historique
            messages.append({"role": "assistant", "content": response2["message"]["content"]})
            print(f"\nAgent: {final_data.get('message', final_data)}")

        elif data["action"] == "RESPOND":
            # On affiche simplement le message prévu par l'IA
            print(f"\nAgent: {data['message']}")
        # --- FIN DU BLOC À COMPLÉTER (4) ---

    except (json.JSONDecodeError, KeyError) as e:
        print(f"  [⚠️ ERREUR] Réponse non-JSON ou format invalide : {raw_reply}")
```



**Ce que tu viens de construire**

Le modèle a dit “GET_TIME”, votre code a lu l’horloge et lui a renvoyé le résultat. Le LLM produit du texte, votre code agit. C’est le principe de base de tous les agents IA : assistants vocaux, agents de code, automates CRM.







## **Questions de réflexion**

**Demandez l’heure 5 fois avec l’approche 3a (string matching), puis 5 fois avec 3b (JSON). Comparez la fiabilité. Qu’est-ce que ça implique pour un système en production où l’agent gère des actions critiques comme un virement bancaire ou un envoi d’email ?**
**Les LLMs récents (GPT-4o, Claude 3.5) supportent le “function calling natif” : au lieu de produire du JSON à parser, ils retournent directement un objet structuré {function: "get_time", arguments: {}} que le SDK intercepte automatiquement. Quel est l’avantage de cette approche sur ce que vous venez de coder manuellement ?**

3a (string matching) : 
- peu fiable
- dépend de texte

3b (JSON) : 
- structuré
- peut être mal formé

<img width="1255" height="441" alt="image" src="https://github.com/user-attachments/assets/daf1c08a-85a2-4aee-a1b1-a27a8dcc3da8" />






## **Étape 4 : RAG par grep**

**Avant de coder**

RAG signifie Retrieval-Augmented Generation. Derrière ce nom, une idée simple : chercher une information dans une source externe, et la coller dans le prompt avant que le LLM réponde. Pas de magie vectorielle requise — un simple grep suffit pour commencer. La sophistication vient après, quand les requêtes deviennent sémantiques.

**Avant d’écrire le code : Si vous deviez implémenter “chercher un client par nom dans un fichier CSV” en bash pur, comment feriez-vous ? La version Python que vous allez écrire est exactement équivalente.**

Pour implémenter cette recherche en bash, j'utiliserais la commande : 

     grep -i "nom_du_client" clients.csv 

pour extraire les lignes correspondantes sans tenir compte de la casse.
Cette méthode permet de filtrer rapidement les données textuelles brutes pour ne conserver que les informations pertinentes.
Le résultat de cette commande serait ensuite injecté directement dans le prompt du LLM pour lui donner le contexte nécessaire à sa réponse.


**1. Créez clients.csv :**

     nano clients.csv

     1,Jean Dupont,Premium,Paris
     2,Alice Martin,Standard,Lyon
     3,Bob Lee,Premium,Marseille
     4,Sophie Renard,Standard,Bordeaux
     5,Marc Girard,Enterprise,Paris



**Dans assistant.py**

**2. Mettez à jour le System Prompt :**

**3. Ajoutez le cas SEARCH_CLIENT dans votre bloc de traitement :**


     import requests
     import json
     import datetime

     # Configuration
     OLLAMA_URL = "http://localhost:11434/api/chat"
     MODEL = "qwen2.5:1.5b"

     # Initialisation avec le System Prompt mis à jour pour le CRM
     messages = [
         {
             "role": "system", 
             "content": """Tu es un assistant CRM. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide.
     Format si l'utilisateur veut l'heure              : {"action": "GET_TIME"}
     Format si l'utilisateur parle d'un client         : {"action": "SEARCH_CLIENT", "nom": "nom ou mot-clé"}
     Format pour toute autre réponse                   : {"action": "RESPOND", "message": "ta réponse"}"""
         }
     ]

     print("=== Agent IA CRM (RAG par grep) Démarré ===")

     while True:
         user_input = input("\nVous: ")
         if user_input.lower() in ['quit', 'exit']:
             break

         messages.append({"role": "user", "content": user_input})

         payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
    
         try:
             response = requests.post(OLLAMA_URL, json=payload).json()
             raw_reply = response["message"]["content"]
             messages.append({"role": "assistant", "content": raw_reply})

             data = json.loads(raw_reply)

            # CAS 1 : L'HEURE
             if data["action"] == "GET_TIME":
                 heure = datetime.datetime.now().strftime("%H:%M:%S")
                 print(f"  [OUTIL] Heure → {heure}")
                 messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Formule ta réponse en JSON."})
            
                 res_heure = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
                 final_heure = json.loads(res_heure["message"]["content"])
                 messages.append({"role": "assistant", "content": res_heure["message"]["content"]})
                 print(f"\nAgent: {final_heure.get('message', final_heure)}")

             # CAS 2 : RECHERCHE CLIENT (RAG)
             elif data["action"] == "SEARCH_CLIENT":
                 nom_recherche = data.get("nom", "")
                 print(f"  [OUTIL] Recherche de '{nom_recherche}' dans clients.csv...")

                 # Simulation d'un grep en Python
                 resultat = "Client non trouvé."
                 with open("clients.csv", "r") as f:
                     lignes_trouvees = []
                     for ligne in f:
                         if nom_recherche.lower() in ligne.lower():
                             lignes_trouvees.append(ligne.strip())
                
                     if lignes_trouvees:
                         resultat = " | ".join(lignes_trouvees)

                 # 🎯 COMPLÉTÉ (5) : Injection du contexte (Augmentation)
                 # L'objectif est de donner la donnée brute au LLM pour qu'il l'interprète.
                 messages.append({
                     "role": "user",
                     "content": f"[SYSTÈME - Résultat RAG] Infos trouvées : {resultat}. Formule ta réponse finale en JSON."
                 })

                 res_rag = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
                 final_rag = json.loads(res_rag["message"]["content"])
                 messages.append({"role": "assistant", "content": res_rag["message"]["content"]})
                 print(f"\nAgent: {final_rag.get('message', final_rag)}")

             # CAS 3 : RÉPONSE SIMPLE
             elif data["action"] == "RESPOND":
                 print(f"\nAgent: {data['message']}")

         except Exception as e:
             print(f"  [⚠️ ERREUR] : {e} | Réponse brute : {raw_reply}")





**Test : Dites “Donne-moi les infos sur Bob Lee.” Puis “Qui sont les clients Premium ?”**

**Ca a marché**

<img width="1403" height="217" alt="image" src="https://github.com/user-attachments/assets/81fd4b60-7615-4282-bc4f-da87376b6da4" />


**Ce que tu viens de construire**

L’agent vient de chercher dans un fichier et de reformuler la réponse en langage naturel. C’est le principe de base de tous les assistants CRM ou support IA. La différence avec les systèmes de prod : ils utilisent une base vectorielle au lieu du grep, pour gérer les requêtes sémantiques du type “le client premium de la capitale”.






**Testez ces trois questions et notez si l’agent trouve le bon client : “Infos sur Bob Lee” / “le client VIP de Marseille” / “le client haut de gamme du Sud”. Lesquelles fonctionnent ? Pourquoi les autres échouent-elles ? Quel type de système permettrait de comprendre que “VIP” et “Premium” désignent la même chose, ou que “le Sud” peut correspondre à Marseille ?**

Ce qui fonctionne : Seul "Infos sur Bob Lee" fonctionne.

<img width="1131" height="415" alt="image" src="https://github.com/user-attachments/assets/6cd96285-f9ee-487b-a176-5707cbf65750" />


Les autres échouent car le script utilise un grep Python qui cherche une correspondance de caractères exacte. Dans le fichier CSV, le mot "VIP" n'existe pas (c'est écrit "Premium") et le mot "Sud" n'existe pas non plus (c'est écrit "Marseille"). Le grep ne comprend pas le sens des mots, il ne voit que des suites de lettres.

Il faudrait utiliser la recherche sémantique basée sur des Embeddings. Ce système transforme les mots en vecteurs mathématiques. Dans cet espace, les concepts "VIP" et "Premium" sont proches, ce qui permet à l'IA de faire le lien même si les mots sont différents.




**Notre grep parcourt le fichier ligne par ligne. Si la base fait 500 000 clients, combien de lignes faut-il lire en moyenne avant de trouver ? Comment les bases de données résolvent-elles ce problème d’ordinaire — et pourquoi cette solution classique ne suffit pas quand la requête est “le client sympa de Lyon” ?**

Il faut lire en moyenne la moitié du fichier, soit 250 000 lignes. C'est inefficace et lent pour de gros volumes.

Solution utiliser des Index. 

L'index ne suffit pas car il ne sait pas traiter des qualificatifs comme "sympa". Le mot "sympa" n'est pas une donnée structurée ; il peut se cacher dans un commentaire client ("accueil chaleureux"). Pour trouver cela, il faut une Base de données Vectorielle capable de chercher par intention ou par contexte plutôt que par mot-clé fixe.









**Étape 5 : Boucle ReAct et validation humaine (HITL)**

**Avant de coder**

**Différence fondamentale entre un chatbot et un agent :**

Chatbot : question → réponse (1 aller-retour)

Agent : question → [réflexion → action → observation] × N → réponse finale

Cette boucle s’appelle ReAct (Reason + Act). Elle a été formalisée dans un papier de recherche publié par Google DeepMind et Princeton en 2022. C’est l’architecture de base de la quasi-totalité des agents IA modernes.

Mais l’autonomie totale est dangereuse : un agent connecté à une API payante peut boucler indéfiniment et vous coûter une fortune. Deux garde-fous s’imposent : une limite d’itérations (max_iterations), et une approbation humaine avant chaque action critique (HITL — Human-In-The-Loop).



**Avant d’écrire les conditions de la boucle : En français, quelles sont les deux conditions qui doivent être vraies pour que la boucle continue ? Et laquelle doit devenir fausse pour qu’elle s’arrête normalement ?**



**Les deux conditions pour continuer :**

L'objectif n'est pas encore atteinn, le modèle considère qu'il a encore besoin d'informations ou d'actions.

La limite de sécurité n'est pas franchie, le nombre d'itérations effectuées est toujours inférieur au nombre maximum autorisé (max_iterations), ce qui évite les boucles infinies coûteuses.

**La condition qui doit devenir fausse :**

La boucle s'arrête dès que le modèle génère une réponse finale (RESPOND). À ce moment-là, la condition "l'agent doit effectuer une action" devient fausse, car le problème est résolu.










**On modifie assistant.py**

**Remplacez la logique de traitement par cette boucle dans assistant.py :**


     import requests
     import json
     import datetime

     # Configuration
     OLLAMA_URL = "http://localhost:11434/api/chat"
     MODEL = "qwen2.5:1.5b"
     MAX_ITERATIONS = 3  # Garde-fou pour éviter les boucles infinies

     # System Prompt structuré pour le mode Agent
     messages = [
         {
             "role": "system", 
             "content": """Tu es un agent CRM autonome. Pour CHAQUE message, réponds UNIQUEMENT en JSON.
     Actions disponibles :
     - {"action": "GET_TIME"} : Pour obtenir l'heure actuelle.
     - {"action": "SEARCH_CLIENT", "nom": "nom"} : Pour chercher un client dans la base.
     - {"action": "RESPOND", "message": "texte"} : Pour donner ta réponse finale à l'utilisateur.

     Procédure : Réfléchis étape par étape. Si tu as besoin d'une info, utilise l'action appropriée."""
         }
     ]

     print("=== Agent ReAct CRM Démarré (HITL Activé) ===")

     while True:
         user_input = input("\n[VOUS]: ")
         if user_input.lower() in ['quit', 'exit']:
             break

         messages.append({"role": "user", "content": user_input})
    
         # --- DÉBUT DE LA BOUCLE REACT ---
         it_count = 0
         final_answer_reached = False

         while it_count < MAX_ITERATIONS and not final_answer_reached:
             it_count += 1
        
             # Appel au LLM
             payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
             try:
                 response = requests.post(OLLAMA_URL, json=payload).json()
                 raw_reply = response["message"]["content"]
                 data = json.loads(raw_reply)
            
                 # 1. Cas : Demande d'outil (Action)
                 if data["action"] in ["GET_TIME", "SEARCH_CLIENT"]:
                     print(f"  [RÉFLEXION] L'agent veut exécuter : {data['action']}")
                
                     # Validation Humaine (HITL)
                     confirm = input(f"  [HITL] Autoriser l'action {data['action']} ? (y/n): ")
                     if confirm.lower() != 'y':
                         print("  [STOP] Action refusée par l'utilisateur.")
                         break

                     # Exécution de l'action
                     resultat_outil = ""
                     if data["action"] == "GET_TIME":
                         resultat_outil = datetime.datetime.now().strftime("%H:%M:%S")
                
                     elif data["action"] == "SEARCH_CLIENT":
                         nom = data.get("nom", "")
                         with open("clients.csv", "r") as f:
                             found = [l.strip() for l in f if nom.lower() in l.lower()]
                             resultat_outil = " | ".join(found) if found else "Client introuvable."

                     print(f"  [OBSERVATION] Résultat : {resultat_outil}")
                
                     # On ajoute le résultat à l'historique et on reboucle
                     messages.append({"role": "assistant", "content": raw_reply})
                     messages.append({"role": "user", "content": f"[SYSTÈME] Résultat de l'action : {resultat_outil}. Continue."})

                 # 2. Cas : Réponse Finale (Sortie de boucle)
                 elif data["action"] == "RESPOND":
                     print(f"\n[AGENT]: {data['message']}")
                     messages.append({"role": "assistant", "content": raw_reply})
                     final_answer_reached = True

             except Exception as e:
                 print(f"  [ERREUR] : {e}")
                 break
    
         if it_count >= MAX_ITERATIONS:
             print("  [LOG] Limite d'itérations atteinte pour cette question.")

     



**Ce que tu viens de construire**

Les logs montrent la boucle ReAct en action : réflexion → outil → observation → réflexion. C’est l’algorithme décrit dans le papier “ReAct: Synergizing Reasoning and Acting in Language Models” (Yao et al., 2022, Google DeepMind / Princeton) — la base de la quasi-totalité des agents IA modernes.


**Ca marche**

<img width="1083" height="355" alt="image" src="https://github.com/user-attachments/assets/22a51882-6945-4e08-b161-197e3575aae7" />



## **Questions de réflexion**

**Refusez (“n”) une action lors du HITL. Que fait l’agent ? Pourquoi ce comportement est-il essentiel dans un système connecté à des ressources critiques comme une base de prod ou un système de paiement ?**

Comportement de l'agent, si on refuse l'action, l'agent s'arrête (la boucle while est interrompue par le break). Il ne peut pas inventer le résultat de l'outil et ne peut donc pas formuler de réponse finale basée sur des données qu'il n'a pas reçues.

Importance pour les ressource, le HITL (Human-In-The-Loop) agit comme un pare-feu biologique. C'est essentiel pour éviter qu'une "hallucination" ou une erreur de logique de l'IA ne déclenche une action irréversible, comme la suppression d'une table en production ou un virement bancaire erroné. L'humain garde le dernier mot sur l'écriture (Write), tandis que l'IA gère la lecture et la proposition (Read/Suggest).



**Actuellement, c’est vous qui lisez la réponse finale et décidez si elle est correcte. Comment automatiseriez-vous cette vérification ? Quel type d’agent ou de mécanisme pourrait évaluer la qualité d’une réponse sans intervention humaine — et sur quels critères ?**

On peut utiliser un second agent, souvent un modèle plus puissant (comme GPT-4o ou Claude 3.5), dont le seul rôle est de critiquer la réponse du premier pour l'automatisation.

On utilise des frameworks d'évaluation (comme RAGAS ou G-Eval). **Les critères sont généralement :**

- La Fidélité  : La réponse est-elle bien basée sur les documents fournis (le CSV) ?

- La Pertinence : Répond-elle vraiment à la question de l'utilisateur ?

- L'absence d'hallucination : L'agent a-t-il inventé des informations non présentes dans le contexte ?





**L’agent boucle jusqu’à max_iterations. Si chaque itération coûte 500ms et que vous avez 1 000 utilisateurs simultanés, quelle infrastructure faudrait-il pour que le système reste réactif ? Ce problème existe-t-il avec un simple chatbot sans boucle ?**

Infrastructure nécessaire : Avec 1 000 utilisateurs et des boucles ReAct, la charge GPU est multipliée par le nombre d'itérations. Il faudrait un cluster de serveurs avec équilibrage de charge (Load Balancing) et une file d'attente de requêtes (Message Queue). Côté matériel, cela nécessiterait plusieurs nœuds équipés de GPU performants (type NVIDIA H100 ou A100) pour traiter l'inférence en parallèle.

Comparaison avec un chatbot simple : Ce problème est beaucoup moins grave avec un chatbot sans boucle. Un chatbot classique fait un seul appel (500ms). L'agent ReAct, s'il fait 3 itérations, bloque les ressources pendant 1500ms minimum pour un seul utilisateur. La boucle ReAct demande donc une puissance de calcul bien plus importante et une gestion très fine de la concurrence.












## **Recap :** 

**Construire un Agent IA (ReAct & RAG)**

**Capacité :** Il peut réfléchir, utiliser des outils (Heure, Grep) et accéder à des données privées (clients.csv).

**Sécurité :** L'humain garde le contrôle grâce au HITL (Human-In-The-Loop).

**Installation de l'Infrastructure**

Avant de coder, il faut lancer le service Ollama 
```
# 1. Lancer le serveur Ollama via Docker
docker run -d -v ollama:/root/.ollama -p 11434:11434 -e OLLAMA_KEEP_ALIVE=-1 --name ollama ollama/ollama

# 2. Créer un fichier de Swap (2Go) pour éviter que le VPS plante par manque de RAM
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile

# 3. Charger le modèle dans la mémoire (Qwen 1.5b est le plus léger)
docker exec -it ollama ollama run qwen2.5:1.5b
(Une fois que le modèle a chargé, ECRIRE /bye pour sortir tout en le laissant tourner en arrière-plan).
```

**Préparation de l'Environnement Python**
```
# 1. Installer le paquet venv si besoin
sudo apt update && sudo apt install -y python3-venv

# 2. Créer et activer l'environnement
mkdir ~/ia-tp11 && cd ~/ia-tp11
python3 -m venv .venv
source .venv/bin/activate

# 3. Installer les deux librairies nécessaires
pip install requests mcp


**Création de la Base de Données (RAG)**
```
nano clients.csv
# Colle ces lignes dedans :
1,Jean Dupont,Premium,Paris
2,Alice Martin,Standard,Lyon
3,Bob Lee,Premium,Marseille
```

**Le Code de l'Agent (assistant.py)**

nano assistant.py 
```
import requests
import json
import datetime

# Config
URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

# Historique avec le "System Prompt"
messages = [{"role": "system", "content": """Tu es un agent CRM. Réponds UNIQUEMENT en JSON.
Actions dispo : 
- {"action": "GET_TIME"}
- {"action": "SEARCH_CLIENT", "nom": "nom"}
- {"action": "RESPOND", "message": "ta réponse"}"""}]

while True:
    user_input = input("\n[VOUS]: ")
    if user_input.lower() in ['quit', 'exit']: break
    messages.append({"role": "user", "content": user_input})

    it = 0
    while it < 3: # Max 3 réflexions par question
        it += 1
        res = requests.post(URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
        data = json.loads(res["message"]["content"])

        if data["action"] in ["GET_TIME", "SEARCH_CLIENT"]:
            # HITL : Validation Humaine
            if input(f"  [HITL] Autoriser {data['action']} ? (y/n): ") != 'y': break

            if data["action"] == "GET_TIME":
                out = datetime.datetime.now().strftime("%H:%M:%S")
            elif data["action"] == "SEARCH_CLIENT":
                with open("clients.csv", "r") as f:
                    found = [l.strip() for l in f if data.get('nom', '').lower() in l.lower()]
                    out = " | ".join(found) if found else "Inconnu"
            
            print(f"  [OBSERVATION]: {out}")
            messages.append({"role": "assistant", "content": json.dumps(data)})
            messages.append({"role": "user", "content": f"Résultat: {out}. Continue."})
        
        elif data["action"] == "RESPOND":
            print(f"\n[AGENT]: {data['message']}")
            messages.append({"role": "assistant", "content": json.dumps(data)})
            break
```

**Lancement  de olama l’IA**

     python3 assistant.py

