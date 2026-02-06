# TimeManager — Documentation Fonctionnelle & Technique

> Pointage, gestion des équipes et des collaborateurs, avec authentification **Active Directory (LDAPS)** et logique métier côté **backend** (RBAC + audit + DB).

---

## Sommaire
1. [Objectif](#1-objectif)  
2. [Rôles & permissions](#2-rôles--permissions)  
3. [Authentification Active Directory](#3-authentification-active-directory)  
4. [Provisioning utilisateur](#4-provisioning-utilisateur)  
5. [Synchronisation AD](#5-synchronisation-ad)  
6. [Pointage](#6-pointage)  
7. [Équipes](#7-équipes)  
8. [Gestion des employés](#8-gestion-des-employés)  
9. [UI / Routes](#9-ui--routes)  
10. [Stack technique](#10-stack-technique)  
11. [Architecture](#11-architecture)  
12. [Modèle de données](#12-modèle-de-données)  
13. [API](#13-api)  
14. [Configuration](#14-configuration)  
15. [Migrations](#15-migrations)  
16. [Flux principaux](#16-flux-principaux)  

---

## 1. Objectif
TimeManager permet :
- le **pointage** (clock-in / clock-out)
- la **gestion des équipes**
- la **gestion des collaborateurs**
- avec **authentification AD** et **gestion métier côté backend** (RBAC + audit + DB)

---

## 2. Rôles & permissions

| Rôle | Périmètre | Droits clés |
|---|---|---|
| **ADMIN** | Global | Accès complet, création d’équipes, provisioning utilisateurs, suppression |
| **MANAGER** | Périmètre / équipe | Gestion des employés de son périmètre, gestion des équipes associées |
| **EMPLOYEE** | Personnel | Pointage + consultation personnelles |

---

## 3. Authentification Active Directory
- Authentification via **Active Directory (LDAPS)**
- Les rôles applicatifs sont **mappés aux groupes AD**
- L’application **ne gère pas les mots de passe** : le changement se fait côté Windows/AD
- Le backend émet un **JWT** après login pour autoriser l’accès aux APIs

### Règle d’accès importante
- Un utilisateur AD **ne peut pas se connecter** tant qu’il n’est pas **provisionné** dans l’application  
- Exception : les **ADMIN** peuvent se connecter même si non provisionnés

---

## 4. Provisioning utilisateur
Objectif : créer un **profil applicatif** (contrat + horaires + équipe) à partir d’un compte AD.

- Un admin/manager crée un profil via **“Créer un utilisateur”**
- Sélection dans la liste des **comptes AD synchronisés**
- Saisie du **contrat** et des **horaires**
- Option : ajout à une **équipe**
- Après provisioning : `isProvisioned = true` → l’utilisateur peut se connecter

---

## 5. Synchronisation AD
### Synchronisation automatique
- Toutes les **2 minutes**

### Synchronisation manuelle
- Déclenchée via un endpoint **admin**

### Règles de cohérence
- Comptes **supprimés de l’AD** → désactivés **localement**
- Comptes **supprimés localement** → restent visibles dans “Créer un utilisateur” (restauration)

---

## 6. Pointage
- Clock-in / Clock-out via l’UI
- Les règles horaires sont appliquées côté **backend**
- **Auto clock-out** si dépassement
- Calcul :
  - **retard** (late minutes)
  - **assiduité** (heures réalisées vs attendues)

---

## 7. Équipes
- ADMIN crée une équipe avec **un manager unique**
- Sélection des employés via **multi-sélection**
- MANAGER peut gérer les équipes dont il a la responsabilité

---

## 8. Gestion des employés
- Liste des employés **provisionnés**
- Les managers ne voient pas les comptes **manager/admin**
- Détail employé : modification **horaires** + **contrat**
- Suppression en **soft-delete** (reste en DB)

---

## 9. UI / Routes

| Route | Description |
|---|---|
| `/` | Landing |
| `/sign-in` | Connexion AD |
| `/dashboard` | KPIs + actions |
| `/profile` | Profil |
| `/dashboard/members` | Liste employés |
| `/dashboard/members/:id` | Détail employé |
| `/dashboard/members/create` | Provisioning |
| `/dashboard/teams` | Liste équipes |
| `/dashboard/teams/createteam` | Création équipe |

---

## 10. Stack technique
- Frontend : **React + Vite**
- Backend : **Node.js + Express**
- DB : **MariaDB**
- ORM : **Prisma**
- Reverse proxy : **Nginx**
- SMTP test : **Mailpit**

---

## 11. Architecture

### Responsabilités
- **AD** : identité + groupes (rôles)
- **Backend** : logique métier + RBAC + audit + persistance (source de vérité)
- **Frontend** : UI (pas de logique métier critique)

### Schéma logique (simplifié)
```txt
[Frontend] -- JWT --> [Backend API] --> [MariaDB]
                 |
                 +--> [Active Directory (LDAPS)]  (login + sync)
```

## 12. Modèle de données

### 12.1 Entités principales
- **User**
- **Team**
- **TeamMember**
- **Clock**
- **AuditLog**

### 12.2 Champs clés (User)
- **Identité**
  - `username`
  - `displayName`
  - `roles`
- **RH**
  - `contractType` (ex: CDI / CDD / Stage)
- **Horaires**
  - `scheduleAmStart`, `scheduleAmEnd`
  - `schedulePmStart`, `schedulePmEnd`
- **Statut**
  - `isActive`
  - `isDeleted`
  - `isProvisioned`

> Référence : `prisma/schema.prisma` (source de vérité du modèle).

---

## 13. API

> Convention : toutes les routes sont protégées par JWT (sauf login).  
> RBAC appliqué côté backend (ADMIN / MANAGER / EMPLOYEE).

### 13.1 Auth
- `POST /auth/login`  
  Auth AD (LDAPS) + mapping rôles + vérification provisioning + émission JWT
- `POST /auth/refresh`  
  Renouvellement de session / token
- `POST /auth/logout`  
  Déconnexion (selon implémentation : blacklist / invalidation / côté client)
- `GET /auth/me`  
  Retourne l’utilisateur courant (profil + rôles + périmètre)

### 13.2 Users
- `GET /users`  
  Liste utilisateurs (filtrage selon rôle/périmètre)
- `GET /users/:id`  
  Détail utilisateur
- `PUT /users/:id`  
  Mise à jour contrat / horaires / affectation équipe (RBAC)
- `DELETE /users/:id` *(soft delete)*  
  Désactivation logique (reste en DB)
- `POST /users/:id/provision`  
  Provisioning applicatif (active l’accès applicatif : `isProvisioned=true`)

### 13.3 Teams
- `GET /teams`  
  Liste équipes (ADMIN = toutes, MANAGER = périmètre)
- `POST /teams`  
  Création équipe (ADMIN)
- `PUT /teams/:id`  
  Modification équipe (nom, manager, membres)
- `DELETE /teams/:id`  
  Suppression équipe (selon politique : soft/hard)

### 13.4 Clocks
- `POST /clocks`  
  Création clock-in / clock-out + application règles horaires backend + auto clock-out
- `GET /clocks`  
  Liste des pointages (RBAC + filtre période)
- `GET /users/:id/clocks`  
  Pointages d’un utilisateur (RBAC)

### 13.5 Reports
- `GET /reports`  
  KPIs / reporting (période + scope user/équipe/global selon rôle)

### 13.6 Admin
- `POST /admin/sync-ad`  
  Synchronisation AD manuelle
- `POST /admin/reset`  
  Reset des données (si prévu par le produit / environnement)
- `POST /admin/seed`  
  Seed / données de test

---

## 14. Configuration

### 14.1 Fichiers
- `compose.yml`
- `.env`

### 14.2 Variables clés
- **LDAP**
  - `LDAP_URL` (ex: `ldaps://ad.domain.local:636`)
  - `LDAP_BASE_DN` (ex: `DC=domain,DC=local`)
  - `LDAP_BIND_DN` / `LDAP_BIND_PASSWORD` (compte de service pour la sync)
  - `LDAP_USER_FILTER` (ex: `(sAMAccountName={{username}})`)
  - (optionnel) `LDAP_USERS_OU_FILTER` / filtre de scope (OU ciblée)
- **JWT**
  - `JWT_SECRET` (secret fort)
  - `JWT_TTL_MINUTES`
- **Sync AD**
  - `AD_SYNC_ENABLED`
  - `AD_SYNC_INTERVAL_MINUTES` (ex: 2)
- **DB (MariaDB)**
  - `DB_HOST`, `DB_PORT`
  - `DB_NAME`
  - `DB_USER`, `DB_PASS`

---

## 15. Migrations

### 15.1 Commande (exemple)
```bash
docker compose exec backend npx prisma db push --schema /app/prisma/schema.prisma
```
### 15.2 Recommandation
- En production : privilégier **migrations versionnées**
  - `npx prisma migrate dev` (dev)
  - `npx prisma migrate deploy` (prod)
- Éviter `db push` en prod (risque de dérive / pas d’historique), réserver aux environnements de dev/test contrôlés
- Garder les migrations dans le repo (traçabilité + rollback)

---

## 16. Flux principaux

### 16.1 Login
1. L’utilisateur saisit ses identifiants AD (username/password)
2. Backend : bind LDAPS + récupération des groupes AD
3. Mapping groupes → rôles (ADMIN / MANAGER / EMPLOYEE)
4. Contrôle applicatif :
   - si `ROLE_ADMIN` → accès autorisé même si non provisionné
   - sinon → accès seulement si `isProvisioned = true` et `isActive = true`
5. Retour :
   - JWT (TTL configurable)
   - profil user (username, displayName, roles)
   - périmètre (team / teams) selon rôle

### 16.2 Provisioning
1. Admin/Manager ouvre “Créer un utilisateur”
2. Sélectionne un utilisateur dans la liste AD synchronisée (comptes “candidats”)
3. Renseigne :
   - contrat (`contractType`)
   - horaires (AM/PM)
   - tolérance (grace minutes) si applicable
   - (option) affectation à une équipe
4. Backend : `POST /users/:id/provision`
5. Mise à jour :
   - `isProvisioned = true`
   - `isActive = true` (si applicable)
   - association TeamMember si une équipe est choisie
6. Résultat : l’utilisateur peut désormais se connecter (hors ADMIN déjà autorisé)

### 16.3 Sync AD
1. Backend lance un job (cron/interval) ou reçoit une demande via `POST /admin/sync-ad`
2. Bind LDAP avec un compte de service (`LDAP_BIND_DN` / `LDAP_BIND_PASSWORD`)
3. Récupération des comptes cibles via scope :
   - Base DN + filtre (OU / groupes / attributs)
4. Upsert en DB :
   - création si inconnu
   - mise à jour des champs d’identité (username, displayName, groupes/roles bruts si stockés)
   - ne pas écraser les champs métiers (contrat, horaires) sans règles explicites
5. Gestion des disparus :
   - si un compte n’est plus présent dans l’AD → désactivation locale (`isActive=false`)
   - conserver l’historique (soft-delete) selon politique (`isDeleted=true`)
6. UX provisioning :
   - les comptes “désactivés localement” peuvent rester listés dans “Créer un utilisateur” pour restauration si requis

