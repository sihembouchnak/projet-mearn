# Rapport d'inventaire detaille du projet BudgetTracker

## 1. Objet du rapport

Ce document decrit l'organisation et le role de chaque fichier maintenu dans le projet BudgetTracker MERN. Le projet est une application de gestion des revenus et des depenses, construite avec React, Express, Mongoose et MongoDB.

L'inventaire couvre les fichiers applicatifs, les configurations et les rapports presents a la racine. Il ne detaille pas chaque fichier interne de `node_modules`, qui contient les dependances installees, ni chaque fichier genere dans `frontend/dist`. Le dossier `.git` contient les metadonnees de Git et n'est pas du code applicatif.

Le contenu prive de `.env` n'est pas reproduit dans ce rapport. Ce fichier peut contenir des identifiants de base de donnees et une cle de session.

## 2. Vue d'ensemble de l'arborescence

```text
projet-mearn/
|-- .env
|-- .gitignore
|-- package.json
|-- package-lock.json
|-- README.md
|-- RAPPORT.pdf
|-- Rapport_Mini_Projet_MongoDB_BudgetTracker_Sihem_Bouchnak.docx
|-- RAPPORT_STRUCTURE_PROJET.md
|-- frontend/
|   |-- index.html
|   |-- package.json
|   |-- vite.config.js
|   `-- src/
|       |-- App.jsx
|       |-- main.jsx
|       |-- styles.css
|       |-- components/
|       |-- contexts/
|       |-- pages/
|       `-- services/
|-- backend/
|   |-- index.js
|   |-- package.json
|   |-- seed.js
|   |-- auth/
|   |-- config/
|   |-- models/
|   |-- routes/
|   `-- scripts/
|-- scripts/
|   `-- generate-report.js
|-- node_modules/               (dependances installees)
|-- frontend/dist/              (fichiers generes par le build)
`-- .git/                       (metadonnees Git)
```

## 3. Fichiers a la racine

| Fichier ou dossier | Role |
|---|---|
| `.env` | Configuration locale du serveur, notamment la connexion MongoDB et les variables de session. Il est ignore par Git et ne doit pas etre partage avec ses valeurs privees. |
| `.gitignore` | Exclut de Git les dependances installees, les fichiers `.env`, les sorties de build et certains fichiers temporaires. |
| `package.json` | Definit les workspaces `backend` et `frontend`, les commandes globales `dev`, `build`, `seed` et `report`, ainsi que les outils utilises a la racine. |
| `package-lock.json` | Fige les versions resolues des dependances npm pour rendre les installations reproductibles. |
| `README.md` | Explique l'installation, la configuration MongoDB, le lancement, les collections, les routes API et les fonctions principales. |
| `RAPPORT.pdf` | Rapport PDF deja present dans le projet. Le script `npm run report` le genere a partir de `scripts/generate-report.js`. |
| `Rapport_Mini_Projet_MongoDB_BudgetTracker_Sihem_Bouchnak.docx` | Document Word du mini-projet deja present a la racine. |
| `RAPPORT_STRUCTURE_PROJET.md` | Le present inventaire detaille des dossiers et fichiers du projet. |
| `node_modules/` | Dependances JavaScript installees par npm. Ce dossier est genere et n'est pas du code source du projet. |
| `frontend/dist/` | Version compilee du frontend produite par Vite lors d'un build. Les fichiers peuvent changer automatiquement et ne sont pas les sources a modifier. |
| `.git/` | Donnees internes utilisees par Git pour l'historique et la gestion du depot. |

## 4. Frontend : dossier `frontend/`

Le frontend est une application React construite avec Vite. Il affiche l'interface, gere les formulaires et communique avec l'API du serveur.

### Configuration et entree

| Fichier | Role |
|---|---|
| `frontend/index.html` | Document HTML de depart de Vite. Il contient le point de montage React et les metadonnees de la page. |
| `frontend/package.json` | Declare React, React Router, Axios, Recharts et Vite, ainsi que les commandes `dev`, `build` et `preview`. |
| `frontend/vite.config.js` | Active le plugin React et redirige les requetes `/api` du serveur Vite vers le backend local sur le port 5000. |
| `frontend/src/main.jsx` | Point d'entree JavaScript du frontend. Il importe le style global et monte React, le routeur et le fournisseur d'authentification. |
| `frontend/src/App.jsx` | Definit les routes de l'application, les pages, les pages protegees et le chargement differe des pages Statistiques et Administration. |
| `frontend/src/styles.css` | Contient les styles de l'interface : navigation, tableaux, formulaires, fenetres modales, statistiques, administration et adaptations mobiles. |

### Composants : `frontend/src/components/`

| Fichier | Role |
|---|---|
| `FilterBar.jsx` | Affiche la recherche de transactions et les filtres par type et categorie. |
| `Navbar.jsx` | Affiche la navigation, le profil, les liens d'administration selon le role et l'action de deconnexion. |
| `ProtectedRoute.jsx` | Bloque l'acces aux pages sans session valide et reserve les pages d'administration au role admin. |
| `TransactionModal.jsx` | Affiche le detail d'une transaction, son montant, sa categorie, ses tags et ses articles imbriques. |

### Contexte et acces API

| Fichier | Role |
|---|---|
| `frontend/src/contexts/AuthContext.jsx` | Partage l'etat de session dans React et expose les actions d'inscription, connexion, deconnexion et rechargement de session. |
| `frontend/src/services/api.js` | Configure Axios et regroupe les appels HTTP pour l'authentification, les transactions, les categories, les statistiques et l'administration. Il fournit aussi les fonctions de formatage des erreurs, montants et dates. |

### Pages : `frontend/src/pages/`

| Fichier | Role |
|---|---|
| `AddTransactionPage.jsx` | Formulaire de creation et de modification d'une transaction. Il permet d'ajouter des articles avec quantite et prix unitaire, et calcule le montant correspondant. |
| `AdminPage.jsx` | Espace d'administration : indicateurs globaux, validation des comptes, consultation et gestion des transactions, creation et gestion des categories. |
| `AuthPage.jsx` | Formulaires d'inscription et de connexion, avec messages d'erreur et confirmation de demande d'inscription. |
| `StatsPage.jsx` | Tableau de bord des revenus, depenses, solde, depenses par categorie et evolution mensuelle. |
| `TransactionsPage.jsx` | Liste paginee des transactions, recherche, filtres, affichage des details, edition et suppression. |

## 5. Backend : dossier `backend/`

Le backend est une API REST Node.js et Express. Mongoose definit les documents MongoDB et les routes verifient les donnees et les droits d'acces.

### Serveur et donnees de demonstration

| Fichier | Role |
|---|---|
| `backend/index.js` | Cree l'application Express, configure les middlewares, les routes et le controle de sante, se connecte a MongoDB et initialise les modeles et leurs index. |
| `backend/package.json` | Declare les dependances du backend et les commandes de developpement, de demarrage, de peuplement MongoDB et de promotion d'un compte administrateur. |
| `backend/seed.js` | Prepare des categories, des budgets et des transactions de demonstration dans MongoDB. Les transactions creees par ce script sont marquees pour permettre leur remplacement lors d'une nouvelle execution du seed. |

### Authentification et configuration

| Fichier | Role |
|---|---|
| `backend/auth/session.js` | Cree et verifie les sessions JWT, gere le cookie HTTP-only, verifie le statut du compte et applique le controle du role administrateur. |
| `backend/config/env.js` | Charge le fichier `.env` situe a la racine du depot. |

### Modeles MongoDB : `backend/models/`

| Fichier | Role |
|---|---|
| `Budget.js` | Definit les budgets mensuels par utilisateur et categorie, avec un index unique pour eviter deux allocations identiques sur la meme periode. |
| `Category.js` | Definit les categories, leur description et leur plafond mensuel. |
| `Transaction.js` | Definit les transactions financieres dans la collection MongoDB `budget`, leurs champs, leurs articles imbriques et leurs index de recherche et de tri. |
| `User.js` | Definit les comptes, les roles et statuts, la devise et les informations d'inscription. Le mot de passe hache est exclu des reponses JSON. |

### Routes API : `backend/routes/`

| Fichier | Role |
|---|---|
| `api.js` | Routes client pour lister, rechercher, lire, creer, modifier et supprimer des transactions, lister les categories et calculer les statistiques par categorie et par mois. |
| `auth.js` | Routes d'inscription, de connexion, de deconnexion et de consultation du compte courant. |
| `admin.js` | Routes reservees a l'administration : indicateurs, gestion du statut des comptes, transactions globales et gestion des categories. |

### Scripts backend : `backend/scripts/`

| Fichier | Role |
|---|---|
| `promote-admin.js` | Commande locale qui attribue le role administrateur a un compte existant, approuve ce compte et invalide ses sessions actives. |

## 6. Scripts generaux : dossier `scripts/`

| Fichier | Role |
|---|---|
| `scripts/generate-report.js` | Genere le rapport academique `RAPPORT.pdf` avec PDFKit. Il assemble le contenu en pages, ajoute les pieds de page et numerote les pages. |

## 7. Organisation des donnees MongoDB

La configuration du projet utilise normalement la base `MEARN`. Les modeles Mongoose correspondent aux collections suivantes :

| Collection | Contenu principal |
|---|---|
| `budget` | Transactions : titre, type (revenu ou depense), montant, date, moyen de paiement, tags, references vers utilisateur et categorie, et tableau `details_articles`. |
| `users` | Comptes utilisateur, adresse e-mail, role, statut, devise et empreinte du mot de passe. |
| `categories` | Categories de transaction et plafond mensuel. |
| `budgets` | Montant alloue par utilisateur, categorie, mois et annee. |

Les articles d'une transaction sont des sous-documents, car ils sont consultes et conserves avec cette operation. Les utilisateurs et les categories sont references pour eviter de recopier leurs donnees dans chaque transaction.

## 8. Parcours principal d'une requete

1. L'utilisateur interagit avec une page React dans `frontend/src/pages/`.
2. La page appelle une fonction definie dans `frontend/src/services/api.js`.
3. Axios envoie la requete HTTP a l'API Express. En developpement, Vite transmet `/api` au backend local.
4. Le serveur applique les controles de session et de role, puis traite la route correspondante dans `backend/routes/`.
5. La route utilise un modele de `backend/models/` pour lire ou modifier MongoDB.
6. La reponse JSON retourne au frontend, qui affiche le resultat ou un message d'erreur.

## 9. Installation et execution

Depuis la racine du projet :

```bash
npm install
npm run seed
npm run dev
```

Le script `seed` prepare les donnees de demonstration. La commande `dev` lance le backend et le frontend. Le README contient les prerequis, les parametres MongoDB a configurer et les details necessaires au lancement.

Pour compiler uniquement le frontend :

```bash
npm run build
```

Pour regenerer le rapport PDF academique existant :

```bash
npm run report
```

Cette derniere commande ecrit dans `RAPPORT.pdf`. Le present rapport d'inventaire est un fichier Markdown distinct et n'ecrase pas ce PDF ni le document Word deja presents.
