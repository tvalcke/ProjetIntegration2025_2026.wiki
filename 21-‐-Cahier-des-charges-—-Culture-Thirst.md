
## 1. Résumé du projet

**Culture Thirst** est une petite application mobile destinée aux établissements scolaires. Elle encourage la réduction de l'utilisation de bouteilles en plastique jetables en suivant la consommation d'eau aux fontaines connectées. Chaque étudiant s'identifie dans l'application et scanne un QR code à la fontaine ; la quantité d'eau puis convertie en nombre de bouteilles économisées (1 L = 1 bouteille) et créditée sur son compte. Pour motiver l'engagement, chaque bouteille économisée débloque un poème (ex. Jean de La Fontaine) — d'où le nom « Culture Thirst ». L'application propose des classements en temps réel : par étudiant et par établissement.

---

## 2. Contexte et objectifs

* **Contexte :** Projet d'intégration (programmation + électronique) pour réduire les déchets plastiques en milieu scolaire.
* **Objectifs généraux :**

  * Mesurer et valoriser l'usage des fontaines à eau.
  * Réduire les achats de bouteilles plastiques par le biais d'une gamification culturelle.
  * Fournir des classements en temps réel pour stimuler la compétition saine entre élèves et établissements.

---

## 3. Périmètre du MVP (minimun viable product)

Le MVP couvre l'ensemble des fonctionnalités principales (petite app) :

* Inscription / authentification (Firebase Auth).
* Profil utilisateur affichant : nombre total de bouteilles économisées, meilleur classement atteint, classement actuel.
* Scannage d'un QR code à la fontaine pour lier la consommation à l'utilisateur.
* Enregistrement automatique de la quantité d'eau consommée (en litres), conversion en bouteilles, crédit sur le compte utilisateur.
* Classements en temps réel : étudiants (au sein d'un établissement) et établissements (tous les établissements connectés).
* Déblocage et affichage d'un poème par bouteille économisée (bibliothèque de poèmes simple ; 1 bouteille = 1 poème débloqué, possibilité d'accumulation).
* Admin minimal : gestion des fontaines et lecture des statistiques globales.
* Backend temps réel sur **Firebase Realtime Database** (ou Firestore si souhaité) et Cloud Functions pour logique serveur.
* Application mobile en **React Native**.

---

## 4. Utilisateurs cibles

* **Étudiants** : s'inscrire, scanner, consulter leurs économies et poèmes, participer au classement.
* **Administrateurs d'établissement** : consulter statistiques de consommation, installer et enregistrer des fontaines.
* **Techniciens / intégrateurs** : configurer l'électronique des fontaines (ESP32/ESP8266 ou équivalent) et le lier au backend.

---

## 5. Fonctionnalités détaillées

### 5.1. Authentification & compte

* Inscription par e‑mail / mot de passe ou via fournisseur (Google, Apple si possible).
* Profil : photo (option), nom, établissement, total bouteilles économisées, meilleur classement (historique), classement actuel.
* Option : vérification e‑mail et suppression de compte.

### 5.2. QR code & flux de scan

* Chaque fontaine affiche un QR code unique (imprimé / autocollant) représentant `fountainID` et éventuellement `endpoint`.
* Processus simplifié : l'utilisateur scanne le QR → l'app envoie une requête au backend (ou le device fontaine envoie la consommation) pour lier l'événement au userID.
* Deux modèles de mise en œuvre :

  1. **Modèle push depuis la fontaine (recommandé si le débitmètre est sur la fontaine)** : la fontaine mesure la quantité (débitmètre), puis envoie via Wi‑Fi/MQTT/HTTPS à Firebase l'événement `{fountainID, liters, timestamp, userID}`. Le `userID` est obtenu par le scan QR (affiché/expiré) ou via session temporaire.
  2. **Modèle scan-centric** : l'utilisateur scanne pour ouvrir une session ; la fontaine mesure la quantité et ferme la session avec l'ID de l'utilisateur.
