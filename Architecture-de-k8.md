# L'architecture de k8s

L'architecture de k8s se décline en **différents composants**.

En voici les **principaux**.

## Les noeuds / *nodes*

Il s'agit d'une **machine** qui contient des **containers démarrés par k8s**.

<img width="1084" height="1084" alt="image" src="https://gist.github.com/user-attachments/assets/6503db1a-6220-47c1-bbd9-2f01e97f20ed" />

> [!WARNING]
> Si un noeud **tombe**, toute l'application risque de tomber. Il est donc nécessaire d'avoir **plus d'un noeud en production**.

## Un cluster

Un cluster est simplement le **regroupement** de plusieurs noeuds.

<img width="1604" height="804" alt="image" src="https://gist.github.com/user-attachments/assets/efb72179-c22b-4e4a-ba7c-ee4db652a300" />

Si un noeud **tombe**, l'application **restera accessible avec les *autres* noeuds**.

Mais on doit se poser les questions suivantes :

- Où se trouvent les informations des différents **membres / noeuds** du cluster ?
- Comment les noeuds **sont-ils monitorés** ?
- Comment l'application doit être servie **par les noeuds qui sont encore healthy** ?

Pour cela, il existe un noeud supplémentaire qui est le **noeud maître**, et où k8s est installé.

<img width="1884" height="1004" alt="image" src="https://gist.github.com/user-attachments/assets/e8ab3eb2-4f0e-4744-be2e-22f09a791687" />

C'est ce noeud qui est en fait **responsable de l'orchestration des containers**.

## L'API server

Lorsqu'on installe k8s, on interagit avec une **API** qui va communiquer avec ses composants.

<img width="1304" height="1484" alt="image" src="https://gist.github.com/user-attachments/assets/6f85b625-d9dd-4a9c-9077-26645bf22b7f" />

L'API agit comme le **front-end** de k8s.
