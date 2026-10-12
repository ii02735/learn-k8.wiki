# Les pods

## Qu'est-ce qu'un Pod ?

Un **Pod** est la **plus petite unité déployable** de Kubernetes. Ce n'est pas un container, mais un **groupe d'un ou plusieurs containers** qui partagent :

- le **réseau** : une seule adresse IP, un seul espace de ports, une communication via `localhost`
- les **volumes** : un même stockage monté dans plusieurs containers
- l'espace de nommage **IPC** et le **cycle de vie**

![Un Pod avec deux containers qui partagent le réseau et les volumes](images/pod.svg)

> [!IMPORTANT]
> Un Pod est **éphémère** : il est conçu pour être **remplacé**, pas pour durer. Si un noeud tombe, ses Pods disparaissent.

## Un ou plusieurs containers ?

Dans la grande majorité des cas, un Pod contient **un seul container** : on parle de Pod *mono-container*.

On ajoute un second container uniquement quand les containers sont **fortement couplés** (ils doivent partager le réseau ou les données). On parle alors de Pod *multi-container* et de **modèles** (*patterns*) :

- **sidecar** : un container auxiliaire qui assiste le container principal (collecte de logs, proxy…)
- **init container** : s'exécute et se termine **avant** le démarrage des containers principaux
- **ambassador** : un proxy qui expose le container principal vers l'extérieur
- **adapter** : un adaptateur qui normalise la sortie du container principal (métriques, logs…)

:warning: Multiplier les containers dans un Pod rend le débogage plus complexe. En cas de doute, garder **un container par Pod**.

## Pods et contrôleurs

Un Pod **ne se répare pas tout seul** : s'il meurt, il n'est pas recréé. C'est pour cela qu'on **ne déploie presque jamais des Pods directement**, mais via un **contrôleur** qui les gère (nombre de réplicas, redémarrage, remplacement…) :

- **Deployment** : applications **sans état** (*stateless*), gère les réplicas et les mises à jour
- **ReplicaSet** : maintient un nombre de Pods identiques (généralement géré par un Deployment)
- **StatefulSet** : applications **avec état** (*stateful*), identité réseau et stockage stables
- **DaemonSet** : un Pod sur **chaque** noeud (agents de logs, monitoring…)
- **Job** / **CronJob** : tâches ponctuelles ou planifiées

## Le cycle de vie d'un Pod

Un Pod passe par différentes **phases** (`status.phase`) :

- `Pending` : le Pod est accepté, mais les containers ne sont pas encore tous démarrés (image en cours de téléchargement, planification en cours…)
- `Running` : le Pod est planifié sur un noeud et au moins un container tourne
- `Succeeded` : tous les containers se sont terminés avec succès (cas des tâches)
- `Failed` : au moins un container s'est terminé en erreur
- `Unknown` : l'état du Pod ne peut pas être déterminé (problème de communication avec le noeud)

La **politique de redémarrage** (`restartPolicy`) définit quand un container est relancé :

- `Always` (par défaut) : le container est toujours redémarré
- `OnFailure` : le container est redémarré uniquement en cas d'échec
- `Never` : le container n'est jamais redémarré

## Un exemple de manifeste

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: app
      image: nginx:1.27
      ports:
        - containerPort: 80
```

## Les commandes principales

- Lister les Pods d'un namespace : `kubectl get pods`
- Voir sur quel noeud tourne chaque Pod : `kubectl get pods -o wide`
- Obtenir les détails d'un Pod : `kubectl describe pod web`
- Consulter les logs d'un container : `kubectl logs web -c app`
- Ouvrir un shell dans un container : `kubectl exec -it web -c app -- sh`
- Suivre l'état des Pods en direct : `kubectl get pods --watch`
- Supprimer un Pod : `kubectl delete pod web`
