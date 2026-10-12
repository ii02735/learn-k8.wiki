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

## Les spécifications d'un Pod

Un Pod se décrit dans un manifeste YAML, principalement sous la clé `spec`. Voici les champs les plus utiles au niveau d'un container.

### Les ports

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
          protocol: TCP
```

- `containerPort` : le port sur lequel écoute le container. C'est une **information de documentation** : cela ne publie rien à l'extérieur du cluster.
- `name` : nomme le port pour pouvoir le référencer (utilisé par les Services et les sondes).
- `protocol` : `TCP` (par défaut), `UDP` ou `SCTP`.
- `hostPort` : publie le port directement sur le noeud. À **éviter** : cela entre en conflit avec le *scheduler* et empêche de faire tourner plusieurs réplicas sur le même noeud.

:warning: `containerPort` ne suffit pas à exposer une application : c'est un **Service** (ou un **Ingress**) qui rend un Pod joignable.

### La gestion des ressources

On déclare pour chaque container les ressources qu'il **demande** (`requests`) et qu'il ne peut pas **dépasser** (`limits`) :

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- **`requests`** : la quantité **garantie** à la planification. Le *scheduler* s'en sert pour choisir un noeud qui a assez de ressources libres.
- **`limits`** : le **plafond**. En cas de dépassement, le CPU est **bridé** (*throttled*) et la mémoire déclenche un `OOMKilled`.

Les unités :

- **CPU** : en coeurs (`1`) ou en millicoeurs (`250m` = 0,25 coeur).
- **Mémoire** : en octets avec le suffixe binaire `Mi`/`Gi` (recommandé) ou décimal `M`/`G`.

Ces valeurs déterminent la **classe de QoS** du Pod :

- `Guaranteed` : `requests` = `limits` pour tous les containers (la plus prioritaire)
- `Burstable` : `requests` < `limits`
- `BestEffort` : aucune `request` ni `limit` (la première sacrifiée en cas de pression mémoire)

> [!NOTE]
> Si tu définis une `limit` sans `request`, Kubernetes recopie la `limit` dans la `request`.

:warning: Sans `limit`, un container peut **épuiser la mémoire du noeud** et déstabiliser les autres Pods.

### Les security contexts

On peut durcir la sécurité à deux niveaux : le Pod (`spec.securityContext`) et chaque container (`spec.containers[].securityContext`).

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
    - name: app
      image: nginx:1.27
      securityContext:
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

Les champs les plus courants :

- `runAsUser` / `runAsGroup` : l'UID / GID avec lequel le container s'exécute.
- `runAsNonRoot` : refuse de démarrer si l'image tourne en `root`. Une des protections les plus efficaces.
- `fsGroup` : le groupe propriétaire des volumes montés (utile pour les volumes partagés).
- `readOnlyRootFilesystem` : monte le système de fichiers du container en **lecture seule**.
- `allowPrivilegeEscalation` : empêche l'escalade de privilèges (`false` recommandé).
- `capabilities` : ajoute ou retire des *capacités* Linux ; `drop: ["ALL"]` retire tout.
- `privileged` : donne tous les droits du noeud au container — à **proscrire** sauf cas très particulier.

:warning: Par défaut, un container peut tourner en `root`. Il est recommandé de combiner `runAsNonRoot: true`, `readOnlyRootFilesystem: true` et `capabilities.drop: ["ALL"]`.

### Les sondes (*probes*)

Les sondes vérifient régulièrement l'état d'un container. Petite précision : elles se définissent **au niveau de chaque container** (`spec.containers[].livenessProbe`, etc.), et non au niveau du Pod. C'est le **kubelet** du noeud qui les exécute. Un Pod n'est considéré comme **`Ready`** que lorsque **tous** ses containers le sont.

Il existe trois types de sondes, qui répondent à trois questions différentes :

- **`livenessProbe`** (vitalité) : « le container est-il encore vivant ? ». Après plusieurs échecs, le kubelet **redémarre le container**. À réserver aux blocages (*deadlock*) qu'un redémarrage peut résoudre.
- **`readinessProbe`** (disponibilité) : « le container est-il prêt à recevoir du trafic ? ». En cas d'échec, le Pod est **retiré des endpoints** des Services (il ne reçoit plus de requêtes) mais **n'est pas redémarré**. Pratique pendant un démarrage lent ou une surcharge temporaire.
- **`startupProbe`** (démarrage) : pour les applications **lentes à démarrer**. Tant qu'elle n'a pas réussi, les sondes `liveness` et `readiness` sont **désactivées**, ce qui évite un redémarrage prématuré.

![Comparaison entre livenessProbe et readinessProbe](images/probes.svg)

#### Comment sonder un container ?

- `httpGet` : une requête HTTP `GET` sur un `path` et un `port` ; un code **200 à 399** est un succès.
- `tcpSocket` : tente d'ouvrir une connexion **TCP** sur un port.
- `exec` : exécute une **commande** dans le container ; un code de sortie **0** est un succès.
- `grpc` : appelle un endpoint gRPC de *health checking*.

#### Les paramètres de réglage

- `initialDelaySeconds` : délai avant la première sonde (défaut : `0`)
- `periodSeconds` : intervalle entre deux sondes (défaut : `10`)
- `timeoutSeconds` : délai maximal d'une sonde (défaut : `1`)
- `successThreshold` : nombre de succès consécutifs pour repasser à `Ready` (défaut : `1` ; forcé à `1` pour les sondes `liveness` et `startup`)
- `failureThreshold` : nombre d'échecs consécutifs avant de considérer la sonde en échec (défaut : `3`)

```yaml
containers:
  - name: app
    image: nginx:1.27
    ports:
      - name: http
        containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: http
      failureThreshold: 30
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /healthz
        port: http
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: http
      periodSeconds: 5
      failureThreshold: 2
