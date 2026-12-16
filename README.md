# Gestion des étudiants — application MERN

Application web full-stack de gestion des étudiants, construite avec **MongoDB, Express, React et Node.js**.
Elle expose une API REST (CRUD) et un système d'inscription / connexion avec mots de passe hachés.

Projet réalisé dans le cadre du module CMS à l'ESISA (3e année, Ingénierie Logicielle).

## Fonctionnalités

- **CRUD des étudiants** : créer, lister, modifier et supprimer un étudiant (nom, email, âge)
- **Inscription et connexion** des utilisateurs
- **Sécurité des mots de passe** : hachage avec **bcrypt** (12 rounds) ; le mot de passe n'est jamais renvoyé par l'API, même haché
- **Validation des entrées** : champs obligatoires, mot de passe d'au moins 8 caractères, email normalisé et unique
- **Messages d'erreur génériques** à la connexion (« Identifiants incorrects ») pour ne pas révéler si un compte existe
- **Codes HTTP adaptés** : 200, 201, 400, 401, 404, 409, 500
- **Tests de l'API** avec une collection Postman
- **Secrets hors du dépôt** : variables dans `.env` (ignoré par Git), seul `.env.example` est publié

## Technologies

| Partie | Outils |
|---|---|
| Backend | Node.js, Express, Mongoose, bcryptjs, dotenv, CORS |
| Base de données | MongoDB Atlas |
| Frontend | React 18, Vite |
| Tests et outils | Postman, Git, nodemon |

## API

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/test` | Vérifie que l'API répond |
| GET | `/api/etudiants` | Liste des étudiants |
| POST | `/api/etudiants` | Crée un étudiant |
| PUT | `/api/etudiants/:id` | Modifie un étudiant |
| DELETE | `/api/etudiants/:id` | Supprime un étudiant |
| POST | `/api/auth/register` | Inscription (mot de passe haché) |
| POST | `/api/auth/login` | Connexion |

## Structure

```
backend/
  models/Etudiant.js      schéma Mongoose des étudiants
  models/Utilisateur.js   schéma des utilisateurs (hash du mot de passe)
  server.js               serveur Express, routes et connexion MongoDB
  .env.example            modèle de configuration
frontend/                 interface React (Vite)
postman/                  collection de tests de l'API
```

## Lancer le projet

Prérequis : Node.js (LTS) et une base MongoDB (Atlas ou locale).

```bash
# Backend
cd backend
npm install
cp .env.example .env      # puis renseigner MONGO_URI
npm run dev               # http://localhost:5000

# Frontend (dans un autre terminal)
cd frontend
npm install
npm run dev               # http://localhost:5173
```

Pour tester l'API, importer `postman/gestion-etudiants.postman_collection.json` dans Postman.

## Améliorations prévues

- Limitation du nombre de tentatives de connexion (protection contre le brute force)
- Authentification par JWT et routes protégées
- CORS restreint au domaine du frontend et en-têtes de sécurité (Helmet)

## Auteur

**Ilyas Sahmoudi** — étudiant en Ingénierie Logicielle à l'ESISA (Fès)
[GitHub](https://github.com/ilyas-sahmoudi) · [LinkedIn](https://www.linkedin.com/in/ilyas-sahmoudi-a7574a451)
