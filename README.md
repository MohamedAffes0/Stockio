<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./docs/images/logo-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="./docs/images/logo-light.svg">
        <img src="./docs/images/logo-light.svg" width=450px>
    </picture>
</p>

<p align="center">
    <img src="https://img.shields.io/badge/Backend-Rust-orange?logo=rust&logoColor=white">
    <img src="https://img.shields.io/badge/Frontend-Leptos-EF3939?logo=webassembly&logoColor=white">
    <img src="https://img.shields.io/badge/ML-Python-3776AB?logo=python&logoColor=white">
    <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql&logoColor=white">
    <img src="https://img.shields.io/badge/Android-Capacitor-119EFF?logo=capacitor&logoColor=white">
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white">
</p>

# Stockio

Plateforme d'e-commerce et de gestion de stock pour la Tunisie : boutique, panier, commandes, coupons, livraison, tableau de bord administrateur, et un service d'apprentissage automatique pour les prévisions, les alertes de stock et les suggestions.

Ce dépôt réunit le tout : il contient le `docker-compose.yml` et le `.env.example` de la stack, et référence les trois projets sous forme de **submodules Git**.

## Les dépôts

| Dossier | Dépôt | Rôle | Technologies |
|---|---|---|---|
| [`Stockio-backend`](https://github.com/MohamedAffes0/Stockio-backend) | API REST | Catalogue, panier, commandes, coupons, livraison, authentification | Rust, Axum, SQLx, PostgreSQL |
| [`Stockio-frontend`](https://github.com/MohamedAffes0/Stockio-frontend) | Application web et Android | Boutique, administration, espace livreur | Rust, Leptos (CSR), Trunk, Capacitor |
| [`Stockio-ml`](https://github.com/MohamedAffes0/Stockio-ml) | Service ML | Suggestions, prévisions, alertes, retards, coupons | Python, FastAPI, LightGBM |

La documentation détaillée est dans le dossier `docs/` de chaque dépôt (voir [Documentation](#documentation)).

## Documentation

### Backend ([`Stockio-backend`](https://github.com/MohamedAffes0/Stockio-backend/tree/main/docs))

| Document | Contenu |
|---|---|
| [architecture.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/architecture.md) | Organisation du code et des modules |
| [api.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/api.md) | Requêtes de l'API REST |
| [authentification.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/authentification.md) | Jetons JWT, rôles, rafraîchissement |
| [base-de-donnees.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/base-de-donnees.md) | Schéma PostgreSQL |
| [regles-metier.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/regles-metier.md) | Stock, commandes, coupons, livraison |
| [service-ml.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/service-ml.md) | Échanges avec le service ML |
| [stockage.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/stockage.md) | Images envoyées (`uploads`) |
| [tests.md](https://github.com/MohamedAffes0/Stockio-backend/blob/main/docs/tests.md) | Tests et CI |

### Frontend ([`Stockio-frontend`](https://github.com/MohamedAffes0/Stockio-frontend/tree/main/docs))

| Document | Contenu |
|---|---|
| [architecture.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/architecture.md) | Organisation du code Leptos |
| [routes.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/routes.md) | Pages et navigation |
| [authentification.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/authentification.md) | Connexion et session |
| [api-backend.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/api-backend.md) | Client de l'API |
| [boutique.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/boutique.md) | Espace client |
| [administration.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/administration.md) | Espace administrateur |
| [livreur.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/livreur.md) | Espace livreur |
| [styles.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/styles.md) | Styles et thème |
| [deploiement.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/deploiement.md) | Build et déploiement |
| [android.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/android.md) | Application Android (Capacitor) |
| [tests.md](https://github.com/MohamedAffes0/Stockio-frontend/blob/main/docs/tests.md) | Tests et CI |

### Service ML ([`Stockio-ml`](https://github.com/MohamedAffes0/Stockio-ml/tree/main/docs))

| Document | Contenu |
|---|---|
| [api.md](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/api.md) | Référence de l'API du service ML |
| [dataset.md](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/dataset.md) | Données : dataset CSV ou base PostgreSQL |
| M1 : [suggestions](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M1-suggestions.md), [commandes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M1-commandes.md) | Suggestions de produits (page client) |
| M2 : [prévision](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M2-prevision.md), [commandes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M2-commandes.md) | Prévision de la demande (admin) |
| M3 : [alertes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M3-alertes.md), [commandes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M3-commandes.md) | Alertes de rupture et de surstock (admin) |
| M4 : [retard](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M4-retard.md), [commandes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M4-commandes.md) | Risque de retard de livraison |
| M5 : [coupons](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M5-coupons.md), [commandes](https://github.com/MohamedAffes0/Stockio-ml/blob/main/docs/M5-commandes.md) | Ciblage des coupons (modèle d'uplift) |

## Architecture

```
 navigateur / application Android
              │
              ▼
   frontend (nginx, :8080) ──/api, /uploads──►  backend (Axum, :3000)
                                                  │            │
                                                  ▼            ▼
                                          PostgreSQL (db)   ml (FastAPI, interne)
                                                  ▲            │
                                                  └────────────┘
```

| Service | Image / source | Port local | Remarque |
|---|---|---|---|
| `db` | `postgres:18` | `127.0.0.1:5433` | Données dans le volume `db-data` |
| `backend` | `./Stockio-backend` | `127.0.0.1:3000` | Images envoyées dans le volume `uploads` |
| `frontend` | `./Stockio-frontend` | `127.0.0.1:8080` | nginx sert le build et relaie `/api` et `/uploads` |
| `ml` | `./Stockio-ml` | aucun | Sans authentification : seul le backend l'appelle |

## Démarrage

```bash
git clone --recurse-submodules https://github.com/MohamedAffes0/Stockio.git
cd Stockio

cp .env.example .env
# renseigner au minimum POSTGRES_PASSWORD, JWT_SECRET (openssl rand -hex 32),
# ADMIN_EMAIL et ADMIN_PASSWORD

docker compose up -d --build
```

L'application est ensuite disponible sur <http://localhost:8080>. Le premier administrateur est créé au démarrage à partir de `ADMIN_EMAIL` et `ADMIN_PASSWORD`.

Si le dépôt a été cloné sans `--recurse-submodules` :

```bash
git submodule update --init --recursive
```

Le service `ml` lit les modèles dans `Stockio-ml/models` : ils doivent être entraînés avant le démarrage (voir le README de `Stockio-ml`). Tant que le service est arrêté, les suggestions du backend sont vides.

## Configuration

Les variables sont lues dans `.env`, à côté du `docker-compose.yml` (ce fichier n'est pas versionné). Le modèle est `.env.example`.

| Variable | Défaut | Rôle |
|---|---|---|
| `POSTGRES_PASSWORD` | obligatoire | Mot de passe de la base (lettres et chiffres seulement : il passe dans une URL) |
| `JWT_SECRET` | obligatoire | Secret de signature des jetons, 32 caractères minimum |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_FULL_NAME` | vides | Premier administrateur (mot de passe de 8 caractères minimum) |
| `ACCESS_TOKEN_EXPIRATION_MINUTES` | `60` | Durée du jeton d'accès |
| `REFRESH_TOKEN_EXPIRATION_DAYS` | `7` | Durée du jeton de rafraîchissement |
| `SHIPPING_FEE` | `7.000` | Frais de livraison (TND) |
| `FREE_SHIPPING_THRESHOLD` | `150.000` | Seuil de livraison gratuite (TND) |
| `FRONTEND_PORT`, `BACKEND_PORT`, `POSTGRES_PORT` | `8080`, `3000`, `5433` | Ports publiés sur la machine |
| `BACKEND_HOST` | `127.0.0.1` | `0.0.0.0` ouvre le backend au réseau local (application Android) |
| `CORS_ORIGINS` | vide | Origines autorisées à appeler l'API, séparées par des virgules |
| `ML_PATH`, `FRONTEND_PATH` | `./Stockio-ml`, `./Stockio-frontend` | Dossiers de build des services |
| `STOCKIO_ALERTS_SECONDS`, `STOCKIO_REFRESH_SECONDS` | `0` | Recalcul des alertes et rechargement des données, en secondes (`0` : jamais) |

## Application Android

L'application est le même frontend, emballé avec Capacitor. Elle appelle le backend du PC sur le réseau local : mettre `BACKEND_HOST=0.0.0.0` et `CORS_ORIGINS=https://localhost,http://localhost` dans `.env`, puis suivre `Stockio-frontend/docs/android.md`.

## Travailler avec les submodules

Chaque submodule est figé sur un commit précis. Après un push dans un des dépôts, mettre à jour le pointeur ici :

```bash
git add Stockio-backend          # ou Stockio-frontend, Stockio-ml
git commit -m "chore: update backend"
git push
```

Pour récupérer les derniers commits de chaque dépôt :

```bash
git submodule update --remote --merge
```

## Commandes utiles

```bash
docker compose ps                  # état des services
docker compose logs -f backend     # journaux d'un service
docker compose up -d --build       # reconstruire après une modification
docker compose down                # arrêter (les données restent)
docker compose down -v             # arrêter et supprimer base et images envoyées
```
