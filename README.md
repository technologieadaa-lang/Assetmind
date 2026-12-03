# AssetMind — projet full-stack (prototype local)

Application de gestion et supervision d’actifs informatiques : React + TypeScript + Vite, API REST Node.js/Express, MySQL/MariaDB (WampServer)/SQL.

> **Données réelles (v8) :** avec `REAL_ONLY=true` (défaut), la plateforme n’affiche que ce que détectent Wazuh et les collecteurs : alertes, mesures CPU / RAM / disque / température / latence, logiciels et licences de chaque PC. Aucune commande n’est exécutée à distance sur un PC. Les anciens équipements, VM et alertes de démonstration sont supprimés une seule fois au premier démarrage.

## Prérequis
- Node.js 20+
- MySQL/MariaDB inclus avec WampServer
- VS Code

## Démarrage rapide

### 1. Créer la base SQL
Créez une base, par exemple `assetmind`, puis exécutez le script :

Dans phpMyAdmin, sélectionnez la base `assetmind`, ouvrez l’onglet **Importer**, choisissez `backend/sql/schema.sql`, puis cliquez sur **Importer/Exécuter**. Le script crée les tables et insère des données fictives. Attention : ce script recrée les tables AssetMind et supprime les anciennes tables portant ces noms.

### 2. Configurer le backend
Dans un terminal :

Dans VS Code, ouvrez le dossier `backend`, copiez `.env.example` et nommez la copie `.env`. Avec une installation WampServer standard où l’utilisateur `root` n’a pas de mot de passe, la ligne est : `DATABASE_URL=mysql://root:@localhost:3306/assetmind`. Si tu as défini un mot de passe MySQL, ajoute-le après `root:`.

```bash
npm install
npm run dev
```

L’API démarre sur `http://localhost:4000`. Vérifiez `http://localhost:4000/api/health`.

### 3. Configurer le frontend
Dans un deuxième terminal :

```bash
cd frontend
npm install
npm run dev
```

Ouvrez l’URL affichée par Vite (habituellement `http://localhost:5173`).

## Comptes de démonstration et rôles
Comptes réels de l'équipe (mots de passe stockés hachés dans `app_users`, jamais en clair). Au premier démarrage du backend, les anciens comptes de démonstration sont supprimés et ces comptes sont créés ; chacun peut changer son mot de passe dans « Mon compte ». L'identifiant n'est pas sensible aux majuscules.

| Identifiant | Rôle | Ce que la personne peut faire |
|---|---|---|
| `Aboubaker` | Administrateur | tous les droits : équipements, comptes, tâches, seuils, droits, audit, moteur de détection |
| `Deka`, `Abdoulkani` | Technicien | reçoit et traite les tâches, alertes, tickets, supervision, réseau, rapport de diagnostic (lecture du parc) |
| `Asma` | Utilisateur | tableau de bord personnel, signalement d'un problème, messagerie, notifications sur ses équipements |

Seul l'administrateur peut ajouter ou supprimer un technicien ou un utilisateur (page « Utilisateurs »).
Chaque équipement est affecté à un utilisateur : c'est lui qui le signalera en cas de problème.
Les droits sont vérifiés côté serveur à chaque requête (voir `docs/ROLES.md`).

## Modèle IA externe (Claude / OpenAI / Ollama)

Par défaut l'application est en **mode démonstration** (règles locales). Pour activer un vrai modèle :

1. Créez une clé API chez le fournisseur (Anthropic : console.anthropic.com — OpenAI : platform.openai.com).
2. Dans `backend/.env`, renseignez :

```env
AI_PROVIDER=anthropic        # ou openai
AI_API_KEY=votre_clé
AI_MODEL=                    # optionnel (défaut : claude-sonnet-5-5 / gpt-4o-mini)
AI_BASE_URL=                 # optionnel (ex. Ollama local : http://localhost:11434/v1 avec AI_PROVIDER=openai)
```

3. **Redémarrez l'API** (`Ctrl+C` puis `npm run dev` : le fichier `.env` n'est lu qu'au démarrage).
4. Ouvrez **Paramètres → Tester le modèle IA** : la ligne « Modèle IA externe » passe à **Connecté**.

