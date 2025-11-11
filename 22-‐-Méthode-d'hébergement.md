# Voici les différentes méthodes dh'hébergement envisagées

| Option | Description | Avantages | Inconvénients | Coût estimé |
|--------|--------------|------------|----------------|--------------|
| **1. Firebase Hosting** | Service intégré à Firebase permettant d’héberger directement un site statique (React buildé) et de le connecter à Firestore / Functions. | - Intégration native avec Firestore et Functions  <br> - Déploiement simple via `firebase deploy` <br> - Certificat SSL automatique <br> - CDN mondial inclus <br> - Versionnage automatique et rollback facile | - Pas adapté pour apps nécessitant un backend non-Firebase ( pour nous c'est ok ) <br> - Personnalisation serveur limitée (pas de Node custom) | Gratuit (jusqu’à 10 Go stockage / 1 Go transfert) <br> Puis env. 0,026 $ / Go |
| **2. Vercel (ou Netlify)** | Plateformes modernes d’hébergement front-end, optimisées pour React, Next.js, Vue… en gros tous les nouveaux trucs à la mode | - Build et déploiement automatiques depuis GitHub <br> - CDN, HTTPS, rollback automatiques <br> - Possibilité de fonctions serverless simples (API routes) <br> - Intégration Firebase facile (en mode client) | - Fonctions serverless limitées (temps d’exécution max ~10 s) <br> - Moins adapté si beaucoup d’appels backend | Gratuit (petit projet comlme la fontaine) <br> Plans payants à partir de 20 $/mois |
| **3. Docker + VPS** | Hébergement d’un conteneur contenant le build React (Nginx) sur un VPS ou service PaaS. | - Très flexible (on contrôle tout) <br> - Compatible CI/CD <br> - Peut héberger d’autres services (monitoring, API REST, etc.) | - Est ce qu'on a vraiment envie de reconfig un vps 💀 <br> - Maintenance manuelle (sécurité, MAJ, backups) <br> - Pas forcément utile avec Firebase | Variable (OVH ~5 €/mois, Railway gratuit avec limite CPU) |
| **4. GitHub Pages** | Hébergement gratuit pour sites statiques à partir d’un dépôt GitHub. | - 100 % gratuit <br> - Intégration GitHub automatique <br> - Simple à mettre en place | - Pas de backend possible (uniquement fichiers statiques) <br> - Pas de build automatique (besoin d’action GitHub) <br> - Pas de CDN mondial performant | Gratuit |
| **5. Google Cloud Storage + Firebase** | Héberger le build React dans un bucket GCP, et servir via un load balancer HTTPS. | - Évolutif, professionnel <br> - Compatible avec Firebase Auth / Firestore <br> - Haute disponibilité | - Configuration plus complexe que Firebase Hosting <br> - Surdimensionné pour un projet scolaire | Payant (selon trafic, env. 0,12 $/Go stockage + 0,026 $/Go transfert) |

--------------------------

Selon ce que j'ai vu, **firebase hosting** me semble le plus adapté à la fontaine. L'hébergement et le backend seront suir la meme plateforme donc on n'aura pas à configuter d'API intermédiaire. Le déploiement avec via `firebase deploy` est visiblement assez simple et la sécurité se gère seule.

### Méthode de déploiement

1. **Builder le front React :**
```bash
npm run build
```
2. **Initialiser Firebase Hosting**
```bash
firebase init hosting
```
3. Choisir le dossier build comme répertoire public.
4 .Déployer :
```bash
firebase deploy
```
Après, l'app disponible en ligne avec HTTPS automatique, reliée directement à la base de données Firestore
