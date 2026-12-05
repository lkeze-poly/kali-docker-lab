# Carnet technique – Déploiement de Kali Linux dans Docker

**Projet :** Kali Docker Lab  
**Catégorie :** Conteneurisation et cybersécurité  
**Environnement :** Windows 11, WSL2, Ubuntu et Docker Desktop  
**Système conteneurisé :** Kali Linux  
**Accès graphique :** XFCE et XRDP

---

# 1. Objectif du laboratoire

L'objectif de ce laboratoire est de construire un environnement Kali Linux conteneurisé à l'aide de Docker, afin de disposer d'un environnement de travail consacré à l'apprentissage et à l'expérimentation en cybersécurité.

Plutôt que d'installer Kali Linux directement sur l'ordinateur physique ou de créer systématiquement une machine virtuelle complète, le projet utilise une image Docker personnalisée permettant de démarrer un environnement Kali dans un conteneur.

Le laboratoire va au-delà de l'exécution d'un simple conteneur Linux en ligne de commande. Il intègre un environnement de bureau graphique XFCE et un service XRDP afin de rendre Kali accessible depuis Windows à travers le client Bureau à distance.

Le projet vise également à comprendre les mécanismes techniques qui rendent cet environnement fonctionnel : construction d'images, création de conteneurs, gestion des interfaces réseau, persistance des données, attribution de permissions et intégration d'une connexion VPN.

Les objectifs techniques sont les suivants :

- Construire une image Docker personnalisée de Kali Linux.
- Installer et configurer un environnement graphique XFCE.
- Mettre en place le service XRDP pour accéder au bureau à distance.
- Créer et administrer un conteneur Kali Linux.
- Comprendre le fonctionnement du réseau Docker de type bridge.
- Associer un répertoire de l'hôte à un répertoire du conteneur.
- Configurer OpenVPN depuis l'environnement Kali.
- Comprendre le rôle des capacités Linux nécessaires aux opérations réseau.
- Vérifier le fonctionnement des services et des interfaces réseau.
- Documenter les opérations pour pouvoir reproduire le laboratoire.

Le laboratoire constitue également une base pour des expérimentations futures impliquant plusieurs conteneurs, des réseaux Docker dédiés et des services utilisés dans les travaux pratiques de cybersécurité.

# 2. Architecture utilisée

## 2.1. Organisation générale

Le laboratoire repose sur une architecture en plusieurs couches.

L'ordinateur physique utilise Windows 11 Pro comme système d'exploitation principal. WSL2 fournit un environnement Linux Ubuntu dans lequel les commandes Docker sont exécutées.

Docker Desktop assure la gestion du moteur Docker et l'exécution des conteneurs Linux. L'image personnalisée de Kali Linux est ensuite utilisée pour créer le conteneur de travail.

À l'intérieur du conteneur, XFCE fournit le bureau graphique et XRDP assure l'accès distant à cette interface.

L'utilisateur peut ainsi accéder à Kali depuis Windows sans ouvrir directement une console Linux pour chaque opération.

## 2.2. Schéma logique

```text
ORDINATEUR PHYSIQUE
│
└── Windows 11 Pro
    │
    ├── Client Bureau à distance
    │   └── localhost:3390
    │
    └── WSL2
        │
        └── Ubuntu 26.04.1 LTS
            │
            └── Docker CLI
                │
                └── Docker Desktop
                    │
                    └── Docker Engine
                        │
                        └── Conteneur Kali Linux
                            │
                            ├── XFCE
                            ├── XRDP
                            ├── Outils Linux et cybersécurité
                            │
                            ├── eth0
                            │   └── Réseau Docker
                            │
                            ├── tun0
                            │   └── Tunnel OpenVPN
                            │
                            └── /home/kali/work
                                └── Répertoire persistant
```

Ce schéma représente l'organisation logique du laboratoire. L'interface `tun0` apparaît uniquement lorsque la connexion VPN est établie.

## 2.3. Communication entre les composants

Le client Bureau à distance de Windows communique avec le service XRDP exécuté dans le conteneur.

Le port 3390 de l'hôte est associé au port 3389 du conteneur. Cette association permet d'utiliser `localhost:3390` comme adresse de connexion depuis Windows.

