# Questions

**1. Que faudrait-il modifier pour router /api vers un service et /admin vers un autre ?**

![alt text](image.png)

il faudra ajouter des paths

**2. Comment ajouteriez-vous HTTPS avec un certificat auto-signé ?**

Générer un certificat
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout tls.key -out tls.crt \
-subj "/CN=tp-app-mysql.local"
Créer un secret TLS dans Kubernetes
kubectl create secret tls tls-secret \
--key tls.key --cert tls.crt -n tp-app-mysql
```

Modifier l’Ingress
```
tls:
  - hosts:
      - tp-app-mysql.local
    secretName: tls-secret

```

Accès ensuite via :
https://tp-app-mysql.local


**3. Quelle est la différence entre un HPA et un VPA (Vertical Pod Autoscaler) ?**

HPA vs VPA : HPA ajuste le nombre de pods (horizontal), VPA ajuste CPU/mémoire d’un pod (vertical).

**4. Pourquoi le scale down est-il volontairement plus lent que le scale up ?**

Scale down lent : pour éviter perte de capacité et oscillations, tandis que le scale up est rapide pour réagir à la charge.

**5. Quelle est la différence entre un Secret et un ConfigMap ? Dans quels cas utiliser l'un ou l'autre ?**

Un ConfigMap permet de stocker des données de configuration non sensibles (ex. URLs, paramètres de l’application), tandis qu’un Secret est destiné aux informations sensibles comme les mots de passe ou clés API. On utilise ConfigMap pour la configuration standard et Secret pour protéger les données confidentielles.

**6. Pourquoi MySQL ne tourne-t-il qu'avec replicas: 1 alors que l'application en a 2 ?**

MySQL est une base de données stateful. Avoir plusieurs réplicas sans mécanisme de réplication approprié provoquerait des conflits d’écriture et corromprait les données. C’est pourquoi on utilise replicas: 1.

**7. Que se passe-t-il si vous supprimez le PVC et que vous recréez le pod MySQL ? Que concluez-vous ?**

Si on supprime le PVC, le pod MySQL perd toutes ses données persistantes. Cela montre que le PVC garantit la persistance des données au-delà de la vie du pod.

**8. Expliquez le rôle de podAntiAffinity et ce qui se passerait sans cette règle sur un cluster de production.**

La règle podAntiAffinity empêche que plusieurs pods critiques se trouvent sur le même nœud. Sans cette règle, si un nœud tombe, tous les pods pourraient être indisponibles, ce qui est dangereux en production.

**9. Quelle différence y a-t-il entre un Service de type ClusterIP, NodePort et LoadBalancer ?**

ClusterIP : accès interne au cluster uniquement.
NodePort : accès depuis l’extérieur via l’IP d’un nœud et un port spécifique.
LoadBalancer : crée automatiquement une IP publique (cloud) pour exposer le service.

**10. Pourquoi imagePullPolicy: Never est-il nécessaire ici mais pas en production ?**

En développement, l’image est souvent construite localement. Never empêche Kubernetes de tenter de la télécharger depuis un registre externe. En production, l’image est sur un registre et on utilise IfNotPresent ou Always.

**11. Quelle est la différence entre un HPA et un VPA (Vertical Pod Autoscaler) ?**

HPA (Horizontal Pod Autoscaler) ajuste le nombre de pods selon la charge.
VPA (Vertical Pod Autoscaler) ajuste les ressources CPU/mémoire d’un pod existant.

**12. Pourquoi le scale down du HPA est-il volontairement plus lent que le scale up ?**

Le scale down est volontairement lent pour éviter de supprimer trop rapidement des pods actifs, ce qui pourrait provoquer des pertes de capacité ou des oscillations si la charge augmente de nouveau.

**13. En quoi le StatefulSet est-il plus adapté qu'un Deployment pour une base de données répliquée ?**

Un StatefulSet conserve l’identité et le stockage persistants de chaque pod, ce qui est essentiel pour une base de données répliquée. Un Deployment, lui, crée des pods interchangeables sans stockage attaché ni identité stable, donc inadapté aux bases de données.