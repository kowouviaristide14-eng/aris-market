# Aris Market - Plateforme d'E-commerce Django

Une plateforme d'e-commerce moderne construite avec Django, PostgreSQL et intégration PayPal.

## 🚀 Fonctionnalités

- ✅ Authentification utilisateur (inscription/connexion)
- ✅ Catalogue de produits avec catégories
- ✅ Panier d'achat dynamique
- ✅ Système de commandes
- ✅ Intégration PayPal pour les paiements
- ✅ Profil utilisateur
- ✅ Admin Django complet
- ✅ Interface responsive (Bootstrap)

## 📋 Prérequis

- Python 3.8+
- PostgreSQL 12+
- pip (gestionnaire de paquets Python)

## 🔧 Installation

### 1. Cloner le repository
```bash
git clone https://github.com/kowouviaristide14-eng/aris-market.git
cd aris-market
```

### 2. Créer un environnement virtuel
```bash
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Configurer PostgreSQL
```bash
# Créer la base de données
createdb aris_market_db

# Ou avec psql:
psql -U postgres
CREATE DATABASE aris_market_db;
```

### 5. Configurer les variables d'environnement
Créer un fichier `.env` à la racine du projet :
```env
DEBUG=True
SECRET_KEY=your-secret-key-here
DB_NAME=aris_market_db
DB_USER=postgres
DB_PASSWORD=your-db-password
DB_HOST=localhost
DB_PORT=5432

# PayPal Configuration
PAYPAL_CLIENT_ID=your-paypal-client-id
PAYPAL_SECRET=your-paypal-secret
PAYPAL_MODE=sandbox  # Changer en 'live' pour production
```

### 6. Appliquer les migrations
```bash
python manage.py migrate
```

### 7. Créer un superutilisateur
```bash
python manage.py createsuperuser
```

### 8. Lancer le serveur
```bash
python manage.py runserver
```

Accédez à l'application sur : http://127.0.0.1:8000/

## 📁 Structure du projet

```
aris-market/
├── aris_market/          # Configuration du projet
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── shop/                 # Application principale
│   ├── models.py         # Modèles (Produit, Commande, etc.)
│   ├── views.py          # Vues
│   ├── urls.py
│   ├── templates/        # Templates HTML
│   └── static/           # CSS, JavaScript, images
├── accounts/             # Gestion des utilisateurs
│   ├── models.py
│   ├── views.py
│   └── templates/
├── payments/             # Intégration PayPal
│   ├── models.py
│   ├── views.py
│   └── paypal_client.py
├── manage.py
├── requirements.txt
└── README.md
```

## 🛠️ Commandes utiles

```bash
# Créer un nouveau app Django
python manage.py startapp app_name

# Faire des migrations
python manage.py makemigrations
python manage.py migrate

# Accéder à l'admin Django
# http://127.0.0.1:8000/admin/

# Lancer les tests
python manage.py test
```

## 🔑 Intégration PayPal

### Configuration du Sandbox PayPal

1. Créer un compte sur [PayPal Developer](https://developer.paypal.com)
2. Aller à **Dashboard > Apps & Credentials**
3. Copier **Client ID** et **Secret**
4. Ajouter à votre `.env`

### Tester les paiements

- Mode Sandbox : Utiliser les comptes de test PayPal
- Mode Live : Remplacer `PAYPAL_MODE=live` et utiliser vrai Client ID/Secret

## 📚 Documentation

- [Django Documentation](https://docs.djangoproject.com/)
- [PayPal Developer Docs](https://developer.paypal.com/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## 🤝 Contribution

Les contributions sont bienvenues ! N'hésitez pas à ouvrir des issues ou des pull requests.

## 📄 Licence

Ce projet est sous licence MIT.

---

**Développé avec ❤️ par Aris Market Team**
