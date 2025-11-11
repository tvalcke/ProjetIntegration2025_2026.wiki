### A. Description textuelle complète permettant de BIEN comprendre l'objectif du projet <br>

Le projet consiste à concevoir et à construire un prototype de fontaine domestique équipée d'un débitmètre (ou d'un autre outil de mesure) afin de mesurer la quantité d'eau utilisée. L'idée principale est de quantifier les volumes d'eau consommés lors de l'utilisation, puis d'utiliser ces données pour estimer l'impact en termes de plastique évité, en particulier si l'utilisation de bouteilles en plastique (ou d'emballages jetables) est remplacée.

Le dispositif doit, d'une part, capturer le débit d'eau (volume, débit) et, d'autre part, traiter ces données pour en tirer des mesures exploitables : par exemple, le volume total d'eau distribué sur une période donnée, une comparaison avec l'utilisation équivalente de bouteilles en plastique, et donc le calcul de la quantité de plastique économisée. Le prototype comprendra un système matériel (capteur/débitmètre/calcul du temps d'écoulement, microcontrôleur, écran ou interface d'affichage et transmetteur pour transmettre les données) et un logiciel pour la collecte, l'analyse et la visualisation des données. À terme, l'idée est de connecter plusieurs prototypes à une base de données commune et d'afficher le volume total de plastique économisé par toutes les machines.

### A (suite). Maquettes ou schémas en support <br>

<img width="700" height="450" alt="SchemaUtil" src="https://github.com/user-attachments/assets/06d7821b-62ce-44b9-be9b-afb1e3a5e3aa" />

### B. Objectif / valeur ajoutée du projet pour le client et par rapport au solutions existantes <br>

A COMPLETER, REEL BUT DE LA FONTAINE

Au niveau des Objectifs de Développement Durable :

- ODD 6 (Eau propre et assainissement) : le projet participe à une meilleure conscience de la consommation d’eau, encourager son usage raisonné et diminuer le gaspillage. En mesurant précisément l’eau utilisée, on peut sensibiliser les usagers à limiter les utilisations inefficaces.

- ODD 9 (Industrie, innovation, infrastructure) : le projet est une innovation technique, mêlant capteurs, électronique, traitement de données. On construit une infrastructure domestique (le prototype de fontaine) pour une application concrète, ce qui nécessite recherche et développement, prototypage, test, itération.

- ODD 12 (Consommation et production responsables) : mesurer la quantité de plastique évitée s’inscrit directement dans une démarche de réduction des déchets plastiques. Le projet encourage à substituer les bouteilles plastiques par des usages plus durables (fontaine + eau courante) et à consommer de manière plus consciente.

- ODD 13 (Lutte contre le changement climatique) : bien que plus indirect, la réduction de la production, du transport et de l’élimination du plastique contribue à diminuer les émissions de gaz à effet de serre associées. De plus, améliorer l’efficacité de l’usage de l’eau (et éviter de transporter de l’eau embouteillée) peut avoir un effet favorable sur l’empreinte carbone.

### C. Liste des contraintes (techniques, financières, technologiques, utilisateurs, …) <br>

**Techniques**
- Le prototype repose sur un Raspberry Pi 5 pour le traitement et la transmission des données
- Le dispositif doit pouvoir transmettre les données vers une base centralisée (Firebase) pour permettre l’agrégation et le classement des données entre plusieurs fontaines
- Il est nécessaire de mesurer avec précision le débit et le volume d’eau distribué par la fontaine pour permettre le calcul fiable de plastique économisé
- Le projet inclut un système de création de session pour la connexion des utilisateurs à la machine, une fonctionnalité que l’équipe n’a jamais implémentée auparavant, ajoutant un niveau de complexité technique

**Financières**
- Le budget pour le prototype est limité, ce qui restreint le choix du matériel et des composants électroniques. Il faudra donc optimiser les achats et privilégier les solutions économiques tout en garantissant la fiabilité du système

**Technologiques**
- L’hébergement et le traitement des données reposent sur Firebase, qui offre des fonctionnalités pratiques mais présente des limitations liées aux quotas gratuits (nombre de requêtes, stockage, bande passante). Pour le projet, nous ne devrions pas rencontrer de problème de ce coté la 
- Il faudra concevoir le système en tenant compte de ces limites pour éviter les interruptions de service ou les surcoûts