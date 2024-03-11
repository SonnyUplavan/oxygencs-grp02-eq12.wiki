## Conteneurisation
Voici notre dockerfile:

![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/4b05b3d0-e4d2-4910-b4cc-dca94bbc5c11)
On a essayer de réduire le plus qu'on pouvait notre image mais elle fait environ 444Mb, mais les dépendence nécessaire pour notre module psycopg2 prend un bon nombre d'espace à cause des dépendence systeme necessaire d'ailler c'est pour cela qu'on fait appel à
```python
RUN apt-get update && \
    apt-get install -y libpq-dev gcc && \
```
Voici la répartition de la taille de notre image.
![image](https://github.com/SonnyUplavan/oxygencs-grp02-eq12/assets/105386387/37feca3a-a24a-4f73-a210-7fd490a37c0c)
