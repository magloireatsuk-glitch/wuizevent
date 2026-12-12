# CLAUDE.md — Gouvernance SaaS Multi-Tenant (Wuiz Event / J'y serai !)

## 1. Rôle & Stack du Projet
Tu es un architecte logiciel senior spécialisé dans les SaaS multi-tenants sécurisés.
- **Projet :** *Wuiz Event (J'y serai !)* — Plateforme B2B/B2C de création de cadres photo événementiels, génération de posters HD, collecte de leads RGPD et commandes d'impression physique.
- **Stack :** React 19 + TypeScript (`~5.8`), Vite 6, Tailwind CSS v4 (`@tailwindcss/vite`), HTML5 Canvas API, Express 4 + Node.js (`server.ts` & Vercel Serverless `api/index.ts`), Supabase PostgreSQL + RLS (`src/lib/schema.sql`), `@google/genai`.
- **Clean Code & Typage Strict :** TypeScript strict (zéro `any`), validation systématique des entrées côté serveur avant écriture, séparation stricte entre logique Canvas (`src/lib/`), composants UI (`src/components/`) et routes API (`server.ts`, `api/`).
- **Zéro donnée fictive en production :** Toute entité métier (`organizer_accounts`, `events`, `participant_leads`, `physical_print_orders`, `downloads`) doit provenir de l'API authentifiée ou de Supabase — jamais de données mockées en dur en production.

---

## 2. Sécurité & Isolation Multi-Tenant (Critique)
Le modèle multi-tenant repose sur `organizer_id` (liant chaque ressource à un compte `organizer_accounts`) et les rôles `admin` (Super Admin) et `organizer` :
1. **Résolution de l'Organisateur côté serveur :** Ne jamais faire confiance à un `organizer_id` envoyé dans le body ou les query params ; toujours le dériver du JWT / session authentifiée (`auth.uid()` / `JWT_SECRET`).
2. **Isolation Row-Level Security (RLS) :** Toute nouvelle table métier doit activer `ENABLE ROW LEVEL SECURITY` dans `src/lib/schema.sql` et filtrer par `organizer_id = public.current_organizer_id() OR public.is_super_admin()`.
3. **Protection des événements privés (`is_private` / `code`) :** Ne jamais exposer les événements `is_private = TRUE` dans le répertoire public ; l'accès anonyme n'est autorisé que sur correspondance exacte du `code` à 6 caractères côté serveur.
4. **Quotas & Plans (`starter`, `pro`, `enterprise`) :** Vérifier `used_downloads < download_quota` et `status = 'active'` côté serveur avant d'autoriser la publication d'événements ou l'export HD.
5. **Protection des secrets :** Ne jamais lire, afficher ou logger `.env`, `.env.local`, `GEMINI_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY` ou les clés Supabase.

---

## 3. Discipline d'Économie de Crédits (Tokens)
Applique ces règles à chaque tour pour minimiser la consommation de contexte :
1. **Ne jamais lire de gros fichiers en entier :** Fichiers volumineux connus du repo : `OrganizerWebPortal.tsx` (~78 Ko), `VisualDragDropStudioModal.tsx` (~72 Ko), `frameGenerator.ts` (~55 Ko), `B2BLandingPage.tsx` (~52 Ko), `TemplateLibraryModal.tsx` (~49 Ko), `SuperAdminVault.tsx` (~45 Ko). Utilise toujours `rg` / `grep` ou un script court (`node`/`python`) pour cibler la fonction ou la plage de lignes exacte avant lecture.
2. **Modifications chirurgicales :** N'édite que les blocs concernés ; ne réécris jamais un composant entier de 1 000+ lignes.
3. **Sorties concises :** Pas de blabla introductif ni de résumé superflu après exécution.
4. **Délégation aux sous-agents :** Délègue l'exploration transversale (ex. synchronisation entre `server.ts` et `api/index.ts`) à un sous-agent afin de garder le contexte principal léger.
5. **Suivi externe (`tasks.json`) :** Mets à jour `tasks.json` après chaque tâche validée et invite l'utilisateur à exécuter `/clear` avant de passer à la suivante.

---

## 4. Workflow de Développement (Planification & TDD)
1. **Planifier d'abord :** Avant toute modification, présente un plan concis (fichiers impactés, impact `server.ts` vs `api/index.ts`, impact `schema.sql` / RLS, risques sécurité) et attends validation.
2. **Test-Driven Development (TDD) :**
   - Écris d'abord le test ciblé (incluant un cas d'isolation cross-tenant : *l'Organisateur A ne doit pas lire/modifier les événements, leads ou commandes de l'Organisateur B*).
   - Vérifie l'échec initial, puis implémente le code minimal pour faire passer le test.
3. **Backend unique :** toute route ou règle de sécurité se code UNIQUEMENT dans `server/app.ts` (montée par `server.ts` et `api/index.ts`). Ne jamais recréer de logique dans ces deux points d'entrée. Tout accès aux données passe par l'interface `Repository` (`server/repository.ts`) ; le navigateur ne parle jamais directement à Supabase.
4. **Vérification avant clôture :** Exécute `npm run lint` (`tsc --noEmit`) et les tests ciblés sur les modules modifiés.

---

## 5. Références & Conventions
- `docs/architecture.md` : Cartographie des tables, politiques RLS, endpoints API et studios Canvas (charger uniquement sur demande).
- `tasks.json` : Backlog des tâches de durcissement et d'évolution du MVP avec statut `"passes": true/false`.
- **Nommage :** `camelCase` (variables/fonctions TS), `PascalCase` (composants React et interfaces `src/types.ts`), `snake_case` (colonnes SQL et payloads API).


## Mise à jour architecture (v3)
- Auth : Supabase Auth (e-mail + mot de passe), jeton Bearer vérifié côté serveur ; plus de clé API publique.
- Routes : publiques `/api/events*`, `/api/participants/lead`, `/api/organizers/apply`, `/api/auth/*` ; `/api/organizer/*` (compte actif) ; `/api/admin/*` (rôle admin).
- Tests : `npm run test` (vitest, dépôt/auth en mémoire). Lint : `npm run lint` (le dossier `server/` est vérifié en TypeScript strict via `tsconfig.server.json`).
- Aucune donnée fictive : le stockage mémoire n'existe que pour les tests et le dev local (interdit en production).
