Voici les métriques utilisés pour l'intégration continue.

# Quantité  de tests automatisés réussis/échoués:
* Permet de savoir si le code est de bonne qualité en s'assurant que le plus de tests réussissent.
\
![image]()

# Quantité de builds réussis/échoués:
* Permet d'avoir plus d'informations sur l'efficaité du pipeline de build.
\
![image]()

# Temps moyen pour l'ensemble des builds:
* Permet d'obtenir le temps que prends les builds en moyenne.
* Cela nous permet donc de savoir si les builds doivent être optimisés.
\
![image]()

# Temps d'exécution pour un build donné:
* Permet d'obtenir le temps qu'à pris un build donné.\
Route: http://127.0.0.1:5000/build-time \
payload: On envoie les informations suivantes afin de fetch notre metric.Elle à la structure suivante [Run_id, job_name, build_time], on sauvegarde ensuite dans notre BD.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/df6afb59-6867-42af-908b-0c7ee61e8bec)

Output de la requete.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/7da3b4e2-c95c-49e7-8f04-802dba578fdf)


\
![image]()
