## MetricsAPI deploy

Le déploiement de Metrics se fait de la même façon que le déploiement du HVAC controller à l'aide d'un fichier deployment qui contient les infos nécessaires au déploiement.

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/57406943/db3f19ee-7872-4259-8de0-18ad30e1c967)

Cependant, nous avons rencontré quelques difficultés. En effet, nous n'étions pas capable de créer un fichier yaml pour les secrets alors nous avons plutot utiliser la commande suivant pour créer le secret manuellement : 

```python
kubectl create secret docker-registry dockerhub-secret 
--docker-username=suplavan 
--docker-password=Rovers123 
--docker-server=https://index.docker.io/v1/ 
--namespace=grp02eq12-namespace
```
La raison pourquoi le secret ne fonctionnait pas est que les credentials n'était jamais lus avec succès et donc nous avons eu de la difficulté avec le VolumeMounts pour le secret. La solution ci-haut a toutefois permis de régler le problème autrement.


Ingress et clusterIP

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/900a1aa5-88a4-4f32-8411-f17fb83d34a6)

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/d0e48a16-8127-45f3-950e-ea8d557489f5)

Le port 80 est exposed à l'intérieur du cluster et le traffic est router sur le 5000 ceci est pareil à notre containerPort dans le fichier de deployment.

Un exemple de route pour nos metrics est:
```python
http://146.190.191.28:80/user02eq12/metrics/leadtime-issue
```