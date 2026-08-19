# CURRENT_TARGET_GAPS

Ce document fait partie de la mission d'initialisation de FresCoop Credit V2 (CIF DigiCoop-WA+ 2026). Il contient un audit rapide de l'état actuel du repository, la cible attendue pour le P0 et la liste des écarts (GAPS) à combler pour atteindre la cible P0.

> Remarque importante : le repository historique `Amethnb2218/poesamfreschoop` constitue la V1 et le background IP du projet. Il ne doit jamais être modifié, écrasé ou fusionné automatiquement dans ce repository.

---

## CURRENT STATE

- Repository: `Amethnb2218/frescoop-credit-v2-cif-2026`
- Statut GitHub: existe et public; branche par défaut: `main`.
- Taille du dépôt: 0 (aucun fichier source présent au moment de l'audit).
- Contenu constaté: aucun fichier source, pas de README, pas de Dockerfile, pas de workflow, pas de CI, pas de code frontend/backend, pas de schéma de base de données, pas de migrations, pas de tests.
- Historique: aucun commit d'application détecté (répertoire vide / initialisé sans contenu applicatif).
- Permissions: le propriétaire a les droits d'administration (repo public).

Observations complémentaires:
- Aucune trace d'artefacts repris depuis FresCoop V1 dans ce repository (ce qui respecte la règle de ne pas fusionner V1 automatiquement).
- Aucune documentation orientant vers un choix de stack technique (Java/Node/Python/Go, etc.).

---

## TARGET STATE (P0)

Le P0 doit livrer un "vertical slice" minimal mais fonctionnel de FresCoop Credit V2 conforme aux règles et positionnement fournis. Principales caractéristiques attendues :

1. Positionnement produit (à conserver tel quel) :
   - "FresCoop est le copilote offline-first de l’agent de crédit agricole..." (ne pas modifier).

2. Propriétés fonctionnelles du P0 :
   - Offline-first: UI PWA minimale pour un agent terrain capable d'opérer hors-ligne et de synchroniser quand la connectivité revient.
   - Evidence-first: possibilité d'enregistrer preuves (textes, photos, formulaires structurés) attachées à un dossier.
   - Rules-first & explicable: petite règle de préqualification implémentée (règles lisibles, log d'explication pour chaque décision de préqualification).
   - Human-in-the-loop: l'agent peut réviser/valider la recommandation avant transmission.
   - Multi-tenant: données scindées par tenant (IMF), au moins au niveau de modèle et isolation simple (tenant_id sur entités clés).
   - Auditable: journalisation des actions sensibles (création/validation/décision) avec horodatage et auteur.
   - Intégration future: API REST stable et documentée permettant intégration vers un core banking ultérieur.

3. Composants techniques minimaux pour P0 :
   - Backend (service REST) avec endpoints pour: auth minimale (token/local), CRUD dossiers, upload preuves, création de prequalification via rules engine, sync hooks.
   - Frontend PWA (web mobile-friendly) permettant: création dossier, prise/attachement de photos, exécution d'une préqualification et affichage d'explications, mode hors-ligne (local store + sync queue).
   - Base de données: schéma initial (tables: tenants, users, dossiers, evidences, cashflows, audits, ruleset_versions).
   - Migrations: structure de migration initiale (ex. Flyway / Liquibase / Alembic / Prisma selon stack choisi).
   - Infra de développement: Dockerfile pour backend, docker-compose pour Postgres (ou SQLite en local) + CouchDB/PouchDB si l'approche sync offline utilise CouchDB.
   - CI: GitHub Actions workflow qui build/teste le backend et le frontend.
   - Tests: tests unitaires et d'intégration minimaux pour le vertical slice.
   - Documentation: README.md (getting started), docs/architecture (incl. ce fichier), .env.example.

4. Deliverable utilisateur visible: une version déployable localement via docker-compose et un guide clair pour exécuter la démonstration P0.

---

## GAPS

Liste des écarts observés entre CURRENT STATE et TARGET STATE (classés par priorité pour P0):

Priorité haute (bloquants pour P0)
- [ ] Aucun code backend présent. Il faut scaffold un service REST minimal.
- [ ] Aucun code frontend / PWA présent. Il faut scaffold une UI minimale offline-capable.
- [ ] Pas de README ni de guide d'initialisation.
- [ ] Pas de schéma de base de données ni de migrations.
- [ ] Pas de configuration Docker / docker-compose pour dev local.
- [ ] Pas de workflow GitHub Actions (CI) pour builds/tests.
- [ ] Pas d'exemple .env ni de documentation des variables d'environnement.

Priorité moyenne
- [ ] Aucun mécanisme d'authentification ni de multi-tenancy implémenté.
- [ ] Pas de règles de préqualification implémentées (rules engine minimal requis).
- [ ] Pas d'interface de capture d'evidence (photo/file storage) ou plan pour stockage (local/remote).
- [ ] Pas de tests automatisés (unitaires ou d'intégration).

Priorité basse (améliorations et documentation)
- [ ] Pas de politique de licence (LICENSE) ni de fichier CONTRIBUTING.
- [ ] Pas d'architecture documentation (diagrammes, choix technos, contraintes offline).
- [ ] Pas d'issues créées pour découper le travail en tâches gérables.

---

## Recommandations immédiates (prochaines actions)

1. Créer ce fichier `docs/architecture/CURRENT_TARGET_GAPS.md` (ce document) dans le repo — fait.
2. Décider d'une stack technique pour le P0. Recommandation initiale (à confirmer) :
   - Backend : Java Spring Boot (ou Kotlin + Spring Boot) ou Node.js (TypeScript + Express/Nest). Spring Boot est recommandé pour robustesse et maturité dans le domaine microfinance, mais Node/TS accélère le prototypage frontend-backend.
   - Base : PostgreSQL pour persistance; envisager CouchDB/PouchDB ou une stratégie sync pour le mode offline (ou un store local sur PWA + API sync endpoints).
   - Frontend : PWA (React ou Vue) en TypeScript, minimal responsive UI.
   - Containerisation : Docker + docker-compose; CI via GitHub Actions.

3. Scaffolder un "repo skeleton" minimal contenant : README, LICENSE, .gitignore, .env.example, Dockerfile (backend), docker-compose.yml (postgres), initial backend app (Hello world + dossier endpoint), initial frontend PWA stub, migrations vide, GH Actions workflow.

4. Créer issues Github décrivant les tâches ci-dessous (voir section suivante).

---

## Issues proposées à créer (liste initiale pour découpage en sprint P0)

1. ISSUE: Repo skeleton - add README, LICENSE, .gitignore, .env.example, basic docs
2. ISSUE: Backend scaffold - create minimal REST service with dossier model and simple in-memory storage or DB connection
3. ISSUE: DB schema & migrations - define initial schema (tenants, users, dossiers, evidences, cashflows, audits)
4. ISSUE: Frontend PWA scaffold - minimal UI to create/see dossier and attach evidence; offline store
5. ISSUE: Rules engine - implement a small, explainable ruleset for prequalification and logging of reasons
6. ISSUE: Docker compose - compose file with Postgres and backend/frontend services
7. ISSUE: CI workflow - GH Actions to build/test backend and frontend on push
8. ISSUE: Auth & multi-tenancy - basic token-based auth and tenant separation
9. ISSUE: Tests - unit tests for rules engine and integration tests for API
10. ISSUE: Demo data & runbook - seed data and quickstart instructions

---

## Annexes / notes

- Ne pas réutiliser ni copier automatiquement du code depuis `Amethnb2218/poesamfreschoop` (V1). Toute inspiration doit être explicitement examinée et importée manuellement si la licence et la conformité le permettent.
- Le périmètre P0 doit rester restreint : ne pas commencer les fonctionnalités P1/P2 (ex. score avancé, marketplace, intégration core banking complète).
- Pour l'implémentation offline, il est crucial de produire un diagramme de synchronisation et une stratégie (conflict resolution, queueing, tailles d'assets photos) avant d'implémenter massivement.


---

Fait le: 2026-08-19T00:00:00Z
Audit réalisé automatiquement: assistant Copilot
