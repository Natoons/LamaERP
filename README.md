# 🚀 LamaERP - Système de Gestion des Interventions de Maintenance

**LamaERP** est une solution ERP complète dédiée à la gestion des interventions de maintenance, permettant aux secrétariats, techniciens, clients et responsables de magasins de collaborer efficacement.

## 🎯 Fonctionnalités Principales

- **Gestion des utilisateurs et rôles** (Admin, Secrétariat, Responsable Magasin, Client, Technicien)
- **Planification et suivi des interventions** de maintenance
- **Génération automatique** de devis, rapports et factures
- **Portail client** pour suivi des travaux
- **Tableau de bord** et reporting avancé
- **Communication interne** entre équipes
- **Signature électronique** des documents

## 🏗️ Architecture Technique

### Frontend
- **Next.js 15.5.2** avec TypeScript
- **Tailwind CSS** + **shadcn/ui** pour l'interface
- **Thème personnalisé** : palette maroon (#9A3434), light-gray (#F8F8F8), content (#1c1c1c)
- **Responsive design** pour mobile/tablette

### Backend
- **Node.js 22.18.0** avec TypeScript
- **Express.js** pour l'API REST
- **MongoDB** avec Mongoose
- **JWT** pour l'authentification
- **bcrypt** pour le chiffrement des mots de passe

## 🚀 Installation et Démarrage

### Prérequis
- Node.js v22.18.0 (utilisez `nvm use` pour activer la version)
- MongoDB installé et en cours d'exécution

### 1. Cloner le projet
```bash
git clone <repository-url>
cd LamaERP
nvm use  # Active Node.js 22.18.0
```

### 2. Backend
```bash
cd backend
npm install
cp .env.example .env
# Modifiez .env avec vos paramètres
npm run dev
```

### 3. Frontend
```bash
cd frontend
npm install
cp .env.example .env
# Modifiez .env avec vos paramètres
npm run dev
```

## 📁 Structure du Projet

```
LamaERP/
├── .nvmrc                    # Version Node.js (22.18.0)
├── .gitignore               # Fichiers à ignorer
├── README.md                # Ce fichier
├── backend/                 # API Backend
│   ├── src/
│   │   ├── config/         # Configuration
│   │   ├── models/         # Modèles MongoDB
│   ├── package.json
│   └── tsconfig.json
└── frontend/                # Application Next.js
    ├── src/
    │   ├── app/            # Pages et composants
    │   └── lib/            # Utilitaires
    ├── package.json
    ├── tailwind.config.ts  # Configuration Tailwind
    └── tsconfig.json
```

## 🔧 Scripts Disponibles

### Backend
- `npm run dev` : Démarre le serveur de développement
- `npm run build` : Compile le projet TypeScript
- `npm run start` : Démarre le serveur de production
- `npm run watch` : Compilation en mode watch

### Frontend
- `npm run dev` : Démarre le serveur de développement
- `npm run build` : Compile le projet pour la production
- `npm run start` : Démarre le serveur de production

## 🌐 URLs par Défaut

- **Frontend** : http://localhost:3000
- **Backend API** : http://localhost:3001
- **API Health Check** : http://localhost:3001/health

## 📊 Modèles de Données

- **Users** : Gestion des utilisateurs et rôles
- **Companies** : Magasins et entreprises
- **Services** : Types de travaux
- **Interventions** : Interventions de maintenance
- **Quotes** : Devis
- **Reports** : Rapports d'intervention
- **Notifications** : Système de notifications

## 🔒 Sécurité

- Authentification JWT sécurisée
- Chiffrement des mots de passe avec bcrypt
- Validation des données côté serveur
- CORS configuré
- Variables d'environnement pour les secrets

## 📈 Roadmap

1. **MVP** : Gestion utilisateurs + interventions (1 mois)
2. **Devis & Rapports** : Génération et validation (1 mois)
3. **Dashboard** : Tableau de bord avancé (3 semaines)
4. **Tests & Déploiement** : Finalisation (2 semaines)

## 🤝 Contribution

Ce projet est en développement actif. Les contributions sont les bienvenues !

## 📄 Licence

ISC License

---

**LamaERP** - Simplifiez la gestion de vos interventions de maintenance ! 🛠️✨