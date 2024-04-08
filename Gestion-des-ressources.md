## La gestion des ressources

### ConfigMap

Pour le configMap, nous avons comme variables d'environnement le HOST_ENV qui est le host, OXYGEN_T_MAX et OXYGEN_T_MIN qui sont les températures max et min pour le HVAC, et finalement l'url de la base de données OXYGEN_DATABASE_URL.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/57406943/c96ba7ff-255f-4f1b-99ed-456258e69a22)


### Secrets

Pour les secrets, on retrouve le HOST_TOKEN seulement.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/57406943/1ca5898a-2795-43ea-8704-40c62f95cb96)


### KubeConfig

On store notre kubeconfig Data Encripter en Base64 dans notre secrets repository dans le repo du projet.
Ceci est utiliser dans notre pipeline pour deployer nos images dans le cluster k8s.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/339af0ed-c99b-4308-89a5-27b25e13ad69)
