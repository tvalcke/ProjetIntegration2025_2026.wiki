# Sécurité — Mise en place et analyses

**Objectif :** documenter les risques, contre-mesures et éléments à sécuriser.

---

## 1. Contexte & périmètre

* **Front-end** : React (Render)
* **Back-end** : FastAPI (Render)
* **Base de données** : service managé ou Render
* **Prototype physique** : Raspberry Pi
* **Admin** : interface web

Périmètre : code, serveurs, DB, CI/CD, secrets, flux réseau, Pi.

---

## 2. Actifs à protéger

* Code source (front/back)
* Secrets & clés (JWT, API keys)
* Base de données (données utilisateurs, logs)
* API backend
* Infrastructure Render
* Raspberry Pi
* Comptes utilisateurs/admin
* Données en transit

---

## 3. Menaces principales

* API non authentifiée → fuite de données
* Vol de secrets via repo ou CI
* XSS sur admin
* CSRF sur endpoints stateful
* CORS mal configuré
* Injection SQL/NoSQL
* Attaques réseau sur Pi
* Privilèges excessifs
* Brute-force sur comptes admin

---

## 4. Contre-mesures

### 4.1 Authentification & JWT

* JWT pour admin (HS256/RS256), clé en variable d’environnement
* Refresh tokens et durée courte
* RBAC côté backend
* Rate-limiting et verrouillage de compte

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
import jwt

security = HTTPBearer()
JWT_SECRET = os.getenv("JWT_SECRET")

def verify_jwt(creds: HTTPAuthorizationCredentials = Depends(security)):
    try:
        return jwt.decode(creds.credentials, JWT_SECRET, algorithms=["HS256"])
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

### 4.2 Transport et CORS

* HTTPS obligatoire (Render fournit TLS)
* CORS limité à l’origine front

### 4.3 Secrets & code

* Secrets hors du repo (variables d’environnement)

### 4.4 CI/CD

* Tests unitaires et lint avant merge
* Pas de secrets dans CI logs

### 4.5 Raspberry Pi (prototype)

* Limiter services exposés
* Préférer un tunnel sécurisé pour accès externe (Cloudflare Tunnel)

---

## 5. Checklist déploiement

* Secrets hors repo
* HTTPS activé
* CORS limité
* JWT sécurisé et rotation
* Pi accessible uniquement via tunnel sécurisé si nécessaire

---
