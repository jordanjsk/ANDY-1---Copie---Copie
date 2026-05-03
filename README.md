# Takemore - Marketplace E-commerce

## Installation

### Backend (Python)

1. Installer les dépendances:
```bash
cd backend
pip install -r requirements.txt
```

2. Démarrer le serveur:
```bash
python app.py
```

Le serveur démarre sur http://localhost:5000

### Frontend

Ouvrir `index.html` dans un navigateur

## Connexion Admin

- Email: admin@shop.com
- Mot de passe: admin123

## API Endpoints

- GET /api/products - Liste des produits
- POST /api/products - Créer un produit
- PUT /api/products/:id - Modifier un produit
- DELETE /api/products/:id - Supprimer un produit
- GET /api/categories - Liste des catégories
- GET /api/orders - Liste des commandes
- GET /api/stats - Statistiques
- POST /api/login - Authentification
