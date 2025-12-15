A. Test   unitaires + code coverage

B. Tests d'intégration

C. Tests End 2 End

D. Tests physiques

E. Bilan  (Qu'avez-vous réalisé comme tests ? Quand ?   Comment ? De Quel type ? Que lest votre point de vue ? )

# Tests réalisés – CI Pipeline

## A. Tests unitaires + code coverage

Le pipeline CI inclut des tests unitaires pour le front-end et le back-end.  

- **Front-end** : les tests sont exécutés avec **Jest**, dans le répertoire `./tests/tristan`. Ces tests couvrent principalement les composants React et les fonctions utilitaires.  
- **Back-end** : les tests unitaires sont réalisés avec **pytest**, y compris `pytest-asyncio` pour les fonctions asynchrones et `httpx` pour simuler des requêtes HTTP. Les fichiers de test sont situés dans `./tests/thomasgirboux`.  
- **Code coverage** : le pipeline ne mentionne pas explicitement la génération de rapports de couverture, mais Jest et pytest supportent tous deux cette fonctionnalité si besoin.

---

Thomas Préat:

- Mes tests se basent sur le fichier main.py qui tourne directement sur le raspi dans la fontaine, je teste mes méthodes d'envoi vers firebase, les différentes conditions de mon code etc... j'ai un code coverage qui est de 87%, cela s'explique par le nombre important d'éléments de mon code qui dépendent du raspi, des boutons, la pompe,... j'ai pu mock une partie de ces éléments mais pas tout, ce qui n'est pas passé en revue sur le code est passé en revue dans mes tests physiques.
---

## B. Tests d'intégration

Le pipeline CI ne montre pas de tests d'intégration explicites. Cependant, les tests back-end avec `httpx` peuvent inclure des appels simulés à des endpoints, ce qui peut être considéré comme des tests d’intégration partiels entre les fonctions FastAPI et les routes.

---

## C. Tests End-to-End

Aucun test E2E n’est défini dans ce pipeline. Aucun framework comme Cypress ou Playwright n’est utilisé pour simuler un parcours utilisateur complet entre le front-end et le back-end.

---

## D. Tests physiques

Le pipeline ne couvre pas les tests physiques liés au Raspberry Pi ou aux prototypes matériels. Ces tests doivent être réalisés séparément, probablement en environnement local ou sur le matériel réel.
Des tests de fuite d’eau et de résistance aux chutes ont également été effectués sur la fontaine, afin de simuler d’éventuels imprévus. Ces essais permettent d’adapter la fontaine à un environnement scolaire et d’en assurer la fiabilité.

---

Thomas Préat:

Pour la partie physique, j'ai du réaliser des tests de différents aspects:

- Le cablage, que ce soit pour m'assurer de son bon fonctionnement, ou de sa robustesse, que les cables ne se détachent pas au moindre mouvement
- Les éléments électroniques, les boutons, transistors ou équivalents, devaient être testé pour assurer le bon fonctionnement du système
- L'alimentation, de nombreuses heures ont été dédiées à trouver une alimentation qui produit un débit stable pour la pompe
- Le débit, une fois l'alimentation choisie il fallait faire de nombreux tests du débit de la pompe par rapport au débit annoncé par l'écran de la fontaine

## E. Bilan

Dans ce pipeline CI, nous avons réalisé principalement des **tests unitaires** sur le front-end et le back-end.  
- **Quand ?** Les tests s’exécutent automatiquement à chaque push ou pull request sur la branche `main`.  
- **Comment ?** Le front-end utilise Jest, le back-end pytest avec des dépendances supplémentaires pour l’asynchrone et les requêtes HTTP.  
- **Type de tests ?** Principalement unitaires, avec quelques aspects pouvant toucher l’intégration côté back-end.  

**Point de vue :** Le pipeline CI assure une couverture de base sur le code et permet de détecter rapidement les régressions. Pour un projet complet, il serait souhaitable d’ajouter des tests d’intégration plus poussés, des tests E2E pour valider les parcours utilisateur, ainsi que des tests physiques sur le Raspberry Pi.

La fontaine physique est testée aussi bien physiquement que logiquement
***
