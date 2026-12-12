# Revue de code & passage en production — Wuiz Event

## 1. Failles critiques trouvées (code d'origine) — toutes corrigées
| # | Problème | Correctif |
|---|----------|-----------|
| 1 | `POST /organizers/login` sans mot de passe : `admin@wuizevent.com` ⇒ JWT admin pour tout le monde | Supabase Auth e-mail + mot de passe, rate limit, réponses anti-énumération |
| 2 | Connexion Super Admin **côté client** : e-mails en dur, `passcode.length >= 6` accepté | Plus aucune décision côté client ; rôle admin vérifié par le serveur |
| 3 | Clé « publique » `wz_live_…` dans le bundle **et** équivalente à un admin maître | Supprimée. Aucun secret dans le bundle (vérifié par grep) |
| 4 | Persistance en mémoire + comptes/stats fictifs (`+31620`) ; perdue à chaque cold start Vercel | `Repository` Supabase ; mémoire réservée aux tests/dev (refusée en prod) |
| 5 | Un organisateur pouvait supprimer l'événement d'un autre ; `organizer_id` repris du body | Propriétaire dérivé du jeton ; 404 sur ressource d'un autre tenant |
| 6 | Événements privés listés / énumérables (API + RLS) | Exclus de toute liste ; accès par code exact seulement ; RLS `anon` fermé |
| 7 | Quotas jamais appliqués ; téléchargement remis **avant** vérification | RPC SQL atomique `consume_download` ; le serveur répond 402 avant le fichier |
| 8 | Fallback silencieux `localStorage` sur toute erreur (même 401/403) ; 3 couches de données | Une seule couche `/api`, erreurs affichées |
| 9 | `/api/print-orders`, approbation/rejet de demandes : routes inexistantes | Implémentées + transitions de statut strictes |
| 10 | Backend en 3 copies divergentes (`server.ts`, `api/index.ts`, `api/src/server.ts`) + dossier `web/` | `server/app.ts` unique ; doublons supprimés |
| 11 | CORS `*`, body 50 Mo public, `err.message` renvoyé, secrets par défaut | Allow-list, 100 Ko (12 Mo sur cadres), erreurs génériques, fail-closed |
| 12 | Leads : `opt_in` à `true` par défaut, aucune validation, export CSV client sans neutralisation de formules | Consentement explicite (case à cocher), validation 422, CSV serveur sécurisé |
| 13 | Deux UI admin dupliquées (`AdminDashboardView` / `SuperAdminVault`) | Une seule : `SuperAdminVault` |

## 2. Vérifications effectuées
- `npm run lint` (front + serveur en **TypeScript strict**) : OK
- `npm run test` : **96 tests** (SEC-01/02/03, isolation cross-tenant, RGPD, commandes, sessions, CORS…) : OK
- Test de mutation : retirer les contrôles de propriétaire / privé / admin fait bien échouer les tests
- `vite build` + bundle serveur `esbuild` : OK ; démarrage production sans config ⇒ refus explicite
- Parcours HTTP réel (login, candidature, approbation, 401 avec l'ancienne clé) : OK

## 3. NON vérifié ici (à faire avant mise en ligne)
1. **Supabase réel** : `supabaseRepository.ts`, `supabaseAuth.ts` et `schema.sql` n'ont pas pu être exécutés (pas d'instance dans ce sandbox). Tester avec un projet Supabase de staging.
2. **Vercel** : les imports relatifs `.js` dans `server/` (ESM) doivent être validés par un déploiement de prévisualisation.
3. **Recette visuelle/mobile** des écrans modifiés (login mot de passe, lien d'invitation, onglet Commandes, case de consentement).
4. E-mails d'invitation / récupération : configurer SMTP et l'URL de redirection dans Supabase (Auth > URL Configuration).

## 4. Mise en production (checklist)
1. Créer le projet Supabase, exécuter `src/lib/schema.sql` (SQL Editor).
2. Variables Vercel : `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ALLOWED_ORIGINS`, `APP_URL`, (`GEMINI_API_KEY`).
3. Premier admin : `SUPABASE_URL=… SUPABASE_SERVICE_ROLE_KEY=… npm run bootstrap:admin -- vous@domaine.com "Votre Nom"`, puis définir le mot de passe via l'e-mail reçu.
4. **Les anciens secrets (`wz_live_app_secret_…`, `wuiz_jwt_super_secret…`) sont publics dans l'historique : ne jamais les réutiliser.**

## 5. Dette connue (hors périmètre de cette passe)
- Front non strict (≈65 `any`) : activer `strict` par lots.
- Cadres stockés en data-URL dans `events.frame_url` : migrer vers Supabase Storage.
- Modèles personnalisés d'un organisateur : encore stockés sur l'appareil (`localStorage`), pas en base.
- RGPD : pas encore de suppression/rétention automatique des leads, ni page de politique de confidentialité.
- Rate limit en mémoire par instance (suffisant en garde-fou ; prévoir un limiteur distribué à forte charge).
- Bundle JS de 735 Ko : découpage par routes recommandé.
