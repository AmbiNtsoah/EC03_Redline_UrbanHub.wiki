# Microservice : Validateur de Capteur de Données

---

## Rôle du nouveau microservice

Le microservice **Validateur de Capteur** a pour mission de garantir la qualité et la cohérence des données provenant des capteurs IoT avant leur exploitation par les autres composants du système Urbanhub.

Ses responsabilités principales sont :

- Vérifier que le capteur est reconnu (`co2`, `temperature`, `noise`, `pm25`)
- Valider que la valeur est exploitable (type et cohérence)
- Appliquer des règles métier basées sur des seuils environnementaux
- Classifier les données selon leur niveau de criticité :
  - `normal`
  - `moderate`
  - `critical`
- Enrichir les données avec :
  - les seuils utilisés
  - un timestamp
- Retourner un format standardisé pour les microservices en aval

---

## Positionnement dans la chaîne des microservices

Le validateur s’inscrit dans le pipeline de traitement des données IoT :
```
collecte IoT
↓
[validator-service]
↓
Traitement d'evenement
```

### Rôle dans la chaîne :

- **Collecte et Traitement** : reçoit les données brutes du `iot-collector-service`
- **Transmission** : transmet des données fiables au `processing-service`
- **Impact** : évite la propagation de données erronées dans tout le système

---

## Lien avec les exigences non fonctionnelles environnementales (EX-ENV)

Ce microservice joue un rôle clé dans la gestion environnementale :

- **Fiabilité des données environnementales**  
  Assure que seules des données valides sont utilisées pour mesurer la qualité de l’air, du bruit, etc.

- **Réactivité aux situations critiques**  
  Permet d’identifier rapidement des niveaux dangereux (CO₂ élevé, pollution fine, bruit excessif)

- **Support à la prise de décision urbaine**  
  Fournit des données propres pour :
  - alertes publiques
  - décisions municipales
  - tableaux de bord smart city

- **Réduction des faux positifs / faux négatifs**  
  Évite des alertes inutiles ou des oublis critiques

---

## Technologies utilisées

- Python 3.12
- FastAPI (API REST)
- Pydantic (validation des données)
- Pytest (tests unitaires et intégration)
- Poetry (gestion des dépendances)
- Docker (conteneurisation)
- Psycopg (préparation pour PostgreSQL)

---

##  Prérequis pour le lancement local
Vous deviez vous assurer que ces technologies sont bien installe et configure sur votre environnement de travail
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