Les commandes Docker sont lancées depuis Ubuntu sous WSL2. Elles sont transmises à l'environnement Docker Desktop qui gère les conteneurs.

Le répertoire de travail du conteneur est également relié à un dossier du système hôte afin de conserver les fichiers produits pendant les expérimentations.

# 3. Environnement technique

## 3.1. Matériel utilisé

L'environnement est déployé sur un ordinateur portable Surface Laptop 3 présentant les caractéristiques suivantes :

| Élément | Configuration |
|---|---|
| Ordinateur | Surface Laptop 3 |
| Processeur | Intel Core i7-1065G7 |
| Mémoire vive | 16 Go |
| Stockage | Environ 500 Go |
| Système hôte | Windows 11 Pro |
| Virtualisation | Activée |

La virtualisation matérielle est activée sur l'ordinateur, ce qui permet notamment le fonctionnement de WSL2 et de son infrastructure de virtualisation.

## 3.2. Environnement logiciel

| Composant | Version ou configuration |
|---|---|
| Windows | Windows 11 Pro |
| WSL2 | Environnement Linux intégré à Windows |
| Ubuntu | 26.04.1 LTS |
| Docker Desktop | 4.95.0 |
| Docker CLI | 29.8.2 |
| Docker Compose | 5.6.0 |
| Kali Linux | Image personnalisée |
| Environnement graphique | XFCE |
| Accès distant | XRDP |
| VPN | OpenVPN |

Les versions correspondent à l'environnement utilisé pendant la réalisation du laboratoire. Elles peuvent évoluer avec les mises à jour logicielles.

## 3.3. Vérification des outils

Les commandes suivantes permettent de vérifier les versions des outils installés.

```bash
docker --version
```

Cette commande affiche la version du client Docker.

```bash
docker compose version
```

Cette commande affiche la version de Docker Compose.

```bash
docker info
```

Cette commande affiche les informations du moteur Docker auquel le client est connecté.

```bash
lsb_release -a
```

Cette commande affiche les informations sur la distribution Ubuntu.

```bash
uname -a
```

Cette commande affiche les informations générales sur le noyau Linux utilisé par l'environnement.

**Remarque :** Docker Desktop est utilisé comme environnement d'exécution. WSL2 Ubuntu sert principalement d'environnement d'administration et de travail en ligne de commande.

# 4. Préparation du projet

## 4.1. Organisation des répertoires

Les fichiers du laboratoire sont organisés sur le disque D: de Windows.

Le répertoire principal est :

```text
/mnt/d/conteneur-kali/
```

Il contient notamment le projet de construction de l'environnement Kali ainsi que le dossier consacré à sa documentation.

Organisation utilisée :

```text
/mnt/d/conteneur-kali/
│
├── kali-gui/
│   ├── Dockerfile
│   ├── data/
│   └── autres fichiers du projet
│
└── kali-docker-lab/
    ├── README.md
    ├── README.en.md
    ├── .gitignore
    └── docs/
        └── lab-notes.md
```

Le répertoire `kali-gui` contient les éléments utilisés pour construire et exécuter l'environnement Kali.

Le répertoire `kali-docker-lab` contient la documentation destinée à expliquer le fonctionnement du laboratoire et à présenter le projet sur GitHub.

Cette séparation évite de mélanger les fichiers nécessaires à l'exécution du conteneur avec les documents de présentation et les notes techniques.

## 4.2. Création et vérification des répertoires

La commande suivante permet de créer un répertoire :

```bash
mkdir -p /mnt/d/conteneur-kali/kali-docker-lab
```

L'option `-p` permet de créer les répertoires parents nécessaires sans générer d'erreur s'ils existent déjà.

Pour accéder au dossier :

```bash
cd /mnt/d/conteneur-kali/kali-docker-lab
```

Pour afficher le répertoire courant :

```bash
pwd
```

Pour afficher son contenu, y compris les fichiers cachés :

```bash
ls -la
```

Pour afficher l'arborescence :

```bash
tree -a
```

## 4.3. Rôle des fichiers de documentation

Le dépôt utilise plusieurs fichiers :