```

#### Bonnes pratiques

- Toujours définir une **`readinessProbe`** pour une application exposée par un Service.
- Ne **jamais** mettre une dépendance externe (base de données, API tierce) dans une `livenessProbe` : une panne externe ferait alors redémarrer tous les Pods en boucle. Utiliser une `readinessProbe` à la place.
- Utiliser une **`startupProbe`** pour les applications lentes, afin de réserver la `liveness` aux containers réellement bloqués.
- Éviter les seuils trop agressifs (`timeoutSeconds` trop court, `failureThreshold` trop bas) qui provoquent des redémarrages inutiles.

:warning: Une `livenessProbe` mal réglée peut provoquer une **boucle de redémarrage** (`CrashLoopBackOff`).

### Autres champs utiles

- `env` / `envFrom` : variables d'environnement (directement ou depuis un `ConfigMap` / `Secret`).
- `volumeMounts` : points de montage des volumes déclarés dans `spec.volumes`.
- `command` / `args` : remplacent l'`ENTRYPOINT` / `CMD` de l'image.
- `imagePullPolicy` : `Always`, `IfNotPresent` ou `Never`.

## Un manifeste complet

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
  containers:
    - name: app
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
          protocol: TCP
      env:
        - name: LOG_LEVEL
          value: info
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      startupProbe:
        httpGet:
          path: /
          port: http
        failureThreshold: 30
        periodSeconds: 5
      livenessProbe:
        httpGet:
          path: /
          port: http
        initialDelaySeconds: 10
      readinessProbe:
        httpGet:
          path: /
          port: http
```

## Les commandes principales

- Lister les Pods d'un namespace : `kubectl get pods`
- Voir sur quel noeud tourne chaque Pod : `kubectl get pods -o wide`
- Obtenir les détails d'un Pod : `kubectl describe pod web`
- Consulter les logs d'un container : `kubectl logs web -c app`
- Ouvrir un shell dans un container : `kubectl exec -it web -c app -- sh`
- Suivre l'état des Pods en direct : `kubectl get pods --watch`
- Supprimer un Pod : `kubectl delete pod web`
