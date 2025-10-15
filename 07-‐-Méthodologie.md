## A. Bonnes pratiques de travail

L’équipe a décidé d’adopter plusieurs bonnes pratiques afin d’assurer une collaboration efficace et sécurisée tout au long du projet. Pour le travail quotidien, nous utilisons GitHub pour la gestion du code, des issues et du wiki, ainsi que Discord pour la communication rapide entre les membres. Le partage de documents se fait via Discord, et la gestion des tâches est assurée à l’aide des projets GitHub. Les membres s’engagent à répondre rapidement aux messages, idéalement sous 24 heures.

Concernant la sécurité, aucune donnée sensible (mot de passe, clé API, identifiant) ne doit apparaître dans le dépôt. Les fichiers contenant des informations confidentielles, comme les fichiers .env, sont exclus via .gitignore. Les accès aux différents outils sont limités aux membres du groupe et chacun veille à maintenir ses logiciels à jour. En cas de partage de matériel, chaque membre est responsable de son bon usage et de la sécurité des données. Les sauvegardes sont effectuées régulièrement afin d’éviter toute perte d’information.

Pour la gestion du matériel, chaque membre dispose de son propre poste de travail configuré selon les besoins du projet. Le matériel commun, s’il y en a, est répertorié dans un inventaire et doit être restitué en bon état après utilisation. Toute modification ou emprunt de matériel est noté afin d’assurer une bonne coordination entre les membres.

## B. Organisation du code

Le code du projet est structuré de manière claire et lisible afin de faciliter la maintenance et la collaboration. Il est organisé selon une architecture simple, et un fichier README.md à la racine expliquant la mise en place de l’environnement de développement. Les fichiers de configuration sont regroupés dans un dossier config ou sous la forme de fichiers .env.example.

## C. Utilisation de Git

Le dépôt Git est organisé de façon à favoriser un travail collaboratif clair et ordonné. La branche main correspond à la version stable du projet, tandis que la branche develop regroupe les dernières fonctionnalités validées. Chaque nouvelle fonctionnalité est développée sur une branche dédiée, nommée selon le format feature/nom-fonctionnalité, et les corrections de bugs sur une branche bugfix/nom-du-bug. Les commits doivent être clairs, concis et explicites, avec des messages normalisés tels que feat(login): ajout du système d’authentification.

Avant toute fusion dans develop ou main, une revue de code (pull request) est effectuée par au moins un autre membre du groupe. Les versions importantes du projet sont marquées par des tags ou des releases. Le fichier .gitignore permet d’exclure les fichiers temporaires, de build ou de configuration locale. Les conflits sont résolus en concertation et l’historique des commits publics n’est jamais réécrit. Ainsi, l’historique Git reste propre, lisible et traçable pour tous les membres de l’équipe.

## D. Communication et réunions

Les échanges au sein du groupe sont planifiés à l’avance afin de maintenir une bonne coordination. Une réunion hebdomadaire est organisée pour faire le point sur l’avancement du projet, répartir les tâches et identifier d’éventuels blocages. On fait un reunion de sprint a chaque fin de sprint en présentiel.

Chaque réunion suit une structure claire : chaque membre présente brièvement ses avancées, les difficultés rencontrées et les prochaines tâches prévues. Un compte rendu est rédigé à l’issue de chaque rencontre et partagé sur le wiki pour assurer la transparence et le suivi collectif. À la fin de chaque sprint, une courte rétrospective est organisée afin d’identifier les points positifs et les axes d’amélioration. Les membres s’engagent à tenir à jour leurs tâches dans le tableau de suivi et à respecter les décisions prises collectivement.