- `README.md` : présentation générale du projet en français.
- `README.en.md` : présentation du projet en anglais.
- `.gitignore` : définition des fichiers à exclure du suivi Git.
- `docs/lab-notes.md` : carnet technique détaillant les opérations réalisées.

La documentation technique est ainsi séparée de la présentation générale du projet.

# 5. Construction de l'image Docker

## 5.1. Principe de la construction

Une image Docker constitue un modèle à partir duquel un ou plusieurs conteneurs peuvent être créés.

Dans ce laboratoire, une image personnalisée de Kali Linux a été construite à partir d'un fichier nommé `Dockerfile`.

Le Dockerfile décrit les instructions nécessaires pour préparer l'environnement : installation des composants, configuration de l'utilisateur et préparation des services utilisés par le conteneur.

L'objectif est d'obtenir une image réutilisable, plutôt que de devoir réinstaller manuellement les composants à chaque création d'un nouveau conteneur.

## 5.2. Composants intégrés

L'image personnalisée comprend les éléments suivants :

- Kali Linux comme système de base.
- XFCE comme environnement de bureau graphique.
- XRDP pour l'accès au bureau à distance.
- Les paquets nécessaires au fonctionnement de l'environnement.
- Un utilisateur nommé `kali`.
- Les éléments nécessaires à la configuration du bureau.

Le paquet `kali-wallpapers-2019.4` a également été installé afin de disposer des fonds d'écran correspondants.

Une correction concernant le chemin du fond d'écran par défaut a été intégrée à la construction de l'image :

```dockerfile
RUN mkdir -p /usr/share/images/desktop-base && \
    ln -sf /usr/share/backgrounds/kali/kali-small-logo-16x9.png \
    /usr/share/images/desktop-base/default
```

Cette instruction crée le répertoire nécessaire et établit un lien symbolique vers l'image utilisée comme fond d'écran par défaut.

## 5.3. Construction de l'image

La construction a été réalisée depuis le répertoire contenant le Dockerfile.

Commande utilisée :

```bash
docker build -t kali-gui .
```

Explication :

- `docker build` lance la construction d'une image.
- `-t kali-gui` attribue le nom `kali-gui` à l'image.
- `.` indique que le répertoire courant est utilisé comme contexte de construction.

La construction a nécessité environ 1 728 secondes, soit près de 29 minutes.

Ce délai s'explique par le téléchargement et l'installation des différents composants nécessaires à l'environnement graphique et aux services du conteneur.

## 5.4. Vérification de l'image

Pour vérifier que l'image a été créée :

```bash
docker images
```

Cette commande affiche les images Docker disponibles localement.

Pour rechercher spécifiquement l'image Kali :

```bash
docker images kali-gui
```

La présence de `kali-gui` confirme que l'image personnalisée est disponible pour créer un conteneur.

**Résultat obtenu :** l'image personnalisée `kali-gui:latest` a été construite avec succès.

# 6. Création du conteneur

## 6.1. Principe

Une fois l'image construite, un conteneur peut être créé à partir de celle-ci.

Le conteneur représente une instance de l'image en cours d'exécution. Il possède sa propre configuration d'exécution, notamment son nom, son nom d'hôte, ses ports, ses interfaces réseau et ses montages de répertoires.

Le conteneur utilisé dans ce laboratoire est nommé :

```text
kali-gui-session
```

## 6.2. Commande de création

La commande utilisée est la suivante :

```bash
docker run -d \
  --name kali-gui-session \
  --hostname kali-gui \
  --network bridge \
  -p 3390:3389 \
  --cap-add=NET_ADMIN \
  --cap-add=NET_RAW \
  --device=/dev/net/tun \
  -v /mnt/d/conteneur-kali/kali-gui/data:/home/kali/work \
  --restart=no \
  kali-gui:latest \
  sh -c "service xrdp start && tail -f /dev/null"
```

## 6.3. Explication des paramètres

