 
# Kali Docker Lab – Environnement de cybersécurité conteneurisé
[Français](README.md) | [English](README.en.md)

## 1. Présentation du projet

Ce projet consiste à concevoir et déployer un environnement de travail Kali Linux conteneurisé à l'aide de Docker.

L'objectif est de disposer d'un environnement Linux dédié aux activités d'apprentissage et de laboratoire en cybersécurité, sans devoir installer Kali Linux directement sur le système d'exploitation principal ni utiliser une machine virtuelle complète pour cet usage.

L'environnement repose sur une image Docker personnalisée de Kali Linux intégrant un bureau graphique XFCE, un service d'accès distant XRDP et différents outils nécessaires aux travaux pratiques. L'accès à l'interface graphique s'effectue depuis Windows à l'aide d'un client de bureau à distance.

Le laboratoire est hébergé sur un ordinateur Windows 11. WSL2 fournit l'environnement Linux utilisé pour administrer Docker, tandis que Docker Desktop assure l'exécution des conteneurs.

## 2. Objectifs du projet

Les objectifs techniques poursuivis sont les suivants :

- Comprendre le fonctionnement de la conteneurisation et les différences entre un conteneur et une machine virtuelle.
- Construire une image Docker personnalisée à partir d'un Dockerfile.
- Déployer un conteneur Kali Linux avec un environnement graphique XFCE.
- Configurer XRDP pour accéder à l'environnement graphique à distance.
- Organiser le stockage des données à l'aide de volumes et de montages de répertoires.
- Étudier l'intégration d'une connexion VPN OpenVPN dans le conteneur.
- Comprendre le fonctionnement des interfaces réseau, des réseaux Docker et du routage.
- Examiner les capacités Linux et les permissions nécessaires à certaines opérations réseau.
- Appliquer des pratiques de sécurité lors de la construction et de l'exécution des conteneurs.
- Documenter les configurations, les commandes et les résultats des manipulations.

## 3. Architecture de l'environnement

L'environnement utilise plusieurs couches complémentaires :

| Composant | Rôle |
|---|---|
| Windows 11 Pro | Système d'exploitation de l'ordinateur hôte |
| WSL2 – Ubuntu | Environnement Linux utilisé pour les commandes et l'administration |
| Docker Desktop | Gestion du moteur Docker et des conteneurs |
| Image Kali personnalisée | Modèle utilisé pour créer le conteneur |
| Conteneur Kali Linux | Environnement de travail isolé |
| XFCE | Environnement de bureau graphique |
| XRDP | Service d'accès au bureau à distance |
| OpenVPN | Connexion à un réseau VPN depuis Kali |

### Schéma logique

```
Ordinateur physique
└── Windows 11 Pro
    ├── Client Bureau à distance
    │   └── localhost:3390
    │
    └── WSL2 – Ubuntu
        └── Docker CLI
            │
            └── Docker Desktop / Docker Engine
                │
                └── Conteneur Kali Linux
                    ├── XFCE
                    ├── XRDP
                    ├── Outils de cybersécurité
                    ├── Interface réseau eth0
                    ├── Interface VPN tun0
                    └── Répertoire de travail persistant
```

Ce schéma représente l'organisation logique de l'environnement. Les interfaces et services VPN sont disponibles lorsque la connexion OpenVPN est établie.

## 4. Environnement technique

### Matériel et système

- Ordinateur : Surface Laptop 3
- Système hôte : Windows 11 Pro
- Environnement Linux : WSL2 avec Ubuntu
- Moteur de conteneurs : Docker Desktop

### Technologies utilisées

- Docker
- Dockerfile
- Kali Linux
- Linux
- XFCE
- XRDP
- OpenVPN
- Bash
- Réseaux Docker

## 5. Fonctionnement du conteneur

L'image Docker est construite à partir d'un Dockerfile qui décrit les composants à installer et les paramètres de l'environnement Kali.

Le conteneur est ensuite créé à partir de cette image. Le service XRDP est démarré afin de rendre le bureau graphique accessible depuis Windows.

Le port 3390 de l'hôte est associé au port 3389 du conteneur, utilisé par XRDP.