Comment ça marche : `ai/provider.ts` appelle le modèle ; `ai/heuristic.ts` contient les règles locales (secours) ; `routes/ai.ts` choisit le moteur. L'état, les anomalies et le % de risque viennent toujours de la base, le modèle ne fournit que la cause (hypothèse), la gravité, les recommandations et l'intervention, dans un format JSON validé. Si le modèle ne répond pas, une analyse de démonstration est affichée avec le motif de l'échec. Chaque appel est écrit dans le journal d'audit.

**Confidentialité :** seuls nom, type, système, mesures, alertes ouvertes et derniers événements sont envoyés. L'adresse IP, l'emplacement et le responsable ne sont **pas** transmis. Ne commitez jamais `.env` (déjà dans `.gitignore`).

## Fonctionnalités incluses
- **Supervision** : mode Live (relevé toutes les 4 s, arrêt automatique après 30 min), courbes sur 24 relevés, jauges, bouton « Injecter une panne de démonstration » (disque, CPU, RAM, température, latence, hors ligne).
- **Moteur de détection automatique** : analyse les mesures face aux seuils (modifiables dans Paramètres), crée l'alerte sans doublon, la referme quand la mesure redevient normale, prévoit la saturation du disque, ajoute un ticket au panier si l'anomalie est grave et prévient l'utilisateur de l'équipement et l'équipe technique.
- **Alertes** : détail, commentaires, SLA (4 h critique / 8 h élevée / 24 h moyenne / 72 h faible), MTTR, création de ticket.
- **Tickets et panier** : les réparations à planifier. Planifier un ticket (technicien + date) crée la tâche du technicien ; la fin de la tâche ou la résolution du ticket ferme l'alerte, le signalement et la tâche.
- **Tâches** : l'administrateur confie une tâche à un technicien (priorité, échéance, équipement), le technicien la reçoit (notification + message), la démarre et rend un compte rendu.
- **Réseau** : schéma cliquable construit depuis le champ « Connecté à », état des liens, impact en cascade d'une panne.
- **Rapport de diagnostic imprimable** (PDF via l'impression du navigateur, copie ou .txt).
- **Messagerie** Administrateur ↔ Technicien et Administrateur ↔ Utilisateur ; **notifications** (cloche) sur les équipements, alertes, tâches.
- **Parc** : garantie et âge, export CSV, archivage / restauration, validation des adresses IP.
- **Paramètres** (tous les rôles) : session et déconnexion, profil, mot de passe, historique de ses connexions / déconnexions, apparence. **Administrateur** : état réel de la plateforme, PC connectés, comptes créés automatiquement (activation + rôle), seuils, droits par rôle. **Journal d'audit** dans la page Historique.
- **IA** : modèle externe (Claude ou compatible OpenAI) avec secours local, prévision de saturation disque, synthèse des priorités, questions rapides, rapport à copier.
- **Mobile** : les tableaux deviennent des cartes, le rôle se voit dans l'en-tête.
- **PC réels** : le collecteur envoie CPU, RAM, disque, température, latence et les informations du Gestionnaire des tâches (processeur, mémoire, disques, processus les plus gourmands, modèle, n° de série) ; la fiche d'un équipement les affiche.
- **Logiciels et licences** : inventaire des logiciels installés, état des licences Windows / Office, dates d'expiration et fins de support (Windows 7/8.1/10, Office 2010/2013/2016/2019) avec alertes `LIC_*`.
- **Comptes automatiques** : un PC détecté reçoit un compte (Utilisateur ou Technicien, jamais Administrateur) ; l'identifiant et le mot de passe temporaire sont envoyés aux administrateurs par notification.
- Tableau de bord, graphiques, historique ; API REST et MySQL/MariaDB (WampServer).

## Endpoints principaux
Toutes les routes (sauf `health` et `login`) demandent le jeton JWT et une permission (voir `docs/ROLES.md`).
- `GET /api/health` · `POST /api/auth/login` · `GET /api/auth/me` · `POST /api/auth/password`
- `GET /api/dashboard`
- `GET|POST /api/assets` · `GET|PATCH /api/assets/:id` · `POST /api/assets/:id/archive` · `GET /api/assets/archived` · `POST /api/assets/:id/restore`
- `GET /api/alerts` · `GET /api/alerts/stats` · `GET|PATCH /api/alerts/:id` · `POST /api/alerts/:id/comments`
- `GET|POST /api/tickets` · `PATCH|DELETE /api/tickets/:id`
- `GET|POST /api/tasks` · `GET /api/tasks/stats` · `PATCH|DELETE /api/tasks/:id`
- `GET /api/engine/status` · `GET /api/engine/series` · `POST /api/engine/scan` · `POST /api/engine/tick` · `POST /api/engine/live` · `POST /api/engine/inject`
- `GET /api/network/overview`
- `GET /api/diagnostic/:assetId`
- `GET /api/notifications` · `POST /api/notifications/read`
- `GET|PUT /api/settings/thresholds` · `GET /api/settings/permissions`
- `GET|POST /api/users` · `PATCH|DELETE /api/users/:id` (rôle, mot de passe)
- `GET|POST /api/reports` · `PATCH /api/reports/:id`
- `GET /api/messages/conversations` · `GET /api/messages/unread` · `GET /api/messages/thread/:userId` · `POST /api/messages/send`
- `GET /api/ai/status`, `POST /api/ai/test` (admin), `POST /api/ai/analyze`, `GET /api/ai/report`, `POST /api/ai/ask`
- `POST /api/ingest/events|metrics|inventory` (clé X-API-Key) · `GET /api/auth/profile|history` · `PATCH /api/auth/profile` · `POST /api/auth/logout` · `GET|PUT /api/settings/platform`
- `GET /api/software` · `GET /api/history`  · `GET /api/audit`

## Authentification et rôles
`POST /api/auth/login` vérifie l'identifiant et le mot de passe, puis renvoie un **jeton JWT** (8 h). Le frontend l'envoie dans l'en-tête `Authorization: Bearer ...`. L'API vérifie la signature du jeton à chaque requête et applique les permissions du rôle contenu dans le jeton. Après 5 échecs, la connexion est bloquée 15 minutes. Les connexions et échecs sont écrits dans le journal d'audit.

## Structure
- `frontend/` : React, TypeScript, Vite, Chart.js
- `backend/` : API Express, validation simple, MySQL/MariaDB (WampServer)
- `backend/sql/schema.sql` : schéma SQL et données fictives
- `backend/src/engine/` : règles, analyse automatique, simulateur de mesures, notifications
- `backend/tests/` : tests de l'API (voir ci-dessous)
- `docs/` : architecture, rôles et pistes de mise en production

## Tests
Dans `backend` : `npm test` (Node 22 ou plus). Les 124 contrôles tournent sur une base SQLite en mémoire : aucun MySQL requis et **votre base n'est jamais touchée**. Ils vérifient les droits par rôle (403/401), le moteur sans doublon, les SLA, le flux ticket → tâche → alerte résolue, la messagerie et les notifications. Ils ne remplacent pas un essai sur votre MySQL : après avoir réimporté `schema.sql`, parcourez le « Guide de démonstration ».

## Mise à jour depuis la version précédente
Réimportez `backend/sql/schema.sql` (il supprime et recrée les tables AssetMind : nouvelles tables `settings`, `metrics`, `alert_comments`, `notifications`, `tickets`, `tasks`, `vms`, nouvelles colonnes sur `assets` et `alerts`). Puis `npm install` dans `backend` et `frontend`. Aucune nouvelle dépendance n'a été ajoutée.

## Dépannage
- `Access denied for user` : vérifiez `backend/.env`, le mot de passe et les droits MySQL/MariaDB.
- `database does not exist` : créez la base avant d’exécuter le script.
- `EADDRINUSE` : changez `PORT` dans `.env`.
- Erreur CORS : ouvrez le frontend depuis l’URL Vite configurée dans `CORS_ORIGIN`.

## Limites assumées
Sans clé API, l’IA reste en mode démonstration (règles locales). Les mesures (CPU, RAM, disque, température, latence), licences et événements sont simulés ; les VM et la maintenance à distance ne font que produire une trace. Les e-mails ne sont pas envoyés : les notifications restent dans l'application. Les connecteurs Zabbix/SNMPv3/MeshCentral ne sont pas implémentés.
