Pour chaque technologie utilisée, la citer, expliquer son intérêt, justifier son choix   
Et donc lister, expliquer et comparer en indiquant directement vos sources les alternative envisageables (des tableaux roisés peuvent s'avérer efficace)  
Par exemple: backend, frontend, db, techno intégrée, capteurs, matériel électronique, serveurs, outils devops, outils testing,  etc…

## Backend – FastAPI (Python)

Pour le backend, nous avons choisi FastAPI.

Étant donné que notre projet tourne sur un Raspberry Pi, utiliser Python nous semblait évident : c’est un langage déjà bien intégré à l’IoT, simple à manipuler et parfaitement compatible avec les bibliothèques de gestion de capteurs.

FastAPI nous permet de créer rapidement une API REST pour faire le lien entre les fontaines et notre interface web, garantissant de bonnes performances grâce à la gestion asynchrone.

Nous avons hésité avec Flask, également très populaire en Python, mais celui-ci est plus minimaliste et demande souvent d’ajouter plusieurs modules pour atteindre le même niveau de fonctionnalités. Django REST Framework était une autre option, mais il est plus adapté à des projets web lourds avec gestion de modèles complexes, ce qui ne correspondait pas à nos besoins.


## Frontend – ReactJS

Pour la partie interface utilisateur, nous avons choisi ReactJS.

C’est un framework JavaScript orienté composants, ce qui nous permet de construire une interface claire, modulaire et facilement maintenable. Dans notre cas, l’application web sert principalement à la page d'administration.

React s’intègre très bien avec Firebase, que nous utilisons comme base de données, et facilite les échanges avec notre API via des requêtes HTTP.
Nous avons envisagé Vue.js ou Angular, mais React offre un excellent compromis entre simplicité, flexibilité et performance. Il bénéficie aussi d’une communauté très active et d’un grand nombre de bibliothèques utiles (par exemple pour les graphiques ou les animations).


## Base de données – Firebase

Pour la gestion et le stockage des données, nous avons retenu Firebase.

L’un des gros avantages de Firebase est son mode temps réel, ce qui nous permet d’afficher immédiatement sur le front-end les volumes d’eau consommés sans avoir à recharger la page. L’outil est aussi sans serveur, donc pas besoin de configurer ou de maintenir une base manuellement — ce qui est un vrai plus pour un projet d'intégration où l'on doit déjà passer beaucoup de temps sur d'autres aspects.

Firebase offre également des modules d’authentification et d’hébergement si on veut faire évoluer le projet vers une application plus complète.
Nous avons envisagé d’utiliser MariaDB ou PostgreSQL, mais ces solutions demandent plus de configuration serveur et ne sont pas pensées pour le temps réel dans leur version de base. Firebase est donc pour nous le choix le plus simple et le plus cohérent avec notre stack React/JS.


## Partie matérielle

Côté matériel, nous utilisons un Raspberry Pi 5.

Le besoin d'un Pi 5 se justifie par l'utilisation d'un écran embarqué à la fontaine, nécessitant donc un appareil plus puissant afin d'afficher les animations plus conséquentes de notre site.

Nous utilisons également une pompe pour faire circuler l’eau, ainsi qu’un flotteur permettant de détecter lorsque le réservoir est vide.

L’armature de la fontaine sera réalisée en bois afin d’assurer un montage simple, économique et facilement modifiable en cas d’ajustement au niveau de la structure physique.
Un système de drainage de l’eau sera intégré, accompagné de différents accessoires, tels que des entonnoirs, pour diriger proprement l’eau vers les gourdes. La réserve d’eau pourra être remplacée sans difficulté, et le réservoir de drainage sera conçu pour être facilement vidé.

Un système antichute, basé sur un pied lourd provenant d’une lampe, sera utilisé pour garantir la stabilité de la fontaine.
Enfin, des boutons imprimés en 3D, soigneusement intégrés à la structure, assureront une utilisation fluide et sans imprévus.

## Outils et workflow

Pour le développement collaboratif, nous utilisons GitHub pour le versionnement du code et la gestion des branches.
Github Projects nous sert pour la gestion des tâches et l'organisation des sprints.

Nous utilisons Clockify comme gestionnaire de temps, il est gratuit et facile d'utilisation, permettant de répartir le temps passé sur différentes tâches séparées par tags.

Nous utilisons également docker pour le déploiement, lui aussi facile d'utilisation, isolé et reproductible.
Il reste léger avec des images simple à gérer et à reconstruire, cela facilite le déploiement, éventuellement de manière automatique.