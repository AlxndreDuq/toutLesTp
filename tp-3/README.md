# Questions

**1. Quel est le nom du contexte courant (context) ?**

minikube

**2. Combien de nœuds voyez-vous ?**

j'en vois un qui s'appelle minikube
![alt text](image.png)

**3. Quelle image exacte est utilisée ?**

nginx:1.27

**4. Quel évènement (Events) confirme le téléchargement et le démarrage ?**

Pulling / Pulled -> confirme que l’image a bien été téléchargée
Created -> le conteneur est créé
Started -> le conteneur est lancé (donc nginx tourne)

**5. À quoi sert un Service dans Kubernetes ?**

Fournir un point d’accès stable aux pods et répartir le trafic entre eux, malgré les IP éphémères des pods.

**6. Pourquoi le Service n’expose-t-il pas automatiquement une IP publique en local ?**

Le type ClusterIP expose le service seulement à l’intérieur du cluster, pas à l’extérieur. Pour l’accès externe, il faut NodePort, LoadBalancer ou minikube service.

**7. Que se passe-t-il au niveau des pods lors d’un changement d’image ?**

Kubernetes crée de nouveaux pods avec la nouvelle image et supprime progressivement les anciens pods.

**8. Qu’est-ce qu’un “rollout” et pourquoi est-ce utile ?**

Un rollout est le déploiement progressif d’une nouvelle version d’un Deployment.
Utile pour mettre à jour sans interrompre le service et pouvoir revenir en arrière si besoin.

# Compte rendu

### Création du namespace et vérification du cluster :
```
kubectl create namespace tp-minikube
kubectl get ns
kubectl get nodes
kubectl cluster-info
```
### Déploiement du pod nginx :
```
kubectl apply -f deployment.yaml -n tp-minikube
kubectl get deployments -n tp-minikube
kubectl get pods -n tp-minikube
kubectl rollout status -n tp-minikube deployment/web-nginx
```
Pod créé avec l’image nginx:1.27 et status Running.

### Création du Service pour exposer nginx :
```
kubectl apply -f service.yaml -n tp-minikube
kubectl get svc -n tp-minikube
```
Service de type ClusterIP, port 80 vers le pod.
### Accès au service depuis la machine locale :
```
minikube service web-nginx-svc -n tp-minikube --url
```
Page par défaut de nginx visible dans le navigateur.
### Vérification des logs :
```
kubectl logs -n tp-minikube -l app=web-nginx
```
Confirme que nginx fonctionne correctement.

## Problèmes rencontrés:

Aucun j'ai suivi le tuto, j'ai eu 0 problèmes.
