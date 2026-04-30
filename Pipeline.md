# Pipeline CI/CD — MS6 Validateur de données capteur
 
> **Plateforme :** GitHub Actions
> **Fichier :** `.github/workflows/ms6_validateur.yml`
 
---
 
## Table des matières
 
- [Vue d'ensemble](#vue-densemble)
- [Déclencheurs](#déclencheurs)
- [Schéma de la pipeline](#schéma-de-la-pipeline)
- [Jobs et Steps](#jobs-et-steps)
  - [Job 1 — Tests](#job-1--tests)
  - [Job 2 — Code Quality](#job-2--code-quality)
  - [Job 3 — Build Docker Image](#job-3--build-docker-image)
  - [Job 4 — Deploy to Staging](#job-4--deploy-to-staging)
- [Chaîne de dépendances](#chaîne-de-dépendances)
- [Secrets requis](#secrets-requis)
- [Politique de blocage](#politique-de-blocage)
---
 
## Vue d'ensemble
 
Cette pipeline automatise le cycle complet **test → qualité → build → déploiement** du microservice `ms_validateur_capteur`. Elle est déclenchée sur les branches `main` et `develop` et ne s'active que lorsque des fichiers du microservice ou du workflow lui-même sont modifiés, évitant ainsi des exécutions inutiles.
 
Les 4 jobs s'enchaînent séquentiellement : un job ne démarre que si le précédent a réussi.
 
```
push / pull_request
        │
        ▼
  ┌───────────┐
  │   Tests   │  ← pytest + couverture ≥ 80 %
  └─────┬─────┘
        │ needs: test
        ▼
  ┌───────────────┐
  │ Code Quality  │  ← flake8 + SonarCloud + Snyk
  └──────┬────────┘
         │ needs: quality
         ▼
  ┌──────────────────┐
  │ Build Docker     │  ← docker build
  └──────┬───────────┘
         │ needs: build
         ▼
  ┌──────────────────┐
  │ Deploy Staging   │  ← SSH → docker run
  └──────────────────┘
```
 
---
 
## Déclencheurs
 
La pipeline se déclenche dans deux situations.
 
**Sur `push`** vers `main` ou `develop`, uniquement si les fichiers modifiés appartiennent à l'un de ces chemins :
 
- `ms_validateur_capteur/` — tout fichier du microservice
- `.github/workflows/ci_validateur.yml` — le fichier de la pipeline elle-même
**Sur `pull_request`** ciblant `main` ou `develop`, avec les mêmes filtres de chemin (pattern `**` pour récursivité complète sur le microservice).
 
> Ce filtre `paths` est un mécanisme d'optimisation : dans un monorepo contenant plusieurs microservices, seule la pipeline du service concerné est exécutée.
 
---
 
## Schéma de la pipeline
 
```
Événement Git (push / PR)
│
├─ Filtre paths ──► ms_validateur_capteur/** ou ci_validateur.yml ?
│                       │ Non → pipeline ignorée
│                       │ Oui
│                       ▼
│             ┌─────────────────────────────────────────────────────────┐
│             │  JOB 1 · Tests                    ubuntu-latest         │
│             │  working-dir: ms_validateur_capteur                     │
│             │  ─────────────────────────────────────────────────────  │
│             │  checkout → setup Python 3.11 → install Poetry 2.3.2   │
│             │  → poetry lock → poetry install                         │
│             │  → pytest --cov=src --cov-fail-under=80 --cov-report=xml│
│             └────────────────────────┬────────────────────────────────┘
│                                      │ needs: test
│             ┌────────────────────────▼────────────────────────────────┐
│             │  JOB 2 · Code Quality             ubuntu-latest         │
│             │  working-dir: ms_validateur_capteur                     │
│             │  ─────────────────────────────────────────────────────  │
│             │  checkout (fetch-depth: 0) → setup Python 3.11          │
│             │  → install Poetry 2.3.2 → poetry lock → poetry install  │
│             │  → flake8 (max-line-length=120)                         │
│             │  → pytest --cov → reports/coverage.xml                  │
│             │  → SonarCloud scan                                      │
│             │  → npm install -g snyk → snyk auth                      │
│             └────────────────────────┬────────────────────────────────┘
│                                      │ needs: quality
│             ┌────────────────────────▼────────────────────────────────┐
│             │  JOB 3 · Build Docker Image       ubuntu-latest         │
│             │  ─────────────────────────────────────────────────────  │
│             │  checkout                                                │
│             │  → docker build -t validateur-capteur:latest            │
│             │     ./ms_validateur_capteur                             │
│             └────────────────────────┬────────────────────────────────┘
│                                      │ needs: build
│             ┌────────────────────────▼────────────────────────────────┐
│             │  JOB 4 · Deploy to Staging        ubuntu-latest         │
│             │  ─────────────────────────────────────────────────────  │
│             │  SSH → docker pull → docker stop → docker rm            │
│             │       → docker run -d -p 8000:8000                      │
│             └─────────────────────────────────────────────────────────┘
```
 
---
 
## Jobs et Steps
 
---
 
### Job 1 — Tests
```
| Propriété | Valeur |
|---|---|
| Nom affiché | `Tests` |
| Runner | `ubuntu-latest` |
| Répertoire de travail | `ms_validateur_capteur` |
| Dépend de | *(aucun — premier job)* |
| Bloquant | OUI |
```
Ce job est le **point d'entrée obligatoire** de la pipeline. Aucun job suivant ne s'exécute si les tests échouent ou si la couverture est insuffisante.

la commande --cov-fail-under=80 signifie que ce job echoue automatiquement si la couverture de test est inferieure a 80%

```
| # | Step | Description | Bloquant |
|---|---|---|---|
| 1 | `actions/checkout@v4` | Récupère le code source du dépôt | OUI |
| 2 | `actions/setup-python@v5` — version `3.11` | Configure l'interpréteur Python dans l'environnement du runner | OUI |
| 3 | `pip install "poetry==2.3.2"` | Installe le gestionnaire de dépendances Poetry en version fixée | OUI |
| 4 | `poetry lock` | Synchronise le fichier `poetry.lock` avec `pyproject.toml` pour éviter les conflits de version | OUI |
| 5 | `poetry install --no-interaction` | Installe toutes les dépendances (prod + dev) sans prompt interactif | OUI |
| 6 | `pytest --cov=src --cov-fail-under=80 --cov-report=xml` | Exécute les tests, mesure la couverture sur `src/`, **échoue si la couverture est inférieure à 80 %**, génère `coverage.xml` | OUI |
```

> **Variable d'environnement :** `PYTHONPATH=.` est définie pour que Python résolve les imports depuis la racine du microservice.
 
---
 
### Job 2 — Code Quality
```
| Propriété | Valeur |
|---|---|
| Nom affiché | `Code Quality` |
| Runner | `ubuntu-latest` |
| Répertoire de travail | `ms_validateur_capteur` |
| Dépend de | `test` |
| Bloquant | OUI |
```
Ce job regroupe **trois outils de qualité et de sécurité** : l'analyse syntaxique (flake8), l'analyse statique centralisée (SonarCloud) et l'audit des dépendances (Snyk).
```
| # | Step | Description | Bloquant |
|---|---|---|---|
| 1 | `actions/checkout@v4` avec `fetch-depth: 0` | Clone **l'historique Git complet** — requis par SonarCloud pour calculer les nouveaux problèmes introduits (blame analysis) | OUI |
| 2 | `actions/setup-python@v5` — version `3.11` | Configure Python 3.11 | OUI |
| 3 | `pip install "poetry==2.3.2"` | Installe Poetry en version fixée | OUI |
| 4 | `poetry lock` | Synchronise le lock file | OUI |
| 5 | `poetry install --no-interaction` | Installe les dépendances | OUI |
| 6 | `flake8 . --max-line-length=120 --extend-ignore=W292,W391` | Vérifie le style et la syntaxe Python. Longueur de ligne max : 120 caractères. Règles ignorées : `W292` (newline en fin de fichier) et `W391` (ligne vide en fin de fichier) | OUI |
| 7 | `pytest --cov=. --cov-report=xml:reports/coverage.xml` | Rejoue les tests pour générer le rapport de couverture dans `reports/coverage.xml`, consommé ensuite par SonarCloud | OUI |
| 8 | `SonarSource/sonarcloud-github-action@v3` | Envoie le code source, les tests et le rapport de couverture vers **SonarCloud** pour analyse statique approfondie (bugs, code smells, vulnérabilités, duplications). Paramètres clés : `projectKey`, `organization`, répertoires `src/` et `tests/`, version Python `3.11`, chemin du rapport de couverture | OUI |
| 9 | `npm install -g snyk` | Installe l'outil **Snyk** via npm pour l'audit des dépendances | OUI |
| 10 | `snyk auth ${{ secrets.SNYK_TOKEN }}` | Authentifie la session Snyk avec le token stocké dans les secrets GitHub | OUI |
```

> **Remarque :** le job installe Snyk et l'authentifie mais n'exécute pas `snyk test` explicitement dans le fichier fourni. Cette étape est préparatoire — le scan peut être ajouté avec `snyk test --all-projects`.
 
---
 
### Job 3 — Build Docker Image
```
| Propriété | Valeur |
|---|---|
| Nom affiché | `Build Docker Image` |
| Runner | `ubuntu-latest` |
| Répertoire de travail | *(racine du dépôt)* |
| Dépend de | `quality` |
| Bloquant | OUI |
```

Ce job construit l'image Docker du microservice à partir du `Dockerfile` présent dans `ms_validateur_capteur/`. Il ne pousse pas l'image vers un registry à ce stade.

```
| # | Step | Description | Bloquant |
|---|---|---|---|
| 1 | `actions/checkout@v4` | Récupère le code source, y compris le `Dockerfile` | OUI |
| 2 | `docker build -t validateur-capteur:latest ./ms_validateur_capteur` | Construit l'image Docker taguée `validateur-capteur:latest` en utilisant le contexte `./ms_validateur_capteur` | OUI |
```
> **Note :** l'image est construite localement sur le runner mais n'est pas persistée ni publiée dans ce job. Le job suivant (deploy) fait un `docker pull` depuis Docker Hub, ce qui implique qu'une étape de `docker push` est attendue entre les deux — à compléter dans la pipeline si ce n'est pas déjà géré ailleurs.
 
---
 
### Job 4 — Deploy to Staging
```
| Propriété | Valeur |
|---|---|
| Nom affiché | `Deploy to Staging` |
| Runner | `ubuntu-latest` |
| Répertoire de travail | *(racine du dépôt)* |
| Dépend de | `build` |
| Bloquant | OUI |
```
Ce job se connecte au serveur de staging via SSH et y déploie la nouvelle version du conteneur en remplacement de l'ancienne instance.
```
| # | Step | Description | Bloquant |
|---|---|---|---|
| 1 | `appleboy/ssh-action@v1.0.3` | Établit une connexion SSH vers le serveur de staging en utilisant les secrets `STAGING_HOST`, `STAGING_USER` et `STAGING_SSH_KEY`, puis exécute le script de déploiement suivant | OUI |
| 1a | `docker pull .../validateur-capteur:latest` | Télécharge la dernière image depuis Docker Hub | OUI |
| 1b | `docker stop validateur-capteur \|\| true` | Arrête le conteneur existant — le `\|\| true` évite un échec si aucun conteneur ne tourne | OUI |
| 1c | `docker rm validateur-capteur \|\| true` | Supprime l'ancien conteneur — idem, tolérant à l'absence | OUI |
| 1d | `docker run -d -p 8000:8000 --name validateur-capteur ...` | Lance le nouveau conteneur en mode détaché, expose le port `8000` | OUI |
```
 
> **Stratégie de déploiement :** stop → remove → run (recréation simple). Pour un déploiement sans interruption, envisager `docker compose up -d` avec une politique de redémarrage ou une stratégie blue/green.
 
---
 
## Chaîne de dépendances
 
```
test ──► quality ──► build ──► deploy-staging
```
 
Chaque job est conditionné à la réussite du précédent via `needs`. Si l'un échoue, tous les jobs en aval sont automatiquement annulés.
 
---
 
## Secrets requis
```
| Secret | Utilisé dans le job | Description |
|---|---|---|
| `SONAR_TOKEN` | Code Quality | Token d'authentification SonarCloud |
| `SNYK_TOKEN` | Code Quality | Token d'authentification Snyk |
```
> Ajouter ces secrets dans **Settings → Secrets and variables → Actions** du dépôt GitHub.
 
---
 
## Politique de blocage
```
| Condition | Comportement |
|---|---|
| Couverture de tests < 80 % | Job `test` échoue — toute la pipeline est arrêtée |
| Erreur de syntaxe flake8 | Job `quality` échoue — build et déploiement annulés |
| Échec du scan SonarCloud | Job `quality` échoue selon la Quality Gate configurée |
| Échec du `docker build` | Job `build` échoue — déploiement annulé |
| Serveur staging injoignable | Job `deploy-staging` échoue |
| Conteneur déjà arrêté au `docker stop` | OUI Toléré (`\|\| true`) — le déploiement continue |
```
