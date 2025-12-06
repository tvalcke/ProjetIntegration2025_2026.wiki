Expliqer   l'hébergement de votre application. (Comment est-ce hébergé, quelles   configuration, comment le mettre en place, ...)
--
Expliqer le déploiement de   votre application.

# Voici les différentes méthodes dh'hébergement envisagées

Option | Description | Avantages | Inconvénients | Coût estimé
-- | -- | -- | -- | --
1. Firebase Hosting | Héberge directement un site statique (ex : build React), avec intégration Firestore / Auth / Functions. | - Intégration parfaite avec Firebase   - Déploiement ultra simple (firebase deploy)  - HTTPS + CDN inclus  - Versionnage & rollback | - Pas de backend Python possible  - Pas adapté aux APIs FastAPI | Gratuit (<10 Go) puis ~0,026 $/Go
2. Vercel / Netlify | Plateformes modernes pour héberger le front (React, Next, Vue…), avec fonctions serverless. | - Déploiement automatique depuis GitHub  - CDN + HTTPS  - Simple à configurer | - API serverless limitée (10–30 s)  - Pas optimal pour backend persistant | Gratuit pour petits projets
3. Docker + VPS | On embarque l’app dans un conteneur Docker et on la déploie sur un VPS (OVH, Hetzner…). | - Contrôle total  - Peut héberger backend + services  - Scalable | - Configuration technique lourde  - Maintenance continue | ~5–10€/mois
4. GitHub Pages | Hébergement 100% gratuit uniquement pour sites statiques. | - Gratuit  - Simple  - Intégré à GitHub | - Pas d’API possible  - Pas de backend | Gratuit
5. Google Cloud Storage + Load Balancer | Héberge un site statique dans un bucket GCP, servi via un load balancer. | - Haute disponibilité  - Scalabilité professionnelle | - Très complexe  - Surchargé pour un projet scolaire | Coût selon trafic
6. Render | Plateforme d’hébergement simplifiée pour services backend (FastAPI), workers, bases de données et static web. | - Déploiement automatique depuis GitHub  - Supporte Python/FastAPI nativement  - HTTPS auto  - Pas de maintenance serveur  - Gratuit en mode test | - Mise en veille des free plans (cold start)  - Limité si beaucoup de trafic | Gratuit (plan free)  Plans pro dès 7–10€/mois

</body></html><!--EndFragment-->
</body>
</html>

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

Actuellement, notre solution **Firebase Hosting + FastAPI sur Raspberry Pi** fonctionne bien pour le prototype. Cependant, il y a quelques points à prendre en compte pour que tout se passe au mieux :  

#### 1. CORS et accès à l’API
Le front React est hébergé sur Firebase Hosting tandis que FastAPI tourne sur le Raspberry Pi. Il faudra donc **configurer correctement CORS** sur FastAPI pour que le front puisse communiquer avec le backend.  
Sans cette configuration, les appels API risquent d’être bloqués par le navigateur pour des raisons de sécurité.

#### 2. Accès externe et HTTPS
Pour que l’application web fonctionne hors du réseau local, le Raspberry Pi doit être accessible depuis Internet.  
Deux solutions possibles :  
- **Ouvrir un port** sur notre box/routeur et sécuriser l’accès avec HTTPS (par exemple via Let’s Encrypt).  
- Utiliser un **tunnel sécurisé** (Cloudflare Tunnel, Ngrok…) pour exposer l’API sans se compliquer avec la config réseau.

#### 3. Maintenance et fiabilité
Comme le backend tourne sur le Raspberry Pi, il n’est pas managé. Une panne ou une mise à jour du Pi peut interrompre l’accès à l’API.  

Si le projet devait évoluer et être utilisé par plusieurs écoles/ entreprises, il serait préférable de **déplacer le backend sur un serveur cloud** (Railway ou Render par exemple), compatible Python/FastAPI. Cela simplifie la maintenance, garantit un accès HTTPS permanent et facilite l’évolution si le nombre de fontaines augmente.

#### 4. Alternative “tout-en-un” avec Firebase
Pour éviter de gérer un serveur séparé, il est possible de **réécrire le backend en Firebase Functions (Node.js)**.  

- **Avantages** : tout est sur Firebase, HTTPS automatique, CORS géré, pas de serveur à maintenir.  
- **Inconvénients** : il faudra passer de Python à JavaScript/TypeScript et certaines librairies Python ne seront plus disponibles.

---

### Conclusion

Pour notre prototype, **Firebase Hosting + FastAPI sur Raspberry Pi** peu suffire  

Pour un déploiement plus stable et évolutif, il faudra :  
- Configurer correctement CORS et HTTPS pour FastAPI,  
- Ou envisager de migrer le backend sur un serveur cloud ou vers Firebase Functions pour tout centraliser.  

Cette approche reste simple, sécurisée et compatible avec le front React, tout en laissant la porte ouverte à des améliorations
