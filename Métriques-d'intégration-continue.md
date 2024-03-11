Voici les métriques utilisés pour l'intégration continue.

# Quantité  de tests automatisés réussis/échoués:
* Permet de savoir si le code est de bonne qualité en s'assurant que le plus de tests réussissent.
\
![image]()

# Quantité de builds réussis/échoués:
Dans notre cas, nous avons utiliser l'API REST de github pour faire la requete de cette facon : 

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/24690156/61f7fcba-4788-4505-a619-b6a0d01762d2)

* Nous utilisons ce payload dans postman : http://127.0.0.1:5000/build-status
* Permet d'avoir plus d'informations sur l'efficaité du pipeline de build.
* Les données sont enregistrées sous forme JSon comme on peut voir dans l'exemple ci-dessous :

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/24690156/fd608f65-ead4-4f04-b97c-853c5516de29)

# Temps moyen pour l'ensemble des builds:
Dans notre cas, nous avons utiliser l'API REST de github pour faire la requete de cette facon : 

![image](https://github.com/FASanterre/metrics-h24-grp2-eq12/assets/24690156/45e0f994-0047-495e-b845-882e66ad9cd8)

- Nous utilisons ce payload dans postman : http://127.0.0.1:5000/average-build-time
- La metrique nous permet de connaitre le temps moyen de tous les build dans un temps donnée.
- Nous pouvons savoir la periode sur laquelle la recherche a été faites dans le retour JSON.
- Les données sont enregistrées sous forme JSon comme on peut voir dans l'exemple ci-dessous : 

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/24690156/109ecb3f-6955-435c-96c3-c91ac7445afe)

# Temps d'exécution pour un build donné:
* Permet d'obtenir le temps qu'à pris un build donné.\
Route: http://127.0.0.1:5000/build-time \
payload: On envoie les informations suivantes afin de fetch notre metric.Elle à la structure suivante [Run_id, job_name, build_time], on sauvegarde ensuite dans notre BD.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/df6afb59-6867-42af-908b-0c7ee61e8bec)

Output de la requete.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/7da3b4e2-c95c-49e7-8f04-802dba578fdf)

