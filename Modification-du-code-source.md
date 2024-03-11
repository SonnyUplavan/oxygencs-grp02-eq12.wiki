## Modification du code source (Variables d'environnement)
On utilise le module os afin d'obtenir les environnement variables pour oxygencs, s'ils ne sont pas disponible sur l'environnement on a des placeholders également.
![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/7cd1b4fb-d84b-410a-a311-95cf506affa9)

## Modification du code source (Base de données)
Ici nous reprenons le module psycopg2 pour faire nos insert dans notre Base de données.
Coté sécurité on devrait mettre nos parametres de connexion dans des secrets donc c'est un point qui aurait pu être amélioré.
On fait un insert à chaque tick de l'application, elle a la structure suivante [temps, température, action] action ici représente si on a allumer le chaufage ou l'air climatisation. Dans le cas ou il n'y a pas d'action, action est "none".

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/33cebf70-cdc2-4170-a862-1f12cd09386c)

