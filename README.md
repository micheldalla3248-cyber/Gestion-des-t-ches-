# Gestion des Tâches d'Équipe

Une application Node.js/Express pour gérer les tâches d'une équipe, avec authentification JWT, gestion des utilisateurs et des tâches.

## Fonctionnalités
- Inscription et connexion des utilisateurs
- Création, modification, suppression de tâches
- Attribution de tâches aux membres de l'équipe
- Sécurisation des routes via JWT

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/MichelDalla/gestion-taches-equipe.git
cd gestion-taches-equipe

# Installer les dépendances
npm install
```

## Configuration

Créer un fichier `.env` à la racine avec :
```
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
```

## Démarrage

```bash
npm start
```

## Structure du projet
```
src/
  config/         # Configuration de la base de données
  controllers/    # Logique métier (auth, tâches)
  middlewares/    # Middlewares (authentification)
  models/         # Modèles Mongoose (User, Task)
  routes/         # Définition des routes API
server.js         # Point d'entrée principal
```

## Endpoints principaux

### Authentification
- `POST /api/auth/register` : Inscription
- `POST /api/auth/login` : Connexion

### Tâches
- `GET /api/tasks` : Liste des tâches
- `POST /api/tasks` : Créer une tâche
- `PUT /api/tasks/:id` : Modifier une tâche
- `DELETE /api/tasks/:id` : Supprimer une tâche

## Exemple d'utilisation

### Inscription d'un utilisateur
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com", "password": "motdepasse"}'
```

### Connexion d'un utilisateur
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "alice@example.com", "password": "motdepasse"}'
```

### Création d'une tâche (token requis)
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <votre_token>" \
  -d '{"title": "Nouvelle tâche", "description": "Description de la tâche"}'
```

### Récupérer la liste des tâches (token requis)
```bash
curl -X GET http://localhost:3000/api/tasks \
  -H "Authorization: Bearer <votre_token>"
```