| Paramètre | Fonction |
|---|---|
| `docker run` | Crée et démarre un conteneur |
| `-d` | Exécute le conteneur en arrière-plan |
| `--name` | Définit le nom du conteneur |
| `--hostname` | Définit le nom d'hôte interne |
| `--network bridge` | Utilise le réseau Docker bridge |
| `-p 3390:3389` | Associe le port 3390 de l'hôte au port 3389 du conteneur |
| `--cap-add=NET_ADMIN` | Ajoute la capacité Linux NET_ADMIN |
| `--cap-add=NET_RAW` | Ajoute la capacité Linux NET_RAW |
| `--device=/dev/net/tun` | Rend le périphérique TUN accessible au conteneur |
| `-v` | Monte un répertoire de l'hôte dans le conteneur |
| `--restart=no` | Désactive le redémarrage automatique du conteneur |
| `kali-gui:latest` | Désigne l'image utilisée |
| `sh -c` | Exécute une commande dans le shell du conteneur |

La commande finale :

```bash
service xrdp start && tail -f /dev/null
```

démarre le service XRDP, puis maintient un processus actif afin que le conteneur continue de fonctionner.

L'opérateur `&&` signifie que la deuxième commande est exécutée uniquement si la première réussit.

## 6.4. Pourquoi utiliser certaines capacités Linux ?

La capacité `NET_ADMIN` permet d'effectuer certaines opérations d'administration réseau, comme la configuration d'interfaces et de routes.

La capacité `NET_RAW` autorise certaines opérations utilisant des sockets réseau brutes. Elle peut être nécessaire pour certains types d'analyses réseau.

Le périphérique `/dev/net/tun` est utilisé pour créer des interfaces réseau virtuelles de type TUN/TAP. Dans ce laboratoire, il est nécessaire au fonctionnement du tunnel VPN.

Ces autorisations sont ajoutées pour répondre aux besoins du laboratoire. Elles ne doivent pas être considérées comme nécessaires à tous les conteneurs Kali.

# 7. Vérification du conteneur

Après sa création, plusieurs commandes permettent de vérifier son état.

## 7.1. Afficher les conteneurs actifs

```bash
docker ps
```

Cette commande affiche les conteneurs en cours d'exécution.

Le conteneur attendu est :

```text
kali-gui-session
```

La sortie observée indiquait notamment l'association de ports :

```text
0.0.0.0:3390->3389/tcp
```

Cela confirme que le port 3390 de l'hôte est associé au port 3389 du conteneur.

## 7.2. Afficher tous les conteneurs

```bash
docker ps -a
```

Contrairement à `docker ps`, cette commande affiche également les conteneurs arrêtés.

Elle est utile pour retrouver un ancien conteneur ou vérifier l'état d'une instance qui n'est plus active.

## 7.3. Consulter les journaux

```bash
docker logs kali-gui-session
```

Cette commande affiche les journaux produits par le conteneur.

Elle permet de rechercher des erreurs lors du démarrage des services.

Pour suivre les journaux en temps réel :

```bash
docker logs -f kali-gui-session
```

## 7.4. Accéder au terminal du conteneur

```bash
docker exec -it kali-gui-session bash
```

Cette commande ouvre un shell interactif dans le conteneur.

- `docker exec` exécute une commande dans un conteneur existant.
- `-i` conserve l'entrée interactive.
- `-t` attribue un terminal.
- `bash` ouvre le shell Bash.

Pour quitter le conteneur :

```bash
exit
```

Cette commande ferme la session shell sans arrêter automatiquement le conteneur.

# 8. Accès graphique avec XRDP

## 8.1. Rôle de XFCE

XFCE est un environnement de bureau graphique Linux.

Contrairement à une installation Kali utilisée uniquement en ligne de commande, XFCE fournit une interface comprenant un bureau, des fenêtres, un gestionnaire de fichiers, un menu d'applications et un terminal graphique.

Son utilisation permet de travailler dans Kali avec une interface proche de celle d'un système Linux de bureau classique.

## 8.2. Rôle de XRDP

XRDP est un service permettant d'accéder à un environnement graphique Linux à travers le protocole RDP.

Dans ce laboratoire, le service XRDP est exécuté à l'intérieur du conteneur Kali.

Le port utilisé par XRDP est :

```text
3389/tcp
```

Le port est publié sur l'hôte avec cette association :

```text
3390:3389
```

Le premier numéro correspond au port de l'hôte et le second au port du conteneur.

## 8.3. Connexion depuis Windows

