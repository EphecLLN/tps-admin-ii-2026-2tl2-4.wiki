# **Demo Admin n3**

## **TP 8 Haute disponibilité**

http://91.134.137.17:8080/

http://91.134.138.162:8080/

<img width="297" height="320" alt="image" src="https://github.com/user-attachments/assets/6c829b97-ec7a-4bbc-a3ee-6feca8f4bd7c" />

**10 requête à la fois**

     docker exec -it $(docker ps -q -f name=woodystack_api-auth) sh -c '
     for i in $(seq 1 10); do 
       curl -s -o /dev/null -w "Requête $i : %{http_code}\n" "http://api-    heavy:5000/api/misc/heavy?name=tests" & 
     done; wait'l


<img width="417" height="172" alt="image" src="https://github.com/user-attachments/assets/36cf2701-d3d8-4440-aefb-4470a9caee40" />








## **TP 9 Micro-service**

**Quand on envoi une tâche lourde le server répond quand même**

     docker exec -it $(docker ps -q -f name=woodystack_api-auth) curl -I http://api-heavy:5000/api/misc/heavy?name=tim

<img width="622" height="145" alt="image" src="https://github.com/user-attachments/assets/078b7444-81ea-4068-81b7-a4f6bf527c6a" />

**Test avec 15 requête les 10 ok puis le reste est bloqué**

     docker exec -it $(docker ps -q -f name=woodystack_api-auth) sh -c 'for i in $(seq 1 13); do curl -s -o /dev/null -w "Requête $i : %{http_code}\n" "http://api-heavy:5000/api/misc/heavy?name=tests" & done; wait'

<img width="613" height="320" alt="image" src="https://github.com/user-attachments/assets/b4bbd8ca-ce6d-4302-8e4d-813e3cf797a0" />









## **TP 10 Centralisation des log ELK Elastik**

http://91.134.138.162:5601/

**Consomme beaucoup 2go ram** 

**Arrêter**

     docker compose -f ~/tps-admin-ii-2026-2tl2-4/elk-flask-exercice/docker-compose.yml stop

**Lancer**

     docker compose -f ~/tps-admin-ii-2026-2tl2-4/elk-flask-exercice/docker-compose.yml start

**Générer des log**

     # Générer des logs depuis les deux apps
     curl -s http://localhost:5001/error > /dev/null
     curl -s http://localhost:5002/error > /dev/null
     echo "Logs d'erreur générés."

<img width="478" height="451" alt="image" src="https://github.com/user-attachments/assets/f6ee0e37-5567-4f54-af44-64b6e868c38a" />






## **TP 11 IA**

     cd ~/tps-admin-ii-2026-2tl2-4/ia 

     python3 assistant.py

**Arrêter olama**

     docker stop ollama

**Lancer olama**

     docker start ollama

<img width="552" height="266" alt="image" src="https://github.com/user-attachments/assets/439bb4bf-030a-4540-b5bb-1fa1b9bbe9a2" />

