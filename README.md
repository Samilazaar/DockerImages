# DockerImages

Images Docker du projet **SkillHub**, stockées via **Git LFS**.

## Prérequis

- [Docker](https://www.docker.com/products/docker-desktop) installé et lancé (icône 🐳 active)
- [Git LFS](https://git-lfs.com) installé (nécessaire pour télécharger les images) :
  ```bash
  # macOS
  brew install git-lfs
  git lfs install
  ```

## Images disponibles

| Fichier | Description |
|---|---|
| `skillhub-app.tar.gz` | Application SkillHub (Symfony 8 / PHP 8.4, serveur web inclus) |

## Récupérer les images

```bash
git clone https://github.com/Samilazaar/DockerImages.git
cd DockerImages
```

> ⚠️ Sans Git LFS, les fichiers `.tar.gz` seront vides (juste un pointeur).
> Si c'est le cas, lancer : `git lfs pull`

## Charger une image dans Docker

```bash
docker load -i skillhub-app.tar.gz
```

Vérifier que l'image est bien chargée :

```bash
docker images
# → skillhub-app  latest  ...
```

## Lancer l'image

```bash
docker run -p 8080:80 skillhub-app:latest
```

Puis ouvrir dans le navigateur : **http://localhost:8080**

> ℹ️ L'image contient uniquement l'application. Pour un fonctionnement complet
> (PostgreSQL + MongoDB), il faut aussi le `compose.yaml` du projet SkillHub.

## Commandes utiles

| Action | Commande |
|---|---|
| Lancer en arrière-plan | `docker run -d -p 8080:80 skillhub-app:latest` |
| Voir les conteneurs actifs | `docker ps` |
| Arrêter un conteneur | `docker stop <id>` |
| Supprimer l'image | `docker rmi skillhub-app:latest` |
