## HVAC Controller deployment

Pour ce qui est du déploiement du HVAC Controller dans notre namespace Kubernetes, on utilise le fichier oxygen-deployment.yaml. C'est dans ce fichier qu'on établit l'utilisation du CPU et de la mémoire. On utilise d'ailleurs nos fichiers Secrets et ConfigMap ici.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/57406943/367ba262-ee50-4b94-be25-a4d722bea852)

ConfigMap: qui contient nos variables d'environnement

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/c98bd005-59de-4a4e-925b-1fb15ff411d3)

Secrets: On a stocker notre mot de passes pour le HVAC ici en base64

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/5ba78836-e4ea-434e-b803-2becd99d549f)


## Automatisation du deployment

On a ajouter dans notre Pipeline le deployment de notre image sur notre cluster.
Cette job est executer seulement si notre Docker build job dans le pipeline à "Succeed"

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/a3e751ce-e5c1-414d-9534-834cafbd03da)