Le répertoire de travail de Kali est associé à un dossier de l'hôte grâce à un montage de type bind mount. Les fichiers enregistrés dans ce répertoire restent ainsi accessibles depuis Windows, même après la suppression et la recréation du conteneur, sous réserve de conserver le dossier source.

## 6. Stockage et persistance des données

Un répertoire partagé est utilisé pour conserver les fichiers de travail :

- Répertoire hôte : `/mnt/d/conteneur-kali/kali-gui/data`
- Répertoire dans le conteneur : `/home/kali/work`

Ce mécanisme évite de dépendre uniquement du système de fichiers interne du conteneur pour conserver les données.

Il faut distinguer l'image Docker, le conteneur en cours d'exécution et les données persistantes : l'image sert de modèle, le conteneur constitue l'instance exécutée et le répertoire partagé conserve les fichiers de travail.

## 7. Réseau et connexion VPN

Le conteneur utilise initialement le réseau Docker de type bridge.

Une connexion OpenVPN peut être établie depuis Kali à l'aide d'un fichier de configuration `.ovpn`. Lorsque le tunnel est actif, une interface réseau virtuelle `tun0` apparaît dans le conteneur.

L'interface `eth0` correspond à la connexion réseau fournie par Docker, tandis que `tun0` représente le tunnel VPN.

Les routes ajoutées par le serveur VPN déterminent les destinations qui passent par ce tunnel. Il faut donc vérifier la table de routage avant de conclure que tout le trafic réseau passe par le VPN.

## 8. Sécurité du laboratoire

La configuration du conteneur doit tenir compte du principe du moindre privilège.

Certaines opérations réseau nécessitent des capacités Linux supplémentaires. Dans ce laboratoire, les capacités `NET_ADMIN` et `NET_RAW`, ainsi que l'accès à `/dev/net/tun`, sont utilisées pour les besoins réseau identifiés.

Ces permissions doivent être accordées uniquement lorsqu'elles sont nécessaires. L'utilisation de `--privileged` n'est pas retenue comme méthode par défaut, car elle accorde des privilèges beaucoup plus larges au conteneur.

Les autres précautions comprennent :

- Ne pas publier de mots de passe ou de clés privées.
- Ne pas versionner les fichiers de configuration VPN contenant des informations sensibles.
- Séparer les données persistantes des fichiers de construction.
- Contrôler les ports exposés par le conteneur.
- Limiter les privilèges accordés aux services.
- Maintenir les images et les paquets à jour.

## 9. Organisation du dépôt

```
kali-docker-lab/
│
├── README.md
├── .gitignore
│
└── docs/
    └── lab-notes.md
```

- `README.md` : présentation générale, architecture, technologies et objectifs du projet.
- `.gitignore` : liste des fichiers et répertoires qui ne doivent pas être suivis par Git.
- `docs/lab-notes.md` : documentation détaillée des étapes de réalisation, des commandes exécutées, des vérifications et des résultats obtenus.

## 10. Évolutions envisagées

Le laboratoire pourra évoluer progressivement avec de nouvelles expérimentations :

- Organisation de plusieurs conteneurs spécialisés dans un même environnement.
- Création de réseaux Docker dédiés aux travaux pratiques.
- Déploiement de machines ou de services cibles pour les exercices.
- Utilisation de Docker Compose pour orchestrer plusieurs services.
- Étude des mécanismes de segmentation réseau et de filtrage.
- Renforcement de la sécurité des images et des conteneurs.

Ces éléments constituent des pistes d'évolution et ne sont pas tous nécessairement déployés dans la configuration actuelle.

## 11. Conclusion

Ce laboratoire constitue un environnement pratique pour étudier Docker, Linux et les mécanismes de conteneurisation appliqués à la cybersécurité.

Il permet de travailler sur la construction d'images, l'exécution de conteneurs, l'accès graphique à distance, la persistance des données, la connectivité réseau et la gestion des permissions Linux.

La documentation associée retrace les choix techniques, les commandes utilisées et les résultats des expérimentations afin de rendre le projet compréhensible et reproductible.