* Protection anti-fraude : sessions limitées (ex. pas plus de X litres par minute), signature ou token à usage unique dans le QR, vérification côté serveur.

### 5.3. Conversion & poèmes

* Conversion simple : `bottles = floor(liters)` ou `bottles = round(liters)` selon le choix (privilégier floor pour éviter surcompensation).
* À chaque bouteille créditée, l'utilisateur débloque un poème (sélection aléatoire ou séquentielle depuis une bibliothèque intégrée). Poèmes courts pour lecture mobile.
* Stockage local/remote des poèmes débloqués (affichage et partage possible).

### 5.4. Classements (real-time)

* **Classement étudiants** : classement par établissement (filtrable par période : aujourd'hui, semaine, mois, total).
* **Classement établissements** : total de bouteilles économisées par établissement (global et par période).
* Mise à jour en temps réel via listeners Firebase.
* Affichage de la progression en temps réel (petit indicateur, ex. +3 bouteilles depuis connexion).

### 5.5. Notifications & gamification

* Notifications push : déblocage de poème, montée dans le classement, défis (ex : journée sans plastique).
* Badges (ex. 10 bouteilles, 50 bouteilles, 100 bouteilles).

### 5.6. Administration

* Dashboard Web (Firebase Hosting + React web ou simple page) : gestion des fontaines (activer/désactiver), consultation des logs, export CSV des consommations par établissement.

### 5.7. Sécurité & anti‑abus

* Authentification obligatoire pour créditer des bouteilles.
* Validation côté serveur des événements envoyés par les fontaines (timestamps, signatures, limites).
* Requêtes rate-limited, contrôle d’intégrité des capteurs et alertes si anomalies (ex. débit constant suspect).

---

## 6. Exigences non fonctionnelles

* **Temps réel** : latence de mise à jour des classements < 2s en conditions normales (dépend du backend et listeners Firebase).
* **Scalabilité** : architecture permettant d’ajouter plusieurs écoles/fonaines (Firebase scale automatique pour débuts).
* **Disponibilité** : tolérance aux coupures réseau côté mobile (mode offline -> queued events non sensibles) ; la fontaine doit bufferiser si pas de connexion.
* **Sécurité / confidentialité** : respecter la RGPD (droit à l'effacement, minimiser PII, stockage sécurisé).
* **Performance mobile** : app légère, animations simples.
* **Accessibilité** : texte lisible, boutons assez grands, support écran vertical.

---

## 7. Architecture technique (proposition)

* **Client mobile :** React Native (Expo ou bare RN selon besoin hardware) pour iOS & Android.
* **Backend :** Firebase Realtime Database (demandé) ou Firestore (à considérer) + Firebase Auth.
* **Fonctions serveur :** Firebase Cloud Functions pour : conversion liters→bottles, validation events, attribution de poèmes, mise à jour des leaderboards (transactions atomiques).
* **Stockage :** Firebase Storage pour images/poèmes si besoin.
* **Admin UI :** simple app web hébergée sur Firebase Hosting.
* **Matériel fontaine :** microcontrôleur Wi‑Fi (ESP32/ESP8266), débitmètre (capteur de flux d'eau), alimentation stable. Firmware en C++/Arduino ou MicroPython.
* **Communication fontaine→backend :** HTTPS POST vers Cloud Function ou via MQTT relay. Prévoir tokens d'authentification pour chaque fountainID.

---

## 8. Modèle de données (extrait)

* **users**: `{ userId, email, name, schoolId, totalBottles, bestRank, currentRank, poemsUnlocked:[poemId], createdAt }`
* **schools**: `{ schoolId, name, address, totalBottles, fountainIds:[] }`
* **fountains**: `{ fountainId, schoolId, locationDesc, lastSeen, status, token }`
* **consumptions**: `{ eventId, fountainId, userId, liters, bottles, timestamp }`
* **poems**: `{ poemId, title, author, text, lengthCategory }`
* **leaderboards**: computed or derived views (studentsBySchool/day/week/month, schoolsByTotal)

---

## 9. Cas d'utilisation (exemples)

1. **Scan & crédit** : Étudiant scanne QR → fontaine envoie `{userID, liters}` → Cloud Function convertit, met à jour `users.totalBottles`, écrit `consumptions` et met à jour leaderboards.
2. **Voir classement** : Étudiant ouvre écran Classement → app écoute leaderboards et affiche top N.
3. **Admin ajoute fontaine** : Admin enregistre `fountainID` dans le dashboard ; un token est généré pour le firmware.

---

## 10. Critères d'acceptation (tests)

* Inscription et login fonctionnels ; données utilisateur stockées.
* Scannage QR crée bien l'événement lié au userID et incrémente le bon nombre de bouteilles.
* Conversion liters→bottles conforme (ex. floor) et poème débloqué à chaque bouteille.
* Leaderboards se mettent à jour en temps réel après un événement de consommation.
* Dashboard admin peut lister fontaines et exporter statistiques.
* Contrôles anti‑abus : impossible de créditer plus que X litres/min sans alerte.

---

## 11. Scénarios de tests et QA

* Tests unitaires pour Cloud Functions (conversion / validation).
* Tests d'intégration : émulation d'événements depuis firmware vers backend.
* Tests UI : navigation, scan QR (mock), affichage de poèmes, leaderboards.
* Tests sécurité : tentative d'envoi de données non signées, injection, rate‑limit.

---

## 12. Déploiement & livrables

* Code mobile (React Native) + build APK/IPA.
* Backend Firebase (Rules, Database, Cloud Functions).
* Documentation d'installation pour la fontaine (schéma électronique, bill of materials, firmware deploy).
* Dashboard admin web.
* Guide utilisateur court pour élèves et administrateurs.

---

## 13. Contraintes & risques

* **Contrainte réseau** : fontaines en Wi‑Fi ; prévoir gestion hors-ligne.
* **Abus / fraude** : nécessité de vérifications côté serveur.
* **Protection de la vie privée** : si mineurs, prévoir consentements et anonymisation.
* **Maintenance matérielle** : capteurs qui dérivent, besoin de calibrage.

---
---

# Backlog — *Culture Thirst*

---

## Epic 1 : Authentification & Profil utilisateur

### **US1 — En tant qu’étudiant, je veux créer un compte pour accéder à mes statistiques.**

* **Tâches :**

  * [P1] Implémenter inscription via email/password (Firebase Auth).
  * [P1] Gérer la connexion et déconnexion.
  * [P2] Ajouter connexion via Google (Firebase OAuth).
  * [P2] Ajouter vérification e-mail.
  * [P3] Ajout option “supprimer mon compte” (GDPR).

---

### **US2 — En tant qu’étudiant, je veux voir mon profil avec mes statistiques.**

* **Tâches :**

  * [P1] Créer écran “Profil” (nom, établissement, bouteilles, meilleur rang, rang actuel).
  * [P1] Récupérer et afficher données Firebase (`users/{userId}`).
  * [P2] Ajouter avatar (upload → Firebase Storage).
  * [P3] Ajouter historique (bouteilles / sessions / poèmes débloqués).

---

## Epic 2 : Scan QR & Consommation d’eau

### **US3 — En tant qu’étudiant, je veux scanner le QR de la fontaine pour enregistrer ma consommation.**

* **Tâches :**

  * [P1] Créer écran “Scan” avec caméra (`expo-camera` / `react-native-qrcode-scanner`).
  * [P1] Lire QR contenant `fountainID` + token temporaire.
  * [P1] Envoyer `startSession(userId, fountainId)` à Firebase Cloud Function.
  * [P1] Recevoir confirmation et affichage “session en cours”.
  * [P2] Gérer erreurs (QR invalide, fontaine hors ligne).
  * [P3] Historiser les scans.

---

### **US4 — En tant qu’étudiant, je veux que ma consommation soit enregistrée automatiquement.**

* **Tâches :**

  * [P1] Cloud Function pour recevoir événement `{fountainId, liters, userId}`.
  * [P1] Conversion automatique liters → bottles (`bottles = floor(liters)`).
  * [P1] Mise à jour atomique de `users.totalBottles` et leaderboard.
  * [P2] Validation anti-fraude : max X L/min par session.
  * [P3] Envoi push “Félicitations, +1 bouteille économisée !”.

---

## Epic 3 : Poèmes & Gamification

### **US5 — En tant qu’étudiant, je veux débloquer un poème à chaque bouteille économisée.**

* **Tâches :**

  * [P1] Créer collection `poems` dans Firebase (id, titre, auteur, texte).
  * [P1] Cloud Function : lorsqu’une bouteille est ajoutée → choisir poème aléatoire.
  * [P1] Stocker poèmes débloqués dans `users.poemsUnlocked`.
  * [P1] Créer modal “Poème débloqué”.
  * [P2] Afficher l’historique de poèmes sur le profil.
  * [P3] Bouton “Partager le poème” (réseaux sociaux).

---

### **US6 — En tant qu’étudiant, je veux gagner des badges pour mes progrès.**

* **Tâches :**

  * [P2] Créer logique de badges (`10`, `50`, `100` bouteilles...).
  * [P2] Afficher badges dans le profil.
  * [P3] Notifications push lors d’un badge débloqué.

---

## Epic 4 : Classements (Leaderboards)

### **US7 — En tant qu’étudiant, je veux voir mon classement parmi les autres étudiants de mon établissement.**

* **Tâches :**

  * [P1] Structure `leaderboards/studentsBySchool/{schoolId}`.
  * [P1] Cloud Function pour mise à jour en temps réel à chaque incrément.
  * [P1] Écran “Classement” (liste triée, avatar, position).
  * [P2] Filtres : jour / semaine / mois / total.
  * [P3] Animation de progression (+3 bouteilles, etc.).

---

### **US8 — En tant qu’administrateur, je veux voir le classement des établissements.**

* **Tâches :**

  * [P1] Structure `leaderboards/schools`.
  * [P1] Cloud Function agrégée (somme des `school.totalBottles`).
  * [P1] Écran “Classement Écoles” (vue globale).
  * [P2] Filtres : période.
  * [P3] Graphiques / statistiques.

---

## Epic 5 : Administration

### **US9 — En tant qu’admin, je veux gérer les fontaines installées.**

* **Tâches :**

  * [P1] Dashboard web React (Firebase Hosting).
  * [P1] CRUD fontaines (`fountainId`, `schoolId`, `token`, `status`).
  * [P2] Export CSV (consommations / écoles).
  * [P3] Historique complet de consommation.

---

### **US10 — En tant que technicien, je veux configurer une fontaine connectée.**

* **Tâches :**

  * [P1] Générer un token d’appairage dans le dashboard.
  * [P1] Firmware ESP32 : lecture débitmètre, envoi `liters` via HTTPS vers Firebase.
  * [P2] Gestion reconnexion Wi-Fi / cache local.
  * [P3] Calibration et test débit.

---

## Epic 6 : Sécurité & Anti-abus

### **US11 — En tant qu’administrateur, je veux éviter les fraudes.**

* **Tâches :**

  * [P1] Token QR à usage unique (expirant).
  * [P1] Vérification timestamps et rate limiting.
  * [P2] Détection de sessions anormales (machine learning simple ou seuils).
  * [P3] Logs d’audit (tentatives rejetées).

---

## Epic 7 : Exigences transversales & non fonctionnelles

### **US12 — En tant qu’utilisateur, je veux que l’app soit fluide et accessible.**

* **Tâches :**

  * [P1] Utiliser React Native optimisé (Expo).
  * [P1] Gestion offline basique (sync différée).
  * [P2] Respect des standards d’accessibilité (taille texte, contraste).
  * [P3] Traduction FR/EN (facultative).

---
*Document généré par IA pour le projet Culture Thirst*
