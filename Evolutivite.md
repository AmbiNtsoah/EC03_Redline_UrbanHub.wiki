# ms_validateur_capteur — Évolution
 
---
 
## Table des matières
 
- [Contexte du microservice](#contexte-du-microservice)
- [Évolution en 4 étapes](#évolution-en-4-étapes)
- [État actuel — Étape 2 : CI/CD conteneurisé](#état-actuel--étape-2--cicd-conteneurisé)
- [Projection cloud — Étape 3 : AWS EKS](#projection-cloud--étape-3--aws-eks)
- [Ce que la pipeline CI/CD prépare déjà pour le Cloud](#ce-que-la-pipeline-cicd-prépare-déjà-pour-le-cloud)
- [Feuille de route technique](#feuille-de-route-technique)
- [Glossaire](#glossaire)
---
 
## Contexte du microservice
 
`ms_validateur_capteur` est un microservice de la plateforme **UrbanHub**. Il reçoit des lectures brutes de capteurs IoT urbains (température, humidité, CO₂, etc.), les valide par rapport à des seuils métier définis dans `THRESHOLDS`, et retourne un statut de conformité à destination des autres microservices de la plateforme.
 
```
Capteur IoT
    │
    │  POST /validate  { sensor_type, value, unit }
    ▼
ms_validateur_capteur
    │
    │  { valid: true/false, sensor_type, value, threshold }
    ▼
Microservices consommateurs (alerting, stockage, dashboard…)
```
 
Sa nature **stateless** (aucun état persisté entre deux requêtes) et son **interface REST bien définie** en font un candidat naturel au déploiement Kubernetes : il peut être répliqué, mis à l'échelle et remplacé sans coordination complexe.
 
---
 
## Évolution en 4 étapes
 
Le microservice suit une trajectoire progressive du développement local vers une infrastructure cloud managée.
 
```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         TRAJECTOIRE D'ÉVOLUTION                              │
├──────────────┬─────────────────┬──────────────────────┬──────────────────────┤
│   ÉTAPE 1    │    ÉTAPE 2      │      ÉTAPE 3         │      ÉTAPE 4         │
│   Local      │   CI/CD +       │   AWS EKS            │   Production         │
│   Dev        │   Staging       │   (cible proche)     │   UrbanHub           │
│              │   ◄ ACTUEL ►    │                      │   (horizon)          │
├──────────────┼─────────────────┼──────────────────────┼──────────────────────┤
│ poetry run   │ GitHub Actions  │ kubectl apply        │ GitOps (ArgoCD)      │
│ uvicorn      │ docker build    │ EKS Cluster          │ HPA autoscaling      │
│ pytest local │ docker run SSH  │ ECR Registry         │ Service Mesh (Istio) │
│              │ SonarCloud      │ ALB Ingress          │ CloudWatch           │
│              │ Snyk            │ Secrets Manager      │ Multi-AZ             │
└──────────────┴─────────────────┴──────────────────────┴──────────────────────┘
```
 
---
 
## État actuel — Étape 2 : CI/CD conteneurisé
 
### Ce qui est en place
 
La pipeline GitHub Actions (`ci_validateur.yml`) orchestre 4 jobs séquentiels qui s'exécutent à chaque push sur `main` ou `develop` :
 
```
push / PR
   │
   ▼
┌──────────┐    ┌───────────────┐    ┌───────────┐    ┌─────────────────┐
│  Tests   │───►│ Code Quality  │───►│   Build   │───►│ Deploy Staging  │
│          │    │               │    │  Docker   │    │   (SSH)         │
│ pytest   │    │ flake8        │    │           │    │                 │
│ cov ≥80% │    │ SonarCloud    │    │ docker    │    │ docker pull     │
│          │    │ Snyk auth     │    │ build     │    │ docker run      │
└──────────┘    └───────────────┘    └───────────┘    └─────────────────┘
```
 
### Limites de l'étape actuelle

| Limitation | Impact | Solution à l'étape 3 |
|---|---|---|
| Déploiement par SSH sur VM unique | Pas de haute disponibilité — si la VM tombe, le service est indisponible | Pods Kubernetes répartis sur plusieurs nœuds |
| Mise à l'échelle manuelle | Impossible d'absorber un pic de charge IoT automatiquement | Horizontal Pod Autoscaler (HPA) sur EKS |
| Pas de rolling update | Interruption de service à chaque redéploiement (`stop → rm → run`) | Rolling update Kubernetes (zéro downtime) |
| Secrets en clair dans GitHub Secrets | Couplage fort avec GitHub, pas de rotation automatique | AWS Secrets Manager + External Secrets Operator |
| Image `docker build` sans push registry | L'image n'est pas versionée ni stockée de façon centralisée | AWS ECR avec tag par SHA de commit |

---
 
## Projection cloud — Étape 3 : AWS EKS
 
### Architecture cible
 
```
                        ┌─────────────────────────────────────────────┐
                        │               AWS Cloud                      │
                        │                                              │
  GitHub Actions        │  ┌──────────┐     ┌─────────────────────┐  │
  ─────────────         │  │  Amazon  │     │    Amazon EKS        │  │
  docker build          │  │   ECR    │────►│    Cluster           │  │
  docker push ─────────►│  │          │     │                      │  │
  kubectl apply         │  │ validateur│    │  ┌────────────────┐  │  │
                        │  │ capteur  │    │  │   Namespace    │  │  │
                        │  │ :v1.2.3  │    │  │  urbanhub      │  │  │
                        │  └──────────┘     │  │                │  │  │
                        │                   │  │  Pod  Pod  Pod │  │  │
                        │  ┌──────────┐     │  │  ┌──┐┌──┐┌──┐ │  │  │
  Capteurs IoT          │  │  AWS ALB │     │  │  │ms││ms││ms│ │  │  │
  ─────────────────────►│  │ Ingress  │────►│  │  └──┘└──┘└──┘ │  │  │
  POST /validate        │  │          │     │  │  replicas: 3   │  │  │
                        │  └──────────┘     │  └────────────────┘  │  │
                        │                   └─────────────────────────┘  │
                        └─────────────────────────────────────────────┘
```
 
### Ressources Kubernetes nécessaires
 
Le déploiement sur EKS repose sur les manifestes Kubernetes suivants, à créer dans un répertoire `k8s/` à la racine du microservice :
 
```
ms_validateur_capteur/
└── k8s/
    ├── deployment.yaml      ← Définition des Pods et de la stratégie de déploiement
    ├── service.yaml         ← Exposition interne du microservice (ClusterIP)
    ├── ingress.yaml         ← Exposition externe via AWS ALB
    └── hpa.yaml             ← Autoscaling horizontal
```
 
**`deployment.yaml` — exemple**
 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-validateur-capteur
  namespace: urbanhub
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ms-validateur-capteur
  strategy:
    type: RollingUpdate          
    rollingUpdate:               
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: ms-validateur-capteur
    spec:
      containers:
        - name: ms-validateur-capteur
          image: <account>.dkr.ecr.<region>.amazonaws.com/validateur-capteur:latest
          ports:
            - containerPort: 8000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:        
            httpGet:            
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
```
 
**`hpa.yaml` — autoscaling**
 
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ms-validateur-capteur-hpa
  namespace: urbanhub
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ms-validateur-capteur
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70 
```
 
---
 
## Ce que la pipeline CI/CD prépare déjà pour le Cloud
 
La pipeline actuelle n'est pas à jeter — elle constitue le **socle sur lequel le déploiement EKS sera greffé**. Chaque job existant a une correspondance directe dans l'architecture cloud cible.
 
| Job actuel (GitHub Actions) | Lien avec AWS EKS | Évolution à apporter |
|---|---|---|
| **Tests** — `pytest --cov-fail-under=80` | Garantit que seul du code testé arrive sur le cluster |  Aucune modification nécessaire |
| **Code Quality** — SonarCloud + Snyk | Snyk sera étendu pour scanner aussi les manifestes Kubernetes (`snyk iac test k8s/`) | Ajouter `snyk iac test k8s/` au job |
| **Build** — `docker build` | L'image construite sera poussée vers **Amazon ECR** au lieu d'une registry Docker Hub locale | Ajouter `aws-actions/amazon-ecr-login` + `docker push` vers ECR |
| **Deploy** — SSH + docker run | Remplacé par `kubectl apply -f k8s/` pointant vers le cluster EKS | Remplacer le job SSH par `aws-actions/configure-aws-credentials` + `kubectl apply` |
 
### Évolution du job Build vers ECR
 
```yaml
# Ajout à prévoir dans le job build
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: eu-west-3
 
- name: Login to Amazon ECR
  id: login-ecr
  uses: aws-actions/amazon-ecr-login@v2
 
- name: Push image to ECR
  run: |
    IMAGE_URI=${{ steps.login-ecr.outputs.registry }}/validateur-capteur:${{ github.sha }}
    docker tag validateur-capteur:latest $IMAGE_URI
    docker push $IMAGE_URI
```
 
### Évolution du job Deploy vers EKS
 
```yaml
# Remplacement du job deploy-staging actuel
deploy-eks:
  name: Deploy to EKS
  runs-on: ubuntu-latest
  needs: build
 
  steps:
    - uses: actions/checkout@v4
 
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: eu-west-3
 
    - name: Update kubeconfig for EKS
      run: |
        aws eks update-kubeconfig \
          --region eu-west-3 \
          --name urbanhub-cluster
 
    - name: Update image tag in deployment
      run: |
        kubectl set image deployment/ms-validateur-capteur \
          ms-validateur-capteur=${{ steps.login-ecr.outputs.registry }}/validateur-capteur:${{ github.sha }} \
          --namespace urbanhub
 
    - name: Verify rollout
      run: |
        kubectl rollout status deployment/ms-validateur-capteur \
          --namespace urbanhub \
          --timeout=120s
```
 
---
 
## Feuille de route technique
 
```
MAINTENANT                    PROCHAIN SPRINT              HORIZON
──────────                    ──────────────               ───────
 Tests pytest (cov 80%)     ☐ docker push → AWS ECR     ☐ GitOps via ArgoCD
 SonarCloud                 ☐ kubectl apply → EKS        ☐ HPA sur métriques IoT
 Snyk (auth)                ☐ Manifestes k8s/            ☐ AWS Secrets Manager
 docker build               ☐ Snyk IaC scan              ☐ Monitoring CloudWatch
 Deploy SSH staging         ☐ Health probe /health       ☐ Multi-AZ (3 AZ)
                              ☐ Rolling update strategy    ☐ Service Mesh (Istio)
```
 
---
 
## Glossaire
 
| Terme | Définition |
|---|---|
| **EKS** | Elastic Kubernetes Service — service AWS de Kubernetes managé |
| **ECR** | Elastic Container Registry — registry Docker privé sur AWS |
| **ALB** | Application Load Balancer — répartiteur de charge HTTP/HTTPS AWS |
| **HPA** | Horizontal Pod Autoscaler — mise à l'échelle automatique des pods Kubernetes |
| **Rolling Update** | Stratégie de déploiement sans interruption : les nouveaux pods remplacent progressivement les anciens |
| **Stateless** | Service sans état persisté — chaque requête est indépendante, ce qui permet la réplication sans contrainte |
| **Namespace** | Espace de noms Kubernetes permettant d'isoler les ressources par projet ou environnement |
| **readinessProbe** | Vérification Kubernetes s'assurant qu'un pod est prêt à recevoir du trafic avant de l'exposer |
 