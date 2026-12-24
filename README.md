# ViteBon

Projet personnel réalisé dans le cadre de la formation Développeur Web et Web Mobile.

## Prérequis

Pour installer et lancer le projet, vous devez disposer de :

- Git
- Docker Desktop ou Docker Engine
- Docker Compose
- WSL2 (environnement Windows)

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Sergi1480/Exercice-Github.git
cd Exercice-Github
```

### 2. Configuration de l'environnement

Un fichier `.env.example` est fourni comme modèle de configuration.

Si des variables d'environnement doivent être utilisées :

```bash
cp .env.example .env
```

Le fichier `.env` est volontairement exclu du suivi Git.

### 3. Démarrer le projet

Lancer les services avec Docker Compose :

```bash
docker compose up -d
```

### 4. Accéder au projet

Le serveur Nginx est accessible à l'adresse suivante :

http://localhost:8080

Pour vérifier l'état des conteneurs :

```bash
docker compose ps
```

Pour arrêter les services :

```bash
docker compose down
```

## Gestion de projet

- [Tableau Trello](https://trello.com/invite/b/6b2a46048f4f6c5d4262bf61/ATTI5b731b8d2d1675b42d60e02f15bc05a3BA899B4F/🎨-projet-figma-de-lidee-au-prototype)

## Maquettes et prototypes Figma

- [Voir le projet sur Figma](https://www.figma.com/design/C1qGPAaqOHnO0hDtIshmJh/FoodApp?node-id=1-6&t=JKqUi55vJMo5cuU5-1)
- [Voir le prototype mobile](https://www.figma.com/proto/C1qGPAaqOHnO0hDtIshmJh/FoodApp?node-id=20-52&p=f&t=5XPak0jPqQRx8dw2-1&scaling=min-zoom&content-scaling=fixed&page-id=1%3A6&starting-point-node-id=20%3A52&show-proto-sidebar=1)
- [Voir le prototype desktop](https://www.figma.com/proto/C1qGPAaqOHnO0hDtIshmJh/FoodApp?node-id=23-1079&t=tettzxTZuFueqfIU-1&scaling=min-zoom&content-scaling=fixed&page-id=1%3A6&starting-point-node-id=23%3A1079&show-proto-sidebar=1)
