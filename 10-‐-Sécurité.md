# Sécurité — Mise en place et analyses

**Objectif :** documenter les risques, les contre-mesures et les éléments à sécuriser.

---

## 1. Contexte & périmètre

Le projet utilise un front-end en React et un back-end en FastAPI, tous deux hébergés sur Render. La base de données est soit un service managé, soit également sur Render. Un prototype physique est réalisé avec un Raspberry Pi, et une interface web est prévue pour l’administration.

Le périmètre de sécurité couvre le code, les serveurs, la base de données, le pipeline CI/CD, les secrets, les flux réseau ainsi que le Raspberry Pi.

---

## 2. Actifs à protéger

Les principaux éléments à sécuriser sont le code source du front-end et du back-end, les secrets et clés telles que les JWT et les API keys, la base de données contenant les informations utilisateurs et les logs, l’API backend, l’infrastructure Render, le Raspberry Pi, les comptes utilisateurs et administrateurs ainsi que les données transitant sur le réseau.

---

## 3. Menaces principales

Les risques identifiés incluent les API non authentifiées pouvant provoquer des fuites de données, le vol de secrets via les dépôts ou le pipeline CI/CD, les attaques XSS sur l’interface admin, les attaques CSRF sur les endpoints stateful, une mauvaise configuration des CORS, des injections SQL ou NoSQL, les attaques réseau ciblant le Raspberry Pi, l’octroi de privilèges excessifs et les tentatives de brute-force sur les comptes administrateurs.

---

## 4. Contre-mesures

### 4.1 Authentification & JWT

Pour l'administration, l'authentification repose sur des JWT sécurisés utilisant HS256, avec des clés stockées dans des variables d'environnement. Les jetons ont une durée de vie courte, prennent en charge les mécanismes de rafraîchissement et intègrent le RBAC avec limitation du débit et verrouillage des comptes après plusieurs tentatives infructueuses.

* Paramètres de sécurité des cookies

Les JWT sont stockés dans des cookies sécurisés, avec secure=True appliqué en production via JWT_SECURE_ENV. Le backend définit les cookies à l'aide de response.set_cookie(key=« access_token », value=access_token, httponly=True, secure=JWT_SECURE_ENV, samesite=JWT_SAMESITE_ENV, max_age=JWT_EXPIRY_MINUTES * 60, domain=JWT_Domain, path="/") pour la protection XSS et CSRF.

* Alignement de la production

En production, secure=True garantit une transmission exclusivement HTTPS, httponly=True empêche l'accès JavaScript et samesite (par exemple, « Strict » ou « Lax ») bloque les requêtes intersites. Une valeur max_age courte correspond à l'expiration du jeton, avec domain/path pour un accès à l'ensemble du site.


### 4.2 Transport et CORS

Toutes les communications se font via HTTPS, fourni par Render. Les CORS sont strictement limités à l’origine du front-end pour réduire les risques de fuite ou d’exploitation.

### 4.3 Secrets & code

Les secrets sont stockés hors du dépôt de code, exclusivement sous forme de variables d’environnement afin d’éviter toute exposition accidentelle.

### 4.4 CI/CD

Le pipeline CI/CD inclut des tests unitaires avant chaque merge. Les logs de CI ne doivent jamais contenir de secrets.

### 4.5 Raspberry Pi (prototype)

Le Raspberry Pi expose le minimum de services possible. Pour les accès externes, il est recommandé d’utiliser un tunnel sécurisé, par exemple via Cloudflare Tunnel.

---

## 5. Checklist de déploiement

Avant chaque déploiement, il est essentiel de vérifier que les secrets ne sont pas dans le code, que HTTPS est activé, que les CORS sont correctement configurés, que les JWT sont sécurisés et rotatifs, et que le Raspberry Pi n’est accessible qu’à travers un tunnel sécurisé si nécessaire.
