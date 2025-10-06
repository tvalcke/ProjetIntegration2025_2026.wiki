# Cahier des charges — *Culture Thirst*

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


*Document généré par IA pour le projet Culture Thirst — prêt à être ajusté selon vos préférences.*
