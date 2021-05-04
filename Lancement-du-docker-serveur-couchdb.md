# Etape 1) Lancement du docker serveur "couchdb"
## Via le docker-compose
Avec la ligne de commande suivante : `docker-compose up`  
![DockerCompose](./images/Capture3_Docker_compose_lancement.PNG)
## Alternative en ligne de commande
Ici version 1.6.1, toujours sur le port 5984
`docker container run -d --name couchdb-sandbox -p 5984:5984 couchdb:1.6.1`
## Vérification de la création du serveur
- Statut du container  ![Status_Docker](./images/Docker_Status.PNG)
- Ou, en ligne de commande via CURL
`curl -X GET http://localhost:5984`
    >   Retour du site   
   Tuto Curl disponible ici -> https://curl.se/docs/httpscripting.html  
- Ou via l'interface "Futon" via le navigateur 
    `http://127.0.0.1:5984/_utils/`
    >    Futon permet d’exploiter toutes les fonctionnalités de CouchDB et rend aisée l’utilisation des fonctionnalités avancées.
    À l’aide de Futon, nous pouvons créer et détruire des bases de données, consulter et éditer des documents, créer et parcourir les vues MapReduce et déclencher la réplication entre les bases de données.
    Pour accéder à Futon depuis votre navigateur web, allez sur :
    
    ![Futon](./images/Capture4_Couch_DB_Verification_BonFonctionnement.PNG)