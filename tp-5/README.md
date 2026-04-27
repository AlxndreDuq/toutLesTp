## Bonnes pratiques

1. Séparation des environnements
Utilisation de namespaces dédiés :
app-dev
app-staging
app-prod
Labels standardisés :
environment=dev|staging|prod
app.kubernetes.io/part-of=demo-app


2. RBAC (contrôle d’accès)
Principe du moindre privilège
Rôles définis par persona :
dev-user : dev + staging (edit limité)
qa-user : lecture + debug safe (staging)
prod-deployer : déploiement contrôlé en prod
platform-admin : administration cluster


3. Gestion des secrets
Les secrets ne sont jamais accessibles en lecture aux développeurs en production
Utilisation de :
Kubernetes Secrets


4. ResourceQuota & LimitRange
Quotas appliqués par namespace :
CPU / RAM globaux
nombre de pods maximum
LimitRange :
requests/limits par défaut
bornes minimales et maximales

5. Pod Security Standards (PSS)
Application des standards :
baseline (dev)
restricted (staging/prod)
Contraintes :
runAsNonRoot: true
allowPrivilegeEscalation: false
capabilities limitées
filesystem en lecture seule si possible

6. Network Policies
Politique default deny en production
Autorisations explicites :
ingress via ingress controller uniquement
egress DNS obligatoire
accès aux services nécessaires uniquement


7. Stratégie de release & rollback
Déploiement via RollingUpdate
Possibilité de rollback :
kubectl rollout undo deployment
Séparation des environnements :
dev → tests rapides
staging → validation
prod → déploiement contrôlé


8. Politique des images
Utilisation de registres contrôlés (ex : registry privé)
Bonnes pratiques :
images versionnées (pas latest)
scan de vulnérabilités (Trivy, Docker Scout, etc.)
signature des images (cosign, Notary)
