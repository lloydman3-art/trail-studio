# Trail Studio

Application web mobile-first d'entraînement trail **100 % personnalisable par JSON**, conçue pour fonctionner hors-ligne et accueillir plusieurs utilisateurs grâce à un système de comptes locaux.

## Fonctionnalités

- **Système de comptes locaux (Connexion / Inscription)** : chaque utilisateur crée son compte (nom d'utilisateur + mot de passe haché en SHA-256) et dispose de son propre programme d'entraînement et de sa progression (séances validées, kilométrage réel, D+, DOMS, calibration GPS, check-list sac) stockés séparément dans `localStorage`.
- **Écran d'accueil (Onboarding)** : à la création d'un compte, 3 options claires sont proposées :
  1. **Importer mon JSON** (fichier `.json` ou copier-coller direct)
  2. **Comment créer mon JSON avec une IA** (guide + prompt prêt à copier en 1 clic)
  3. **Charger l'exemple (Métis Trail 2027)**
- **Assistant Prompt IA intégré** : copie en un clic d'un prompt structuré à donner à ChatGPT, Gemini ou Claude afin d'obtenir un JSON strictement compatible avec Trail Studio (incluant les balises dynamiques `{{Z1}}`–`{{Z5}}`).
- **Import / Export JSON complet** : met à jour instantanément toute l'interface (nom de la course, compte à rebours, lieux, macrocycles, semaines, séances, zones d'allures, sac et règles d'or).
- **Calibration GPS (Demi-Cooper & FC max)**, calcul des 5 zones, indice de monotonie de Foster, suivi DOMS 24h/48h, minuteur de récupération précis en arrière-plan et mode clair/sombre.

## Fichiers du dépôt

- `index.html` — Application complète autonome (HTML + CSS + JS, sans build requis).
- `mon-entrainement-metis-2027.json` — Export JSON autonome du plan d'entraînement **Métis Trail 2027** (4 semaines, 28 séances, zones, macrocycles, check-list et règles d'or), réimportable directement dans l'application.

## Comment utiliser son propre plan avec une IA

1. Ouvrez `index.html` dans votre navigateur et créez un compte.
2. Cliquez sur **Prompt IA** (dans la barre du haut ou dans l'onglet **Carnet & Sac**).
3. Cliquez sur **Copier le prompt IA**, puis collez-le dans ChatGPT, Gemini ou Claude en précisant votre objectif (course, date, distance, D+, lieu, VMA, jours d'entraînement).
4. Copiez le JSON retourné par l'IA (ou enregistrez-le en `.json`).
5. Cliquez sur **Importer** → collez le JSON ou choisissez votre fichier → **Mettre à jour l'app**.

## Structure JSON attendue (`schemaVersion: 1`)

Champs obligatoires :
- `athlete.goalName` : nom de la course / objectif
- `weeks` : tableau d'au moins 1 semaine, chacune contenant un tableau `sessions` non vide

Champs recommandés (valeurs par défaut appliquées si absents) :
- `athlete` : `location`, `subtitle`, `horizonTitle`, `blockLabel`, `goalDate` (`YYYY-MM-DD`), `goalDistanceKm`, `goalElevM`, `startDate`, `polesAllowed`, `estimatedVma`
- `goldenRules` : liste de règles clés affichées dans l'onglet **Carnet & Sac**
- `feelingsScale` : échelle de ressenti
- `zonesSpec` : définition des 5 zones `Z1`–`Z5`
- `macrocycles` : grandes phases de la préparation
- `gearChecklist` : check-list du sac de trail

> **Note sécurité / commercialisation** : la version actuelle fonctionne sans serveur (comptes stockés dans `localStorage` du navigateur). Pour une commercialisation multi-appareils avec abonnements et synchronisation cloud, il suffira de connecter l'authentification et le stockage de `trainingData` / `state` à un backend (ex. Firebase Auth + Firestore ou Supabase).