Pour accéder au bureau Kali :

1. Ouvrir l'application Connexion Bureau à distance de Windows.
2. Entrer l'adresse suivante :

```text
localhost:3390
```

3. Valider la connexion.
4. Entrer les identifiants de l'utilisateur Kali.
5. Accéder au bureau XFCE.

L'utilisateur créé dans l'image est nommé `kali`.

Le mot de passe initial configuré pendant la préparation de l'image doit être remplacé par un mot de passe robuste avant toute utilisation prolongée ou exposition à un réseau non fiable.

## 8.4. Vérification du service

Depuis le terminal du conteneur :

```bash
service xrdp status
```

Cette commande permet de consulter l'état du service XRDP.

Pour démarrer le service manuellement :

```bash
service xrdp start
```

Pour vérifier les processus associés :

```bash
ps aux | grep xrdp
```

Un processus `xrdp-chansrv` a également été observé pendant les vérifications de l'environnement graphique.

Il participe à la gestion des canaux de communication associés à une session XRDP.

## 8.5. Copier et coller dans le terminal

Lors de l'utilisation du terminal Linux dans l'interface graphique, les raccourcis clavier peuvent différer de ceux utilisés dans certaines applications Windows.

Les raccourcis utilisés sont :

- `Ctrl + Shift + C` : copier dans le terminal.
- `Ctrl + Shift + V` : coller dans le terminal.
- `Ctrl + C` : interrompre un processus en cours dans le terminal.

Cette distinction est importante : `Ctrl + C` ne correspond pas systématiquement à une opération de copie dans un terminal Linux.

# 9. Stockage persistant

## 9.1. Problématique

Un conteneur possède son propre système de fichiers. Cependant, les données enregistrées uniquement à l'intérieur de ce système de fichiers peuvent être perdues lorsqu'un conteneur est supprimé.

Il est donc nécessaire de séparer les données de travail du cycle de vie du conteneur.

Dans ce laboratoire, un montage de type bind mount est utilisé.

## 9.2. Configuration du montage

Le répertoire de l'hôte :

```text
/mnt/d/conteneur-kali/kali-gui/data
```

est associé au répertoire du conteneur :

```text
/home/kali/work
```

La configuration utilisée dans la commande Docker est :

```bash
-v /mnt/d/conteneur-kali/kali-gui/data:/home/kali/work
```

## 9.3. Fonctionnement

Le répertoire `data` se trouve physiquement dans l'espace de fichiers accessible depuis Windows.

Le répertoire `/home/kali/work` est son point de montage à l'intérieur du conteneur.

Lorsqu'un fichier est enregistré dans `/home/kali/work`, il est également accessible depuis le répertoire partagé de l'hôte.

Cette approche facilite la récupération des fichiers et leur conservation entre plusieurs exécutions du conteneur.

## 9.4. Vérification

Depuis le conteneur :

```bash
ls -la /home/kali/work
```

Depuis Ubuntu :

```bash
ls -la /mnt/d/conteneur-kali/kali-gui/data
```

Les deux emplacements doivent présenter les mêmes fichiers et répertoires, sous réserve des permissions applicables.

**À retenir :** un bind mount n'est pas la même chose qu'un volume Docker nommé. Ici, un chemin précis de l'hôte est directement associé à un chemin du conteneur.

# 10. Configuration du VPN OpenVPN

## 10.1. Objectif

L'environnement Kali a été configuré pour pouvoir établir une connexion VPN depuis le conteneur.

L'objectif est de disposer d'une connectivité réseau supplémentaire pour les activités de laboratoire nécessitant l'accès à un réseau distant.

OpenVPN utilise un tunnel réseau virtuel pour transporter le trafic destiné aux routes configurées par le serveur VPN.

## 10.2. Vérification de l'interface TUN

Avant la connexion VPN, le périphérique TUN a été vérifié depuis l'environnement Linux.

```bash
ls -l /dev/net/tun
```

Le module TUN était disponible dans l'environnement WSL2.

La commande suivante permet de vérifier les interfaces réseau dans le conteneur :

```bash
ip addr
```

Avant la connexion VPN, les interfaces observées étaient :

