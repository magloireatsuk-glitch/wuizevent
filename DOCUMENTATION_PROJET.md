# 📘 Documentation Complète & Guide de Reprise — **Wuiz Event**

Ce document constitue le guide technique et fonctionnel de référence destiné à l'équipe reprenant le développement, le déploiement et l'exploitation de la plateforme **Wuiz Event**.

---

## 1. Vue d'Ensemble du Projet

**Wuiz Event** est une plateforme SaaS événementielle tout-en-un permettant aux organisateurs d'événements (festivals, conférences, galas, marathons, marques) de créer des **cadres photo personnalisés** (« J'y serai ! ») et aux participants de générer et partager leurs posters photo en haute définition à partir d'un simple **code événement à 6 caractères** (ex. `TECH26`) ou d'un **QR Code**.

### Objectifs Métier
1. **Visibilité Virale** : Transformer chaque participant en ambassadeur via le partage sur les réseaux sociaux.
2. **Collecte de Leads RGPD** : Capturer les coordonnées des participants (nom, email, téléphone, opt-in) avant le téléchargement du poster.
3. **Monétisation B2B & Quotas** : Gérer des abonnements par paliers (`starter`, `pro`, `enterprise`) et des commandes logistiques de cadres physiques imprimés (Europe & USA).
4. **Écosystème Multi-Canaux** :
   - **Web** : Landing page B2B, Portail Organisateur, Studios de création graphique et Console Super Admin.
   - **Mobile Natif (à venir)** : API REST prête à être consommée par une application **Android native** (un guide d'intégration Kotlin/Retrofit est déjà fourni dans `api/README.md`).

---

## 2. Stack Technique

### Frontend Web
- **Framework** : React 19 + TypeScript (`~5.8.2`)
- **Build & Dev Tooling** : Vite 6 (`@vitejs/plugin-react`)
- **Styling** : Tailwind CSS v4 (`@tailwindcss/vite`)
- **Icônes & Effets** : `lucide-react`, `canvas-confetti`, `motion`
- **QR Codes** : `qrcode`, `qrcode.react`, `jsqr` (lecture/génération QR côté client)
- **Moteur Graphique** : API HTML5 Canvas native (`src/lib/frameGenerator.ts`, `src/lib/visualFrameCanvas.ts`, `src/components/CanvasEditor.tsx`)

### Backend & API REST
- **Runtime** : Node.js (`>= 18`) + Express 4 (`express`, `cors`, `dotenv`)
- **Exécution TypeScript** : `tsx` (développement) & `esbuild` / `tsc` (production)
- **Intelligence Artificielle** : `@google/genai` (Google Gemini pour la suggestion de slogans de badges côté serveur)
- **Déploiement** : Prêt pour serveur Node.js continu (`server.ts`) et **Vercel Serverless Functions** (`vercel.json` + `api/index.ts`)

### Base de Données (Hybride / Optionnelle)
- **Mode Local / Mémoire** : Stores en mémoire côté serveur (`server.ts`, `api/index.ts`) + persistance navigateur (`localStorage`) pour le mode démo/offline.
- **Mode Production** : Schéma complet PostgreSQL / **Supabase** prêt à l'emploi avec politiques **Row Level Security (RLS)** dans `src/lib/schema.sql` et client dans `src/lib/supabase.ts`.

---

## 3. Arborescence du Dépôt

```text
.
├── .env.example                 # Modèle des variables d'environnement (API, Gemini, Supabase)
├── index.html                   # Point d'entrée HTML & chargement des polices Google Fonts (Canvas)
├── metadata.json                # Métadonnées de l'application (nom, permissions caméra, capacités)
├── package.json                 # Dépendances et scripts principaux (racine full-stack)
├── server.ts                    # Serveur Express principal + Middleware Vite (dev) / Static (prod)
├── tsconfig.json                # Configuration TypeScript frontend/serveur (exclut api/ et web/)
├── vercel.json                  # Règles de routage Vercel (/api/* -> api/index.ts, /* -> index.html)
├── vite.config.ts               # Configuration Vite + Tailwind
│
├── api/                         # Dossier autonome pour l'API REST & Vercel Serverless
│   ├── README.md                # Documentation de démarrage API & exemples Kotlin Retrofit (Android)
│   ├── package.json             # Dépendances dédiées à l'API autonome
│   ├── tsconfig.json            # Config TypeScript NodeNext pour api/src/
│   ├── index.ts                 # Point d'entrée Serverless Vercel (avec JWT, x-api-key, Rate Limiter)
│   ├── health.ts                # Endpoint /api/health dédié Vercel
│   └── src/
│       ├── server.ts            # Serveur Express autonome (port 4000 par défaut)
│       └── models/types.ts      # Types métier API
│
├── web/                         # Dossier dédié au packaging indépendant de la version Web
│   ├── README.md                # Présentation des modules Web
│   └── package.json             # Dépendances frontend isolées
│
└── src/                         # Code source de l'application React
    ├── main.tsx                 # Montage React
    ├── App.tsx                  # Routeur d'interfaces (B2B, Organisateur, Participant, Super Admin)
    ├── types.ts                 # Interfaces TypeScript partagées
    ├── index.css                # Import Tailwind CSS
    ├── data/
    │   ├── sampleEvents.ts      # 4 événements de démonstration (TECH26, FEST26, GALA26, RUN2026)
    │   ├── presetTemplates.ts   # Bibliothèque de templates de cadres prédéfinis
    │   └── visualEditorPresets.ts # Presets de calques pour le studio Drag & Drop
    ├── lib/
    │   ├── api.ts               # Client HTTP frontend (en-têtes x-api-key, JWT Bearer, fallbacks)
    │   ├── auth.ts              # Gestion sessions, comptes démo, quotas, leads, commandes
    │   ├── supabase.ts          # Connecteur Supabase + fallback localStorage
    │   ├── schema.sql           # Schéma SQL PostgreSQL / Supabase complet + RLS
    │   ├── frameGenerator.ts    # Moteur de rendu Canvas PNG haute définition (20 styles)
    │   ├── visualFrameCanvas.ts # Moteur de rendu pour l'éditeur visuel par calques
    │   └── userTemplates.ts     # Sauvegarde/duplication des templates personnalisés de l'organisateur
    └── components/
        ├── Navbar.tsx           # Barre de navigation adaptative selon l'interface active
        ├── B2BLandingPage.tsx   # Page vitrine B2B, simulateur ROI et formulaire d'inscription
        ├── OrganizerWebPortal.tsx # Dashboard Organisateur complet (Events, Studio, Leads, Print)
        ├── AdminDashboardView.tsx # Vue statistiques & administration intégrée
        ├── SuperAdminVault.tsx  # Console Super Administrateur isolée
        ├── ParticipantMobileApp.tsx # Parcours participant web (saisie code, scan QR, galerie)
        ├── CanvasEditor.tsx     # Éditeur photo participant (zoom, pan, rotation, filtres, export)
        ├── CameraModal.tsx      # Capture photo webcam / mobile via getUserMedia
        ├── FrameStudioModal.tsx # Studio de création rapide de cadre PNG
        ├── TemplateLibraryModal.tsx # Galerie de modèles prêts à l'emploi
        ├── TemplateCustomizerModal.tsx # Personnalisation détaillée d'un modèle
        ├── VisualDragDropStudioModal.tsx # Studio avancé Drag & Drop multi-calques
        ├── PhysicalPrintPartnersModal.tsx # Commande de cadres physiques (Europe / USA)
        ├── SupabaseConfigModal.tsx # Assistant d'affichage du schéma SQL & config Supabase
        └── ApiExplorerModal.tsx # Testeur REST interactif intégré (cURL, latence, headers)
```

---

## 4. Installation et Démarrage Rapide

### Prérequis
- **Node.js** `>= 18.0.0` (recommandé : Node 20 LTS)
- **npm** (ou bun)

### 1. Lancer l'application complète (Frontend + API sur le port 3000)
À la racine du projet :
```bash
npm install
npm run dev
```
- L'application Web et l'API `/api/*` sont accessibles sur `http://localhost:3000`.
- En mode développement, `server.ts` monte Vite en mode middleware (`middlewareMode: true`).

### 2. Scripts disponibles (racine `package.json`)
| Commande | Action |
| :--- | :--- |
| `npm run dev` | Démarre `server.ts` via `tsx` sur le port `3000` (Frontend + API) |
| `npm run build` | Compile le frontend (`vite build` dans `dist/`) et bundle le serveur (`esbuild` -> `dist/server.cjs`) |
| `npm run start` | Exécute le build de production (`node dist/server.cjs`) |
| `npm run lint` | Vérifie le typage TypeScript (`tsc --noEmit`) |

### 3. Lancer l'API autonome séparément (optionnel)
Si l'équipe souhaite exécuter le backend `/api` indépendamment du frontend (port `4000`) :
```bash
cd api
npm install
npm run dev
```

---

## 5. Variables d'Environnement

Copiez `.env.example` vers `.env` (ou configurez-les dans Vercel / votre hébergeur) :

```env
# Clé API Google Gemini (exécutée uniquement côté serveur)
GEMINI_API_KEY="VOTRE_CLE_GEMINI"

# URL publique de l'application
APP_URL="https://votre-domaine.com"

# Identifiants Supabase (Optionnel — sans ces variables, l'app utilise le mode fallback localStorage/mémoire)
VITE_SUPABASE_URL="https://xxxx.supabase.co"
VITE_SUPABASE_ANON_KEY="votre_cle_anon_supabase"

# Page par défaut ('mobile' | 'b2b' | 'landing' | 'organizer')
VITE_DEFAULT_PAGE="mobile"

# Sécurité API Shield
WUIZ_API_KEY="wz_live_app_secret_8492026_xyz"
JWT_SECRET="wuiz_jwt_super_secret_signing_key_2026"
ENFORCE_STRICT_API_KEY="false"
```

> **Important Sécurité** : En production, changez impérativement `WUIZ_API_KEY` et `JWT_SECRET`, et passez `ENFORCE_STRICT_API_KEY="true"` pour rejeter toute requête cliente ne fournissant pas d'en-tête `x-api-key` valide.

---

## 6. Guide Fonctionnel des Interfaces

L'accès aux différentes vues est orchestré par `src/App.tsx` (via l'état `activeInterface` et les paramètres d'URL) :

### A. Landing Page B2B (`landing_b2b`) — *Vue par défaut*
- Vitrine commerciale présentant l'offre Wuiz Event.
- **Simulateur interactif** : Estimation de la portée virale et des leads selon le nombre de participants et le secteur (`event`, `enterprise`, `creator`, `artist`, `agency`).
- **Formulaire de candidature B2B** : Envoie une demande d'ouverture de compte organisateur (`OrganizerApplication`).

### B. Portail Organisateur Web (`organizer_web`)
Accessible via le bouton **"Espace Organisateur"** ou `?interface=organizer`.
- **Comptes de démonstration pré-chargés** (`src/lib/auth.ts` & `server.ts`) :
  - `organizer@techsummit.com` (Plan Enterprise, quota 100 000)
  - `contact@etoiles-festival.fr` (Plan Pro, quota 25 000)
  - `admin@wuizevent.com` / `admin@jyserai.com` (Super Admin)
- **Fonctionnalités** :
  - Création / modification / suppression d'événements (génération automatique d'un code à 6 caractères + QR Code d'accès direct `?code=TECH26`).
  - Option événement **privé** (`is_private: true`) et activation de la **capture de leads** (`require_lead_capture: true`).
  - **Studios Graphiques** : Bibliothèque de 20+ templates (`TemplateLibraryModal`), générateur paramétrable (`FrameStudioModal`), éditeur visuel Drag & Drop (`VisualDragDropStudioModal`), et génération de slogans IA.
  - **Onglet Leads CRM** : Visualisation et export CSV des contacts collectés.
  - **Onglet Impression Physique** : Commande de cadres photobooth rigides auprès des partenaires (Europe / USA).
  - **Explorateur API (`ApiExplorerModal`)** : Interface intégrée pour tester les endpoints et copier les requêtes `cURL`.

### C. Super Admin Vault (`super_admin`)
Interface secrète isolée, accessible uniquement via les paramètres d'URL :
- `?route=admin-vault` ou `?vault=secret_admin` ou `?admin=master`
- **Identifiants de test** (`src/components/SuperAdminVault.tsx`) :
  - Email : `admin@jyserai.com`, `alexandre.roy@jyserai.com` ou `magloireatsuk@gmail.com`
  - Passcode : `admin2026` ou `vault_master_key` (ou 6+ caractères en mode démo — **à remplacer par une vraie auth serveur avant mise en production commerciale**).
- Permet d'approuver/rejeter les candidatures B2B, ajuster les quotas, superviser tous les événements et leads de la plateforme.

### D. Interface Participant (`participant_mobile`)
Accessible via `?code=TECH26` ou `?interface=mobile` (conçue pour le web mobile, et destinée à être portée en **Android natif**).
- Saisie du code événement ou scan QR Code (`jsqr`).
- Chargement du cadre PNG transparent (`frame_url`) et superposition sur la photo du participant (`CanvasEditor`) : zoom, translation, rotation, filtres (luminosité, contraste, saturation, sépia, N&B).
- Capture optionnelle du lead RGPD + export HD + partage social.

---

## 7. Modèles de Données & Base de Données

### Entités principales (`src/types.ts`)
- **`EventItem`** : `id`, `organizer_id`, `title`, `description`, `date`, `location`, `code` (6 chars), `frame_url`, `theme_color`, `frame_config`, `require_lead_capture`, `is_private`, `created_at`.
- **`OrganizerAccount`** : `id`, `email`, `name`, `organization`, `role` (`admin` | `organizer`), `status` (`active` | `pending` | `rejected`), `plan` (`starter` | `pro` | `enterprise`), `download_quota`, `used_downloads`, `physical_print_partner_enabled`.
- **`OrganizerApplication`** : Demandes B2B en attente de validation admin.
- **`ParticipantLead`** : `id`, `event_id`, `event_code`, `event_title`, `name`, `email`, `phone`, `opt_in`, `created_at`.
- **`PhysicalPrintOrder`** : Commandes de cadres photobooth physiques (`europe` | `usa`, statut logistique).

### Schéma SQL Supabase (`src/lib/schema.sql`)
Le fichier `src/lib/schema.sql` définit 6 tables relationnelles prêtes pour PostgreSQL/Supabase avec index et politiques **RLS** :
1. `organizer_accounts`
2. `organizer_applications`
3. `events`
4. `participant_leads`
5. `physical_print_orders`
6. `downloads`

---

## 8. Spécification de l'API REST & Sécurité

L'API est implémentée à deux endroits qu'il faudra garder synchronisés (ou unifier) :
- `server.ts` (serveur local / Node.js)
- `api/index.ts` (fonction Serverless Vercel, incluant un `rateLimiter` à 150 req/min par IP)

### Mécanismes d'Authentification
1. **Clé Client (`x-api-key`)** : À envoyer par les clients Web et Android dans le header `x-api-key` (ou query `?api_key=`).
2. **JWT Bearer (`Authorization: Bearer <token>`)** : Généré par `POST /api/organizers/login` (signature `HMAC-SHA256`, validité 7 jours) pour protéger les écritures et l'accès aux leads.
3. **Note sur `apiKeyProtection`** : Tant que `ENFORCE_STRICT_API_KEY` n'est pas à `'true'`, les routes publiques fonctionnent en mode permissif pour faciliter les tests navigateur.

### Tableau des Endpoints (`server.ts` & `api/index.ts`)

| Méthode | Endpoint | Auth Requise | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Ouvert | Statut du serveur, état sécurité et métriques |
| `GET` | `/api/events` | API Key | Liste des événements (`?search=`, `?is_private=false`, `?organizer_id=`) |
| `GET` | `/api/events/:codeOrId` | API Key | Récupère un événement et son cadre (`frame_url`) par code (ex. `TECH26`) ou ID |
| `POST` | `/api/events` | Bearer (Organizer/Admin) | Crée un nouvel événement avec génération de code unique |
| `PUT` | `/api/events/:id` | Bearer (Organizer/Admin) | *(dispo dans `api/index.ts`)* Met à jour un événement |
| `DELETE` | `/api/events/:id` | Bearer (Organizer/Admin) | Supprime un événement |
| `POST` | `/api/events/:id/generate` | API Key | Incrémente le compteur de générations et enregistre le lead `participant` si fourni |
| `POST` | `/api/events/:id/download-stat` | API Key | Enregistre une statistique de téléchargement brute |
| `GET` | `/api/events/:id/stats` | API Key | *(dispo dans `api/index.ts`)* Retourne total téléchargements et leads d'un événement |
| `POST` | `/api/participants/lead` | API Key | Enregistre un contact participant (`email` ou `phone` requis) |
| `GET` | `/api/participants/leads` | Bearer (Organizer/Admin) | Liste/exporte les leads (filtrés sur les événements de l'organisateur) |
| `POST` | `/api/organizers/login` | Ouvert | Authentifie par email et retourne un JWT `token` + `user` |
| `POST` | `/api/organizers/apply` | Ouvert | Soumet une candidature organisateur B2B |
| `GET` | `/api/organizers/applications` | Bearer (Admin) | Liste les candidatures B2B en attente |
| `GET` | `/api/organizers/accounts` | Bearer (Admin) | Liste tous les comptes organisateurs |
| `GET` | `/api/stats/overview` | API Key | Vue globale des métriques de la plateforme |
| `POST` | `/api/ai/frame-slogan` | API Key | Génère 4 slogans courts via Google Gemini (`gemini-2.5-flash`) avec fallback local |

### Intégration Android Native
- **URL Base Dev (Émulateur AVD)** : `http://10.0.2.2:3000/api`
- **URL Base Production (Vercel)** : `https://jserai.vercel.app/api`
- **Header obligatoire** : `x-api-key: <WUIZ_API_KEY>`
- **Flux mobile type** :
  1. `GET /api/events/{code}` -> récupérer `title`, `frame_url`, `theme_color`, `require_lead_capture`.
  2. Superposer le PNG transparent `frame_url` sur la photo utilisateur (Canvas Android / Bitmap).
  3. Si `require_lead_capture == true`, afficher le formulaire puis appeler `POST /api/events/{id}/generate` avec l'objet `participant`.

---

## 9. Déploiement (Vercel)

Le fichier `vercel.json` assure le routage :
```json
{
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api/index.ts" },
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```
- **Commande de build** : `npm run build`
- **Output directory** : `dist`
- **Attention** : Veillez à ce que `@google/genai` reste sur `^2.4.0` dans `package.json` et `api/package.json` pour éviter les erreurs `ETARGET` lors de `npm install` sur Vercel.

---

## 10. Checklist & Chantiers Prioritaires pour la Nouvelle Équipe

Voici les points techniques importants à traiter pour passer d'un MVP/prototype fonctionnel à une production commerciale à grande échelle :

1. **Persistance Réelle Backend (Critique)** :
   - Actuellement, `server.ts` et `api/index.ts` utilisent des tableaux **en mémoire** (`eventsStore`, `accountsStore`, `leadsStore`, etc.) qui sont réinitialisés à chaque redémarrage ou *cold start* Serverless sur Vercel.
   - **Action** : Connecter les routes de `api/index.ts` et `server.ts` à **Supabase / PostgreSQL** (via `src/lib/schema.sql`) ou à **Firebase / MongoDB**, et stocker les cadres PNG dans un bucket (Supabase Storage, S3 ou Cloudinary) plutôt qu'en Data URL Base64.
2. **Authentification Sécurisée par Mot de Passe** :
   - Actuellement, `POST /api/organizers/login` authentifie uniquement sur l'email (pour la démo) et `SuperAdminVault.tsx` vérifie un passcode côté client.
   - **Action** : Migrer vers Supabase Auth (ou ajouter un hachage `bcrypt`/`argon2` côté serveur) et déplacer toute la validation Admin côté backend.
3. **Unification des serveurs API** :
   - `server.ts`, `api/index.ts` et `api/src/server.ts` dupliquent actuellement les routes Express.
   - **Action** : Factoriser le routeur Express dans un module partagé importé à la fois par `server.ts` et `api/index.ts`.
4. **Activation du Mode Strict** :
   - Définir `ENFORCE_STRICT_API_KEY="true"`, générer des secrets robustes pour `WUIZ_API_KEY` et `JWT_SECRET` dans les variables d'environnement de production, et restreindre les origines CORS (`origin`).
5. **Développement de l'Application Android Native** :
   - S'appuyer sur `api/README.md` et la section 8 de ce document pour implémenter le client Android (Retrofit / OkHttp / Canvas Bitmap) connecté à l'API déployée.
6. **Optimisation Bundle Frontend** :
   - Vite signale un chunk JS > 500 ko lors du build (`dist/assets/index-*.js`). Utiliser `React.lazy()` sur les modales lourdes (`VisualDragDropStudioModal`, `SuperAdminVault`, `ApiExplorerModal`) ou `build.rollupOptions.output.manualChunks` dans `vite.config.ts`.
