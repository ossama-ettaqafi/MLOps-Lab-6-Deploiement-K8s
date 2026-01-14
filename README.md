# Lab 6 – Déploiement Kubernetes

## Étapes

### Étape 1 : Préparer l’environnement Kubernetes
![Préparer l'environnement Kubernetes](01-preparer-env-k8s.png)

### Étape 2 : Préparer l’image Docker de l’API churn
![Préparer l'image Docker](02-preparer-image-docker.png)
![Suite](02-preparer-image-docker-suite.png)

### Étape 3 : Créer le dossier des manifests Kubernetes
![Créer le dossier manifests](03-dossier-manifests-k8s.png)

### Étape 4 : Construire l’image Docker (tag versionné)
![Construire l'image Docker](04-construire-image-tag.png)

### Étape 5 : Charger explicitement l’image dans Minikube
![Charger l'image dans Minikube](05-charger-image-minikube.png)

### Étape 6 : Deployment Kubernetes pour l’API churn
![Deployment Kubernetes](06-deployment-k8s-api.png)

### Étape 7 : Exposer l’API via un Service NodePort
![Exposer API NodePort](07-exposer-api-nodeport.png)
![Suite](07-exposer-api-nodeport-suite.png)

### Étape 8 : Injecter la configuration MLOps via ConfigMap
![ConfigMap MLOps](08-configmap-mlops.png)
![Suite](08-configmap-mlops-suite.png)

### Étape 9 : Gérer les secrets (MONITORING_TOKEN)
![Secrets](09-secrets-monitoring-token.png)

### Étape 10 : Mise en place des endpoints de santé et des probes Kubernetes
![Endpoints et probes](10-endpoints-health-probes.png)

### Étape 11 : Ajouter les probes (liveness / readiness / startup)
![Liveness probe](11-ajouter-probes-liveness.png)
![Readiness probe](11-ajouter-probes-readiness.png)

### Étape 12 : Volume persistant pour registry + logs
![Volume persistant](12-volume-persistant-registry-logs.png)

### Étape 12 : NetworkPolicy
![NetworkPolicy](12-networkpolicy.png)

### Étape 13 : Vérifications finales
![Vérifications finales](13-verifications-finales.png)
![Suite](14-verifications-finales-suite.png)
