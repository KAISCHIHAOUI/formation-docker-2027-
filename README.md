# Formation Docker : Architecture, Sécurité et CI/CD (Édition 2027)

Travaux pratiques de la formation **Maîtriser Docker en production et en développement** (3 jours / 21 heures).

---

## 📋 Prérequis techniques

Avant le début de la session, assurez-vous de disposer sur votre poste de travail de :

* **Système d'exploitation** : Linux (Ubuntu/Debian/Fedora), macOS ou Windows 11 avec **WSL2** activé.
* **Matériel recommandé** : 16 Go de RAM minimum et 20 Go d'espace disque libre.
* **Outils installés** :
  * **Docker Engine / Docker Desktop** (avec support de BuildKit et Docker Compose v2+)
  * **Git**
  * Un éditeur de code (VS Code recommandé avec l'extension officielle *Docker*)
  * Un compte gratuit sur [Docker Hub](https://docker.com) (requis pour Docker Scout et le push d'images au Jour 3)

### Vérification rapide de votre environnement

Ouvrez un terminal et exécutez les commandes suivantes :

```bash
docker --version
docker compose version
docker buildx version
docker scout version
```

Testez le bon fonctionnement du moteur avec un conteneur éphémère :

```bash
docker run --rm hello-world
```

---

## 🗂️ Structure du dépôt

```text
formation-docker-2027/
├── README.md                  # Ce guide d'accueil et de démarrage
├── app/                       # Application fil rouge (Frontend, API, Worker)
│   ├── frontend/
│   ├── api/
│   └── worker/
├── labs/                      # Énoncés détaillés des 6 travaux pratiques
│   ├── tp1-cycle-vie-limites.md
│   ├── tp2-reseau-volumes.md
│   ├── tp3-dockerfile-buildkit.md
│   ├── tp4-compose-watch.md
│   ├── tp5-securite-scout.md
│   └── tp6-bake-cicd-ia.md
├── infra/                     # Configurations reverse proxy et outils de monitoring
└── .github/workflows/         # Exemples de pipelines CI/CD pour le TP 6
```

---

## 📅 Programme des Travaux Pratiques

| Jour | Atelier | Thèmes abordés | Durée |
| :--- | :--- | :--- | :---: |
| **Jour 1** | **TP 1** — Cycle de vie & limites | Limites mémoire (`--memory`), diagnostic OOM Killer (`Exit Code 137`), gestion du `PID 1` et `SIGTERM` | 45 min |
| **Jour 1** | **TP 2** — Réseau & Stockage | Réseau `bridge` isolé, résolution DNS interne, persistance PostgreSQL via volumes nommés | 45 min |
| **Jour 2** | **TP 3** — Optimisation BuildKit | `.dockerignore`, cache des couches, `--mount=type=cache`, build multi-étapes et utilisateur non-root | 60 min |
| **Jour 2** | **TP 4** — Orchestration Compose | `compose.yaml`, `healthcheck`, `depends_on`, profils (`debug`) et développement en direct avec `compose watch` | 60 min |
| **Jour 3** | **TP 5** — Sécurité & Scout | Audit CVE avec `docker scout`, conteneur en lecture seule (`--read-only`), `--cap-drop=ALL` | 60 min |
| **Jour 3** | **TP 6** — Bake CI/CD & IA locale | Builds parallèles multi-architectures (`amd64`/`arm64`) avec `docker-bake.hcl` et modèle IA local | 45 min |

---

## 🚀 Démarrage rapide

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com
   cd formation-docker-2027
   ```

2. **Se positionner sur la branche d'un TP :**
   * Chaque TP dispose d'une branche de départ (`tp1-start` à `tp6-start`) et d'une branche de correction (`tp1-solution` à `tp6-solution`).
   ```bash
   git checkout tp1-start
   ```

3. **Consulter l'énoncé correspondant** dans le dossier `labs/` et suivre les étapes demandées.

---

## 🧹 Nettoyage entre deux ateliers

Pour repartir d'un environnement propre si nécessaire (attention : supprime les conteneurs arrêtés et réseaux inutilisés) :

```bash
docker system prune -f
```

Pour supprimer également les volumes inutilisés :

```bash
docker volume prune -f
```

---

## 📚 Ressources utiles

* [Documentation officielle Docker](https://docker.com)
* [Référence du fichier Dockerfile](https://docker.com)
* [Spécification Compose](https://docker.com)
* [Documentation Docker Scout](https://docker.com)
* [Documentation Docker Buildx & Bake](https://docker.com)