```text
lo       UNKNOWN   127.0.0.1/8 ::1/128
eth0@if56 UP       172.17.0.2/16
```

L'interface `lo` correspond à l'interface de bouclage locale.

L'interface `eth0` représente la connexion réseau du conteneur fournie par Docker.

## 10.3. Établissement de la connexion

La connexion OpenVPN a été lancée depuis le conteneur avec la commande :

```bash
sudo openvpn --config /home/kali/work/stoneleviregular.ovpn
```

Le fichier `.ovpn` contient les paramètres nécessaires à la connexion au serveur VPN.

Il doit rester privé et ne doit pas être publié dans un dépôt GitHub.

Pendant la connexion, OpenVPN a effectué les opérations suivantes :

- Établissement de la connexion avec le serveur VPN.
- Négociation des paramètres cryptographiques.
- Vérification du certificat du serveur.
- Établissement du tunnel TLS.
- Réception des paramètres réseau transmis par le serveur.
- Installation des routes nécessaires.

La connexion a été établie avec succès et le certificat du serveur a été vérifié.

## 10.4. Apparition de l'interface tun0

Après l'établissement de la connexion, une nouvelle interface réseau est apparue :

```text
tun0     UNKNOWN   192.168.161.122/18
```

La configuration réseau observée était alors :

```text
lo       UNKNOWN   127.0.0.1/8 ::1/128
eth0@if56 UP       172.17.0.2/16
tun0     UNKNOWN   192.168.161.122/18
```

L'interface `tun0` correspond au tunnel VPN.

L'adresse attribuée à cette interface est :

```text
192.168.161.122/18
```

Le serveur VPN a également transmis une route :

```text
10.64.0.0 255.240.0.0
```

Cette route correspond au réseau :

```text
10.64.0.0/12
```

La route permet d'acheminer vers le tunnel le trafic destiné au réseau concerné.

## 10.5. Comprendre les deux interfaces réseau

Deux interfaces principales sont présentes lorsque le VPN est actif :

| Interface | Fonction |
|---|---|
| `eth0` | Connexion réseau fournie par Docker |
| `tun0` | Tunnel réseau virtuel OpenVPN |

`eth0` assure la connectivité réseau initiale du conteneur.

`tun0` est créée par OpenVPN et permet de transporter le trafic correspondant aux routes VPN.

Il ne faut pas conclure que tout le trafic Internet passe automatiquement par le VPN. Cela dépend des routes installées par le serveur et de la configuration reçue.

## 10.6. Vérification de la table de routage

La commande suivante permet d'afficher les routes :

```bash
ip route
```

Elle permet notamment de vérifier quelle interface est utilisée pour atteindre une destination.

Pour obtenir une information sur le chemin choisi pour une destination particulière :

```bash
ip route get 10.64.0.1
```

Cette vérification permet de déterminer si la destination est acheminée par l'interface VPN.

## 10.7. Vérification de l'état des interfaces

```bash
ip addr
```

Cette commande permet de vérifier la présence de `tun0` après la connexion.

Pour vérifier les processus OpenVPN :

```bash
ps aux | grep openvpn
```

Pour interrompre la connexion, il faut arrêter le processus OpenVPN. La disparition de `tun0` permet ensuite de constater que le tunnel n'est plus actif.

## 10.8. Avertissement observé

Pendant la connexion, un avertissement concernant `mssfix` a été affiché :

```text
mssfix cannot be used in this context ([PUSH-OPTIONS])
```

Malgré cet avertissement, la connexion VPN a été établie.

Il est donc important de distinguer un avertissement de configuration d'une erreur empêchant l'établissement du tunnel.

# 11. Commandes Docker à mémoriser

Les commandes suivantes constituent les opérations les plus utiles pour administrer le laboratoire.

## 11.1. Gestion des images

Afficher les images disponibles :

```bash
docker images
```

Construire l'image personnalisée :

```bash
docker build -t kali-gui .
```

Supprimer une image :

```bash
docker rmi kali-gui
```

Cette dernière commande ne doit être utilisée que lorsque l'image n'est plus nécessaire et qu'aucun conteneur ne dépend d'elle.

## 11.2. Gestion des conteneurs

Afficher les conteneurs actifs :

