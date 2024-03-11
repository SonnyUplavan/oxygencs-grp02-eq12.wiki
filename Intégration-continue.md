## Pré-commit git hook
Notre pre-commit hooks se retrouve sous

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/9cc0983e-899a-4deb-b706-d625bec2c74c)

On a presentement des problemes avec le pre-commit module donc on utilise pas le pre-commit-config.yaml pour le déployer. (on a des erreurs relative à l'environnement)
pour l'instant on deplace manuellement notre hook dans .git/hooks .

Ce que notre hook fait:
* Nous appliquons un formatage du code avec black.
* On output les resultats de pylint (On ne voulais pas que pylint empeche le commmit puisque ca correction était asser sévere on voulais juger nous même ce qu'il était pertinent de changer ou non.)
* on execute nos unitTest

Si une des étapes échoue le commit ne passera pas.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/fef06792-413a-4241-aec6-8d1c54285568)


## Construction et déploiement de l'image Docker

Nous avons le workflow suivant pour notre Pipeline d'intégration continue. Ce pipe s'éxécute lors qu'un push a été fait dans la branche main
* Nous effectuons tout d'abord notre jobs de tests, ici nous lancons nos test unitaire en premier ensuite on applique le formatage si les tests passent.
* Ensuite dans notre job build_docker:
1. Elle va build 2 images, 1 avec le tag latest et un deuxieme avec le tag: build number (build number ici suit l'incrementation du run number)
2. si les builds fonctionne on se connecte à notre DockerHub account et on pousse les deux images dans suplavan/oxygencs-grp02-eq12

On a store nos credentials de Docker dans un secret repo dans notre repository du projet.
![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/d94f1551-ed13-4157-aee6-606d012ae713)
