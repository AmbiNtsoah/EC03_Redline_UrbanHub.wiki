#  Analyse de Qualité — SonarCloud

###  Objectif

Cette section présente les principales **alertes de qualité et de sécurité** identifiées par SonarCloud durant le développement du microservice.

Elle permet de :
- Comprendre les vulnérabilités détectées
- Identifier leurs causes
- Documenter les actions correctives
- Évaluer leur impact

---

## Issues critiques (Blocker)

### 1. Hardcoded bcrypt hash

| Élément | Détail |
|--------|--------|
| **Règle Sonar** | `Make sure this bcrypt password hash gets revoked, changed, and removed from the code.` |
| **Type** | Sécurité |
| **Gravité** | Blocker |

**Signification**  
Un hash de mot de passe bcrypt est présent directement dans le code source.

**Localisation**  
(ex: `auth/service.py`, ligne XX)

**Cause**  
- Donnée sensible utilisée en dur (hardcoded)
- Mauvaise gestion des secrets

**Impact**  
- Risque de compromission de comptes
- Violation des bonnes pratiques de sécurité

---

### 2. FastAPI Dependency Injection (Blocker)

| Élément | Détail |
|--------|--------|
| **Règle Sonar** | `Use "Annotated" type hints for FastAPI dependency injection.` |
| **Type** | Maintenabilité |
| **Gravité** | Major |

**Signification**  
Les dépendances FastAPI ne sont pas typées avec `Annotated`, ce qui réduit la clarté et la maintenabilité.

**Localisation**  
(ex: `routes/api.py`)

**Cause**  
- Utilisation d’anciens patterns FastAPI
- Typage incomplet

## Issues Low (Pas critique mais toujours des failles de securite)

### Merge this RUN instruction with the consecutive ones.