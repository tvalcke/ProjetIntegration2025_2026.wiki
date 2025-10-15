Pour chaque technologie utilisée, la citer, expliquer son intérêt, justifier son choix   
Et donc lister, expliquer et comparer en indiquant directement vos sources les alternative envisageables (des tableaux roisés peuvent s'avérer efficace)  
Par exemple: backend, frontend, db, techno intégrée, capteurs, matériel électronique, serveurs, outils devops, outils testing,  etc…

### Backend – FastAPI (Python)

Pour le backend, nous avons choisi FastAPI.

Étant donné que notre projet tourne sur un Raspberry Pi, utiliser Python nous semblait évident : c’est un langage déjà bien intégré à l’IoT, simple à manipuler et parfaitement compatible avec les bibliothèques de gestion de capteurs.

FastAPI nous permet de créer rapidement une API REST pour faire le lien entre les fontaines et notre interface web, garantissant de bonnes performances grâce à la gestion asynchrone.

Nous avons hésité avec Flask, également très populaire en Python, mais celui-ci est plus minimaliste et demande souvent d’ajouter plusieurs modules pour atteindre le même niveau de fonctionnalités. Django REST Framework était une autre option, mais il est plus adapté à des projets web lourds avec gestion de modèles complexes, ce qui ne correspondait pas à nos besoins.