# ms_validateur_capteur
 
Microservice de validation de données capteurs pour la plateforme **UrbanHub**.  
Il expose une API REST qui reçoit des lectures de capteurs, les valide par rapport à des seuils métier définis dans `THRESHOLDS`, et retourne un statut de conformité.
 
---
 
## Table des matières
 
- [Prérequis](#prérequis)
- [Clonage du dépôt](#clonage-du-dépôt)
- [Installation des dépendances Poetry](#installation-des-dépendances-poetry)
- [Lancement du microservice localement](#lancement-du-microservice-localement)
- [Lancement via Docker](#lancement-via-docker)
- [Exécution des tests](#exécution-des-tests)
- [GitHub Secrets](#github-secrets)
- [Procédure d'ajout d'un nouveau capteur dans THRESHOLDS](#procédure-dajout-dun-nouveau-capteur-dans-thresholds)
---
 
## Prérequis
```
| Outil | Version minimale |
|---|---|
| Python | 3.12 |
| Poetry | 1.8+ |
| Docker & Docker Compose | 24+ (optionnel) |
| Git | 2.x |
```

Vérification rapide :
 
```bash
python --version      # Python 3.12.x
poetry --version      # Poetry 1.x.x
docker --version      # Docker 24.x.x
```
 
---
 
## Clonage du dépôt
 
```bash
git clone https://github.com/AmbiNtsoah/EC03_Redline_UrbanHub.git
cd EC03_Redline_UrbanHub
```

---
 
## Installation des dépendances Poetry
 
### 1. Créer et activer l'environnement virtuel

 
```bash
cd ms_validateur_capteur
poetry install
```
 
Cette commande lit `pyproject.toml` et `poetry.lock`, puis installe toutes les dépendances (production **et** développement).
 
### 2. Activer le shell Poetry
 
```bash
poetry shell
```
 
Vous êtes maintenant dans l'environnement isolé `ms-validateur-capteur-py3.12`.

---
 
## Lancement via Docker
 
### Build et démarrage
 
```bash
docker compose up --build
```
 
### Arrêt
 
```bash
docker compose down
```
 
Le service est accessible sur le port défini dans `docker-compose.yml`
 
---
 
## Exécution des tests
 
### Tous les tests
 
```bash
poetry run pytest
```
 
### Avec rapport de couverture
 
```bash
poetry run pytest --cov=src --cov-fail-under=80 --cov-report=term-missing --cov-report=xml
```
 
Le rapport XML est généré dans `coverage.xml` (utilisé par les pipelines CI).
 
---
 
## GitHub Secrets
 
Le pipeline CI/CD (GitHub Actions) requiert les secrets suivants à configurer dans **Settings → Secrets and variables → Actions** du dépôt.
```
| Secret | Description |
|---|---|
| `SONAR_TOKEN` | Token d'authentification et d'analyse SonarCloud |
| `SNYK_TOKEN` | Clé secrète pour l'authentification snyk | 
| `GHCR_TOKEN` | Permission pour push les images sur ghcr.io| 
```
> **Comment ajouter un secret :**
> 1. Ouvrir le dépôt sur GitHub.
> 2. Aller dans **Settings** → **Secrets and variables** → **Actions**.
> 3. Cliquer sur **New repository secret**.
> 4. Renseigner le **Name** (exactement comme dans le tableau) et la **Value**.
> 5. Cliquer sur **Add secret**.
 
> ⚠️ Ne jamais committer de valeurs sensibles dans le code source. Toute clé accidentellement exposée doit être immédiatement révoquée et régénérée.
 
---
 
## Procédure d'ajout d'un nouveau capteur dans THRESHOLDS
 
Les règles de validation de chaque type de capteur sont centralisées dans :
 
```
src/domain/rules.py
```
 
### Structure de THRESHOLDS
 
```python
# src/domain/rules.py
 
THRESHOLDS = {
    "co2": {"moderate": 800, "critical": 1200},
    "temperature": {"moderate": 35, "critical": 40},
    "noise": {"moderate": 70, "critical": 85},
    "pm25": {"moderate": 25, "critical": 50},
}
```
 
### Étapes pour ajouter un nouveau capteur
 
**Étape 1 — Ouvrir `src/domain/rules.py`**
 
**Étape 2 — Ajouter l'entrée dans `THRESHOLDS`**
 
Ajoutez une nouvelle clé correspondant au `sensor_type` attendu dans les requêtes :
 
```python
THRESHOLDS: dict[str, dict] = {
    # ... capteurs existants ...
 
    "XXX": {                    # ← clé = sensor_type dans les requêtes
        "moderate": 300.0,           # valeur acceptable
        "critical": 5000.0,          # valeur critique
    },
}
```
 
**Étape 3 — Vérifier la cohérence avec les DTOs**
 
Assurez-vous que la valeur de `sensor_type` est bien acceptée par le validateur Pydantic dans `src/dto/request.py`. Si les types sont restreints par un `Literal` ou un `Enum`, ajoutez-y la nouvelle valeur.
 
```python
# src/dto/request.py  (exemple)
from typing import Literal
 
class SensorReadingRequest(BaseModel):
    sensor_type: Literal["temperature", "humidity", "co2"]  # ← ajouter ici
    value: float
    unit: str
```
 
**Étape 4 — Écrire le test unitaire associé**
 
Dans `tests/test_validator.py`, ajoutez des cas de test couvrant :
 
- une valeur dans les limites → doit retourner `valid: true`
- une valeur en dessous du min → doit retourner `valid: false`
- une valeur au-dessus du max → doit retourner `valid: false`
 
**Étape 5 — Relancer les tests**
 
```bash
poetry run pytest
```
 
---
 
## Structure du projet
 
```
ms_validateur_capteur/
├── src/
│   ├── domain/
│   │   └── rules.py              # THRESHOLDS
│   ├── dto/
│   │   ├── request.py            # Schéma de la requête entrante
│   │   └── response.py           # Schéma de la réponse
│   ├── endpoints/
│   │   └── routes.py             # Définition des routes FastAPI
│   ├── ms_validateur_capteur/
│   │   └── service.py            # Logique applicative
│   └── validator.py              # Point d'entrée de l'application (app)
├── tests/
│   └── test_validator.py         # Tests unitaires et d'intégration
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml                # Dépendances et config Poetry
└── poetry.lock                   # Versions figées des dépendances
```