```bash
docker ps
```

Afficher tous les conteneurs :

```bash
docker ps -a
```

Démarrer un conteneur arrêté :

```bash
docker start kali-gui-session
```

Arrêter un conteneur :

```bash
docker stop kali-gui-session
```

Redémarrer un conteneur :

```bash
docker restart kali-gui-session
```

Supprimer un conteneur arrêté :

```bash
docker rm kali-gui-session
```

## 11.3. Administration et diagnostic

Afficher les journaux :

```bash
docker logs kali-gui-session
```

Suivre les journaux en direct :

```bash
docker logs -f kali-gui-session
```

Afficher les paramètres détaillés du conteneur :

```bash
docker inspect kali-gui-session
```

Afficher la consommation de ressources :

```bash
docker stats
```

Ouvrir un terminal dans le conteneur :

```bash
docker exec -it kali-gui-session bash
```

## 11.4. Nettoyage

Afficher l'espace utilisé par Docker :

```bash
docker system df
```

Supprimer les ressources inutilisées :

```bash
docker system prune
```

Cette dernière commande doit être utilisée avec prudence, car elle peut supprimer des ressources Docker qui ne sont plus utilisées.

# 12. Concepts appris

## 12.1. Différence entre image et conteneur

Une image Docker est un modèle contenant les éléments nécessaires à la création d'un environnement.

Un conteneur est une instance créée à partir de cette image.

Dans ce laboratoire :

- `kali-gui:latest` est l'image personnalisée.
- `kali-gui-session` est le conteneur créé à partir de cette image.

Une même image peut servir à créer plusieurs conteneurs indépendants.

## 12.2. Conteneurisation et virtualisation

Une machine virtuelle possède généralement son propre système d'exploitation invité et son propre noyau.

Un conteneur Linux partage le noyau Linux de l'environnement qui l'exécute, tout en bénéficiant d'une isolation des processus, des ressources et des espaces de noms.

Cette différence explique pourquoi un conteneur est généralement plus léger qu'une machine virtuelle complète.

Cependant, un conteneur ne remplace pas systématiquement une machine virtuelle. Certains scénarios nécessitent un système d'exploitation complet, un noyau spécifique ou une isolation différente.

## 12.3. Rôle de WSL2 et Docker Desktop

WSL2 fournit un environnement Linux intégré à Windows.

Docker Desktop utilise son infrastructure pour exécuter les conteneurs Linux.

Il faut donc distinguer :

- Windows : système hôte.
- WSL2 Ubuntu : environnement Linux utilisé pour travailler.
- Docker Desktop : gestion de l'environnement d'exécution Docker.
- Conteneur Kali : environnement isolé créé à partir de l'image.

## 12.4. Persistance des données

Les données internes d'un conteneur ne doivent pas être considérées comme un stockage permanent.

Le bind mount utilisé dans le laboratoire associe un répertoire de l'hôte à un répertoire du conteneur.

Cette méthode permet de conserver les fichiers indépendamment de la recréation du conteneur, tant que le dossier source est préservé.

## 12.5. Réseau bridge

Le réseau bridge est un mode de réseau Docker permettant aux conteneurs de communiquer à travers un réseau virtuel.

Dans cette configuration, le conteneur Kali possède une interface `eth0`.

Le port RDP est publié vers l'hôte afin que Windows puisse accéder au service XRDP.

## 12.6. Capacités Linux

Les capacités Linux permettent d'accorder certaines permissions spécifiques à un processus sans lui donner nécessairement tous les privilèges de l'administrateur.

Dans le laboratoire :

- `NET_ADMIN` est utilisé pour certaines opérations d'administration réseau.
- `NET_RAW` permet certaines opérations réseau utilisant des sockets brutes.
- `/dev/net/tun` est nécessaire à la création du tunnel TUN utilisé par OpenVPN.

Cette approche est préférable à l'attribution systématique du mode privilégié complet.

# 13. Limites et précautions de sécurité

## 13.1. Isolation du conteneur

Un conteneur offre une isolation, mais il ne doit pas être considéré comme équivalent à une machine virtuelle complète.

Le partage du noyau Linux et les permissions accordées au conteneur doivent être pris en considération.

