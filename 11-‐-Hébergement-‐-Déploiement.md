Expliqer   l'hébergement de votre application. (Comment est-ce hébergé, quelles   configuration, comment le mettre en place, ...)
--
Expliqer le déploiement de   votre application.

# Voici les différentes méthodes dh'hébergement envisagées

| Option | Description | Avantages | Inconvénients | Coût estimé |
|--------|-------------|-----------|---------------|-------------|
| **1. Firebase Hosting** | Héberge un site statique (ex: build React) avec intégration Firestore / Auth / Functions. | - Intégration parfaite avec Firebase <br> - Déploiement simple (`firebase deploy`) <br> - HTTPS et CDN inclus <br> - Rollback facile | - Pas de backend Python possible <br> - Limité aux apps statiques | Gratuit (<10 Go), puis ~0,026 $/Go |
| **2. Vercel / Netlify** | Plateformes modernes pour héberger du front JavaScript avec fonctions serverless. | - Build & déploiement automatiques <br> - CDN + HTTPS <br> - Simple à utiliser | - Fonctions serverless limitées <br> - Pas optimal pour backend FastAPI | Gratuit (projets simples) |
| **3. Docker + VPS** | Déploiement dans un conteneur Docker sur un serveur VPS. | - Contrôle total <br> - Scalable <br> - Peut héberger plusieurs services | - Configuration plus complexe <br> - Maintenance serveur | ~5–10€/mois |
| **4. GitHub Pages** | Hébergement gratuit pour sites statiques. | - 100% gratuit <br> - Facile <br> - Intégration GitHub | - Pas de backend possible <br> - Pas de build automatique | Gratuit |
| **5. Google Cloud Storage + Load Balancer** | Build React stocké dans un bucket GCP et servi via un load balancer. | - Très scalable <br> - Production-ready | - Mise en place complexe <br> - Surdimensionné pour un projet scolaire | Coût selon trafic |
| **6. Render** | Héberge des services backend (FastAPI), bases de données, workers… | - Support natif de FastAPI/Python <br> - HTTPS auto <br> - Déploiement GitHub <br> - Pas de maintenance serveur | - Mise en veille sur plan gratuit <br> - Temps de cold start | Gratuit (plan Free), plans Pro à partir de 7–10€/mois |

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

---------------------------------------------------

# ***CEPENDANT***

---------------------------------------------------

### Ajustements et alternatives à prévoir

Actuellement, notre solution consiste à héberger le front-end et le back-end sur Render. Ce choix est particulièrement adapté à notre projet, car il permet d’avoir l’intégralité de l’application sur une seule plateforme, avec une configuration simplifiée et un déploiement unifié. Toutefois, certains points doivent être anticipés pour garantir un fonctionnement optimal.

Render fournit automatiquement :

* un nom de domaine pour chaque service

* un certificat HTTPS

* une configuration réseau sécurisée

Cela signifie qu’aucune manipulation réseau ou configuration complexe ne sont nécessaires (contrairement aux déploiements locaux sur Raspberry Pi).
Le front React et l’API FastAPI deviennent immédiatement accessibles depuis n’importe quel navigateur, sans tunnel ni ouverture de ports.


Dans le cadre d’un prototype, Render est parfaitement adapté.
Cependant, pour des solutions plus complexes ou très scalables, d’autres options existent :

* Firebase Hosting + Functions : idéal pour une architecture 100% serverless, mais nécessite de réécrire le backend en JavaScript/TypeScript.

* VPS + Docker : flexible et robuste, mais demande plus de configuration et de maintenance.

* Railway : similaire à Render, très simple et efficace pour FastAPI.

Dans notre cas, ces alternatives ne sont pas nécessaires grâce à la simplicité et l’efficacité de Render.

---

### Conclusion

Pour notre prototype, **Firebase Hosting + Renderer pour le Front et le Back est adequat, Celle ci permets un deploiment rapide de nos services.

