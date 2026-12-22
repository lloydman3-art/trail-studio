# Trail Studio

Application web mobile-first d'entraînement trail **100 % personnalisable par JSON**, connectée à **Supabase** pour la gestion sécurisée des comptes et la synchronisation multi-appareils.

## Fonctionnalités

- **Comptes sécurisés dans le cloud (Supabase Auth)** : inscription / connexion par e-mail et mot de passe. Aucun mot de passe n'est stocké dans le code source ni dans le navigateur.
- **Synchronisation automatique (`public.user_training`)** : le programme JSON personnalisé (`training_data`) et toute la progression (`progress_state` : séances validées, km/D+ réels, DOMS, calibration GPS, check-list sac) sont sauvegardés dans Supabase et mis en cache localement (`localStorage`) pour une ouverture rapide et une résilience hors-ligne.
- **Écran d'accueil (Onboarding)** : à la création d'un compte, 3 options claires sont proposées :
  1. **Importer mon JSON** (fichier `.json` ou copier-coller direct)
  2. **Comment créer mon JSON avec une IA** (guide + prompt prêt à copier en 1 clic)
  3. **Explorer le programme Démo (Trail 30 km)** — plan type générique de 4 semaines (`Trail des Crêtes 30K`, 30 km / 1 500 m D+)
- **Assistant Prompt IA intégré** : copie en un clic d'un prompt structuré à donner à ChatGPT, Gemini ou Claude afin d'obtenir un JSON strictement compatible avec Trail Studio (incluant les balises dynamiques `{{Z1}}`–`{{Z5}}`).
- **Import / Export JSON complet** : met à jour instantanément toute l'interface (nom de la course, compte à rebours, lieux, macrocycles, semaines, séances, zones d'allures, sac et règles d'or).
- **Calibration GPS (Demi-Cooper & FC max)**, calcul des 5 zones, indice de monotonie de Foster, suivi DOMS 24h/48h, minuteur de récupération précis en arrière-plan et mode clair/sombre.

## Fichiers du dépôt

- `index.html` — Application complète autonome (HTML + CSS + JS, sans build requis, SDK Supabase chargé via CDN).
- `mon-entrainement-metis-2027.json` — Export JSON autonome du plan d'entraînement **Métis Trail 2027** (4 semaines, 28 séances, zones, macrocycles, check-list et règles d'or), réimportable directement dans l'application.

## Configuration Supabase requise

Exécutez ce SQL dans **Supabase → SQL Editor** :

```sql
create table if not exists public.user_training (
  user_id uuid primary key references auth.users(id) on delete cascade,
  username text,
  training_data jsonb,
  progress_state jsonb,
  updated_at timestamptz default now()
);

alter table public.user_training enable row level security;

grant usage on schema public to authenticated;
grant select, insert, update, delete on table public.user_training to authenticated;

drop policy if exists "Users manage own training" on public.user_training;
create policy "Users manage own training"
on public.user_training
for all
to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

Dans **Supabase → Authentication → URL Configuration**, ajoutez l'URL publique de votre application (ex. GitHub Pages) dans **Site URL**.

## Comment utiliser son propre plan avec une IA

1. Ouvrez l'application et créez un compte avec votre adresse e-mail et votre mot de passe.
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