# RPG en ligne : API (back-end)

API REST d’un site permettant de créer un compte et de jouer à un RPG 2D au tour par tour dans le navigateur. Projet d’examen du titre professionnel Développeur Web et Web Mobile.

Interface : [rpg-front](https://github.com/Anhedonie-69/rpg-front)

## Fonctionnalités

- Inscription et connexion (JWT)
- Profil et options utilisateur
- 3 emplacements de sauvegarde
- Personnages, combats et dialogues
- Actualités, administrées par le rôle `ROLE_ADMIN`

## Technologies

PHP 8.4, Symfony 8.1, Doctrine ORM, MySQL, LexikJWTAuthenticationBundle, NelmioCorsBundle

## Installation

Prérequis : PHP 8.4, Composer, MySQL, Symfony CLI.

```bash
git clone https://github.com/Anhedonie-69/rpg-back.git
cd rpg-back
composer install
```

Créer un fichier `.env.local` (non versionné) :

```
APP_SECRET=votre_secret
JWT_PASSPHRASE=votre_passphrase
DATABASE_URL="mysql://utilisateur:motdepasse@127.0.0.1:3306/rpg?serverVersion=8.0.32&charset=utf8mb4"
```

Adapter `serverVersion` à votre serveur, puis :

```bash
php bin/console lexik:jwt:generate-keypair
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony server:ca:install
symfony serve
```

L’API répond sur `https://localhost:8000`.

## Principales routes

| Route | Rôle |
|---|---|
| `POST /api/register`, `POST /api/login` | Compte et connexion |
| `/api/profile`, `/api/options` | Préférences |
| `/api/saves` | Sauvegardes |
| `/api/characters`, `/api/battle`, `/api/dialogue` | Jeu |
| `/api/news`, `/api/admin/news` | Actualités |