Il est donc important de limiter les privilèges, les périphériques accessibles et les ports publiés.

## 13.2. Gestion des secrets

Les fichiers suivants ne doivent pas être publiés dans le dépôt :

- Fichiers de configuration VPN sensibles.
- Clés privées.
- Certificats privés.
- Mots de passe.
- Jetons d'accès.
- Fichiers `.env` contenant des secrets.

Le fichier `.gitignore` doit exclure ces éléments.

Une exclusion Git ne constitue cependant pas une protection suffisante si un secret a déjà été envoyé dans l'historique du dépôt. Dans ce cas, il faut traiter le secret comme compromis et prendre les mesures nécessaires.

## 13.3. Permissions réseau

Les capacités supplémentaires accordées au conteneur augmentent les possibilités d'action sur le réseau.

Elles doivent être limitées aux besoins du laboratoire.

Il faut éviter d'utiliser `--privileged` lorsque des capacités spécifiques suffisent.

## 13.4. Exposition de XRDP

Le service XRDP est accessible par le port publié sur l'hôte.

Il faut éviter d'exposer ce service directement à un réseau public sans mesures de protection adaptées.

Le mot de passe initial de l'utilisateur Kali doit être remplacé.

## 13.5. Utilisation du VPN

La présence de l'interface `tun0` confirme l'établissement d'un tunnel réseau, mais ne garantit pas que toutes les communications passent par ce tunnel.

La table de routage doit être vérifiée pour déterminer les destinations concernées.

Les fichiers VPN doivent rester confidentiels.

# 14. Prochaines étapes et améliorations envisagées

Le laboratoire constitue une première base fonctionnelle. Plusieurs améliorations peuvent être réalisées progressivement.

Les éléments ci-dessous sont des pistes de développement et ne doivent pas être considérés comme déjà déployés.

## 14.1. Amélioration de la gestion des conteneurs

Étudier Docker Compose afin de décrire et de gérer plusieurs services à partir d'un fichier YAML.

Cela permettrait de faciliter la création, le démarrage et l'arrêt d'un environnement composé de plusieurs conteneurs.

## 14.2. Création d'un réseau de laboratoire dédié

Créer un réseau Docker personnalisé afin de connecter Kali à des conteneurs cibles.

Cette étape permettrait d'étudier la communication entre plusieurs conteneurs et le fonctionnement de la résolution DNS interne de Docker.

## 14.3. Déploiement de services cibles

Ajouter des services volontairement vulnérables ou des applications de test dans un environnement isolé.

Ces services pourraient servir à pratiquer l'analyse réseau, l'identification des services et les tests de sécurité autorisés.

Les exercices devront rester limités à l'environnement de laboratoire.

## 14.4. Renforcement de la sécurité

Approfondir les mesures suivantes :

- Utilisation d'un utilisateur non privilégié.
- Réduction des capacités Linux accordées au conteneur.
- Limitation des ressources CPU et mémoire.
- Contrôle des ports publiés.
- Vérification des images avec des outils d'analyse de vulnérabilités.
- Surveillance des journaux.
- Segmentation des réseaux Docker.

## 14.5. Amélioration de la documentation

Ajouter progressivement :

- Des captures d'écran des configurations importantes.
- Les résultats des vérifications.
- Les problèmes rencontrés et leurs solutions.
- Les fichiers de configuration non sensibles.
- Des schémas d'architecture.
- Une documentation anglaise des étapes techniques.

---

# Conclusion

Ce laboratoire a permis de construire un environnement Kali Linux personnalisé et conteneurisé, accessible graphiquement depuis Windows.

La réalisation a mobilisé plusieurs mécanismes complémentaires : construction d'images Docker, création de conteneurs, configuration de XFCE et XRDP, association de ports, stockage persistant, gestion des interfaces réseau et intégration d'OpenVPN.

Au-delà de la mise en place d'un environnement de travail, ce projet constitue une expérimentation pratique des principes de conteneurisation et de leur utilisation dans un contexte de cybersécurité.

La documentation de ces opérations permet de conserver une trace des choix techniques et des commandes utilisées, tout en constituant une base pour de futures expérimentations.

**Fin du carnet technique – Kali Docker Lab**
