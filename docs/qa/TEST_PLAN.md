# KidCare Manager — Plan de Tests & Stratégie QA

**Version :** 1.0  
**Date :** 2026-04-16  
**Auteur :** Agent QA  
**Référence architecture :** ADR stack technique (AKZ-9)

---

## Table des matières

1. [Objectifs et périmètre](#1-objectifs-et-périmètre)
2. [Environnements de test](#2-environnements-de-test)
3. [Stratégie par niveau de test](#3-stratégie-par-niveau-de-test)
4. [Module 1 — Administration & RH](#4-module-1--administration--rh)
5. [Module 2 — Gestion des plannings](#5-module-2--gestion-des-plannings)
6. [Module 3 — Gestion des enfants et des places](#6-module-3--gestion-des-enfants-et-des-places)
7. [Module 4 — Portail Parents](#7-module-4--portail-parents)
8. [Module 5 — Alertes & Rapports](#8-module-5--alertes--rapports)
9. [Tests transversaux](#9-tests-transversaux)
10. [Priorisation et calendrier d'exécution](#10-priorisation-et-calendrier-dexécution)
11. [Critères d'acceptance globaux (DoD)](#11-critères-dacceptance-globaux-dod)
12. [Risques et dépendances](#12-risques-et-dépendances)

---

## 1. Objectifs et périmètre

### 1.1 Objectifs QA

| Objectif | Indicateur de succès |
|----------|---------------------|
| Fonctionnalités correctes par module | 0 bug bloquant/critique à la livraison |
| Conformité RGPD | Audit RGPD : 0 fuite PII identifiée |
| Conformité réglementaire ratios | 100 % des ratios calculés correctement, alertes déclenchées |
| Compatibilité cross-platform | Tests passants sur iOS 16+, Android 12+, Chrome/Firefox/Safari |
| Performance acceptable | P95 API < 500 ms sous 100 utilisateurs simultanés |
| Couverture de test suffisante | ≥ 80 % couverture unitaire globale, 100 % module `ratios` |

### 1.2 Modules couverts

- **Module 1** — Administration & RH (AKZ-10)
- **Module 2** — Gestion des plannings personnel (AKZ-11)
- **Module 3** — Gestion des enfants et des places (AKZ-12)
- **Module 4** — Portail Parents (AKZ-13)
- **Module 5** — Alertes & Rapports (AKZ-14)
- **Transversal** — Auth/RBAC, RGPD, performance, sécurité

### 1.3 Hors périmètre (phase 1)

- Tests de montée en version Prisma/PostgreSQL
- Tests d'accessibilité RGAA complets (prévu phase 2)
- Tests de pénétration exhaustifs (prévu avant mise en production)
- Tests React Native mobile natif (solution PWA pour phase 1)

---

## 2. Environnements de test

| Environnement | Description | Utilisation |
|---------------|-------------|-------------|
| `local` | Machine développeur, Docker Compose | Tests unitaires, debug |
| `test` | CI/CD GitHub Actions | Unitaires + intégration automatisés à chaque PR |
| `staging` | VPS dédié, données anonymisées | E2E automatisés, tests de charge, validation QA |
| `preprod` | Clone prod, données de recette | Validation manuelle finale avant mise en production |

### 2.1 Configuration Docker Compose de test

```yaml
# docker-compose.test.yml
services:
  postgres-test:
    image: postgres:16
    environment:
      POSTGRES_DB: kidcare_test
      POSTGRES_USER: kidcare
      POSTGRES_PASSWORD: kidcare_test
    ports: ["5433:5432"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U kidcare -d kidcare_test"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis-test:
    image: redis:7-alpine
    ports: ["6380:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
```

---

## 3. Stratégie par niveau de test

### 3.1 Tests unitaires — Jest + ts-jest

**Responsable :** développeurs (tests écrits en même temps que le code)  
**Déclencheur :** chaque commit, en pré-push hook et en CI sur chaque PR  
**Temps d'exécution cible :** < 60 secondes totaux

**Ce qui est testé :**
- Toute la logique métier des Services NestJS
- Calculs réglementaires (ratios, jours ouvrés, congés)
- Transformations de données et validations DTOs
- Fonctions utilitaires (formatage dates, export Excel/PDF)

**Ce qui n'est pas testé ici :**
- Accès BDD réel, HTTP, WebSocket, filesystem

### 3.2 Tests d'intégration — Supertest + PostgreSQL de test

**Responsable :** développeurs avec revue QA  
**Déclencheur :** CI nightly + avant chaque merge vers `main`  
**Temps d'exécution cible :** < 5 minutes

**Ce qui est testé :**
- Tous les endpoints API REST (méthodes HTTP, codes de réponse, corps)
- Flux complets impliquant plusieurs services (ex : demande congé → validation → mise à jour solde)
- Isolation multi-tenant (RLS PostgreSQL)
- Règles RBAC (unauthorized, forbidden)
- Cascades de suppression (RGPD, soft-delete)

### 3.3 Tests End-to-End — Playwright

**Responsable :** QA  
**Déclencheur :** CI nightly + avant chaque release  
**Temps d'exécution cible :** < 15 minutes (suites critiques)

**Ce qui est testé :**
- Parcours utilisateurs complets par rôle (ADMIN, DIRECTEUR, EDUCATEUR, PARENT)
- Comportement UI (formulaires, notifications, drag-and-drop)
- Compatibilité cross-browser et mobile (voir section 9.2)
- PWA : installation et mode offline

---

## 4. Module 1 — Administration & RH

**Ticket :** AKZ-10

### 4.1 Tests unitaires (`rh.service.spec.ts`)

| ID | Méthode | Scénario | Résultat attendu |
|----|---------|----------|-----------------|
| U-RH-01 | `createEmploye` | Email absent dans la structure | Employé créé, soldes initialisés, audit loggé |
| U-RH-02 | `createEmploye` | Email déjà existant dans la structure | `ConflictException` levée |
| U-RH-03 | `softDeleteEmploye` | Employé existant | `deletedAt` renseigné, audit loggé |
| U-RH-04 | `softDeleteEmploye` | ID inexistant | `NotFoundException` levée |
| U-RH-05 | `createConge` | Solde CA suffisant, dates valides | Congé créé avec `nombreJours` correct (jours ouvrés) |
| U-RH-06 | `createConge` | `dateFin < dateDebut` | `BadRequestException` levée |
| U-RH-07 | `createConge` | Solde CA insuffisant | `BadRequestException` levée |
| U-RH-08 | `createConge` | Maladie — pas de vérification solde | Congé créé sans vérification solde |
| U-RH-09 | `updateStatutConge` | Approbation congé CA | Solde déduit (`pris` incrémenté) |
| U-RH-10 | `updateStatutConge` | Refus congé | Solde non modifié |
| U-RH-11 | `getQualificationsExpirantBientot` | Qualification expirant J-15 avec seuil 30j | Inclus dans les résultats |
| U-RH-12 | `getQualificationsExpirantBientot` | Qualification expirée depuis 5j | Exclue des résultats |
| U-RH-13 | Calcul jours ouvrés | Lundi-vendredi (aucun férié) | 5 jours |
| U-RH-14 | Calcul jours ouvrés | Inclut un jour férié | 4 jours |

### 4.2 Tests d'intégration (`rh.integration.spec.ts`)

| ID | Endpoint | Scénario | Attente |
|----|----------|----------|---------|
| I-RH-01 | `POST /rh/employes` | Données valides, token DIRECTEUR | 201, employé créé en BDD |
| I-RH-02 | `POST /rh/employes` | Token EDUCATEUR | 403 |
| I-RH-03 | `POST /rh/employes` | Sans token | 401 |
| I-RH-04 | `GET /rh/employes/:id` | Employé d'une autre structure | 403 (isolation RLS) |
| I-RH-05 | `POST /rh/employes/:id/contrats` | Données valides | 201, contrat lié à l'employé |
| I-RH-06 | `POST /rh/employes/:id/conges` | Flux complet demande → approbation | Solde déduit après approbation |
| I-RH-07 | `GET /rh/employes/export?format=xlsx` | 200 employés | Fichier .xlsx valide en < 10s |
| I-RH-08 | `DELETE /rh/employes/:id` | Soft-delete | `deletedAt` set, n'apparaît plus dans `findMany` |

### 4.3 Tests E2E (`module1-rh.spec.ts`)

| ID | Rôle | Scénario | Critères |
|----|------|----------|---------|
| E-RH-01 | DIRECTEUR | Créer un employé complet (formulaire) | Employé visible dans la liste |
| E-RH-02 | DIRECTEUR | Uploader un contrat PDF | Document visible dans la fiche |
| E-RH-03 | RH | Approuver une demande de congé | Solde mis à jour dans la fiche employé |
| E-RH-04 | RH | Exporter la liste en Excel | Fichier téléchargé, colonnes correctes |
| E-RH-05 | DIRECTEUR | Voir alerte expiration certification | Badge rouge à J-30 dans le tableau de bord |

### 4.4 Critères d'acceptance Module 1

- [ ] Création employé < 3 secondes (P95)
- [ ] Export 200 employés en Excel < 10 secondes
- [ ] Alerte expiration affichée à J-30, J-7, J-0
- [ ] Aucune donnée personnelle (email, numéro SS) dans les logs applicatifs

---

## 5. Module 2 — Gestion des plannings

**Ticket :** AKZ-11

### 5.1 Tests unitaires (`plannings.service.spec.ts`)

| ID | Scénario | Résultat attendu |
|----|----------|-----------------|
| U-PL-01 | Shift A et shift B sans chevauchement | Pas de conflit |
| U-PL-02 | Shift B commence avant la fin de shift A | `ConflictException` |
| U-PL-03 | Calcul heures sup — 42h semaine | 7h sup détectées, majorées |
| U-PL-04 | Calcul heures sup — 35h exactes | 0h sup |
| U-PL-05 | Demande d'échange — qualifications compatibles | Approbation possible |
| U-PL-06 | Demande d'échange — qualification manquante | Rejet avec motif |
| U-PL-07 | Application d'un modèle de shift | Shifts générés conformes au modèle |

### 5.2 Tests d'intégration (`plannings.integration.spec.ts`)

| ID | Endpoint | Scénario | Attente |
|----|----------|----------|---------|
| I-PL-01 | `POST /plannings/shifts` | Shift valide | 201, shift en BDD |
| I-PL-02 | `POST /plannings/shifts` | Chevauchement horaire | 409 avec message explicite |
| I-PL-03 | `POST /plannings/shift-swaps` | Échange valide → notification | 201, notification enregistrée |
| I-PL-04 | `GET /plannings/staff/:id/overtime?week=X` | Semaine à 42h | `{ heuresSup: 7 }` |
| I-PL-05 | `POST /plannings/shifts/bulk` | Modèle appliqué à 10 employés | 10 shifts créés |

### 5.3 Tests E2E (`module2-plannings.spec.ts`)

| ID | Rôle | Scénario | Critères |
|----|------|----------|---------|
| E-PL-01 | DIRECTEUR (desktop) | Drag-and-drop shift sur planning | Shift positionné, sauvegarde sans erreur |
| E-PL-02 | DIRECTEUR (tablette) | Même scénario sur iPad Pro | Touch events fonctionnels |
| E-PL-03 | EDUCATEUR (mobile iOS) | Consulter son planning semaine | Affichage correct, < 2s |
| E-PL-04 | EDUCATEUR (mobile) | Soumettre demande de congé | Confirmation reçue, statut "en attente" |
| E-PL-05 | DIRECTEUR | Publier le planning | Notification push reçue par les employés (mock) |

### 5.4 Critères d'acceptance Module 2

- [ ] Drag-and-drop opérationnel sur tablette (touch events)
- [ ] Conflit horaire détecté et bloqué avant sauvegarde
- [ ] Notification push reçue < 30 secondes
- [ ] Planning hebdomadaire 50 employés chargé < 2 secondes

---

## 6. Module 3 — Gestion des enfants et des places

**Ticket :** AKZ-12

### 6.1 Tests unitaires — Ratios réglementaires (priorité maximale)

| ID | Scénario | Résultat attendu |
|----|----------|-----------------|
| U-EN-01 | 5 enfants < 6 mois, 1 adulte | Ratio OK (limite exacte) |
| U-EN-02 | 6 enfants < 6 mois, 1 adulte | Ratio DÉPASSÉ — alerte |
| U-EN-03 | 8 enfants > 18 mois, 1 adulte | Ratio OK (limite exacte) |
| U-EN-04 | 9 enfants > 18 mois, 1 adulte | Ratio DÉPASSÉ — alerte |
| U-EN-05 | Groupe mixte : 3 (<6m) + 5 (>18m), 2 adultes | Calcul pondéré correct |
| U-EN-06 | Groupe global structure : moyenne > 6 enfants/adulte | Alerte globale |
| U-EN-07 | 0 adulte présent | Ratio infini — alerte critique |
| U-EN-08 | Enfant avec allergie — validation champ | Champ allergies obligatoire si `aAllergies: true` |
| U-EN-09 | Personne autorisée non listée tente retrait | Refus avec motif |

### 6.2 Tests d'intégration (`enfants.integration.spec.ts`)

| ID | Endpoint | Scénario | Attente |
|----|----------|----------|---------|
| I-EN-01 | `POST /enfants` | Profil complet avec allergies | 201, données médicales chiffrées en BDD |
| I-EN-02 | `POST /enfants/:id/pointages` | Pointage entrée | Ratio recalculé, alerte si dépassement < 1s |
| I-EN-03 | `POST /enfants` | Groupe à capacité max | 422 avec message "capacité atteinte" |
| I-EN-04 | `GET /enfants/:id/medical-info` | Token PARENT | 403 (réservé DIRECTEUR/médecin) |
| I-EN-05 | `DELETE /enfants/:id` | Soft-delete RGPD | Données PII anonymisées en cascade |
| I-EN-06 | `GET /enfants/:id/medical-info` | Token DIRECTEUR | 200, données déchiffrées correctement |

### 6.3 Tests RGPD spécifiques

| ID | Test | Attente |
|----|------|---------|
| R-EN-01 | Données médicales en base | Colonne `infos_medicales` chiffrée (pgcrypto) |
| R-EN-02 | Accès médical — audit trail | Entrée `audit_log` créée à chaque accès |
| R-EN-03 | Suppression enfant | Aucune trace PII dans `audit_log` après purge |
| R-EN-04 | Export présences | Pas de numéro SS ou info médicale dans l'export |
| R-EN-05 | Logs API | Grep sur logs — 0 occurrence d'emails ou noms d'enfants |

### 6.4 Tests E2E (`module3-enfants.spec.ts`)

| ID | Rôle | Scénario | Critères |
|----|------|----------|---------|
| E-EN-01 | DIRECTEUR | Créer profil enfant complet | Sauvegarde OK, info médicale non visible par PARENT |
| E-EN-02 | EDUCATEUR | Pointer arrivées de 5 enfants | Ratio affiché en temps réel, alerte au 6e |
| E-EN-03 | DIRECTEUR | Supprimer profil enfant | Confirmation, profil disparu, export sans PII |

### 6.5 Critères d'acceptance Module 3

- [ ] Ratio recalculé < 1 seconde après chaque pointage
- [ ] Alerte ratio visible dans la vue planning < 5 secondes
- [ ] Données médicales chiffrées au repos (vérification schéma Prisma + pgcrypto)
- [ ] Suppression profil enfant sans traces PII dans les exports

---

## 7. Module 4 — Portail Parents

**Ticket :** AKZ-13

### 7.1 Tests unitaires (`parents.service.spec.ts`)

| ID | Scénario | Résultat attendu |
|----|----------|-----------------|
| U-PA-01 | Inscription enfant — pièces jointes manquantes | `BadRequestException` (vaccins obligatoires) |
| U-PA-02 | Réservation créneau disponible | Réservation créée, capacité décrémentée |
| U-PA-03 | Réservation créneau complet | `UnprocessableEntityException` |
| U-PA-04 | Annulation réservation > 48h avant | Annulation OK, capacité incrémentée |
| U-PA-05 | Annulation < 24h avant | Refus avec message politique annulation |
| U-PA-06 | URL signée document | Expiration à 15 min, signature valide |
| U-PA-07 | Token refresh — rotation | Ancien token invalidé |

### 7.2 Tests d'intégration (`parents.integration.spec.ts`)

| ID | Endpoint | Scénario | Attente |
|----|----------|----------|---------|
| I-PA-01 | `POST /parents/enroll` | Inscription complète | 201, dossier créé côté admin |
| I-PA-02 | `POST /parents/bookings` | Créneau disponible | 201, capacité décrémentée |
| I-PA-03 | `GET /documents/:id/download` | URL signée | 200, URL expire dans 15 min |
| I-PA-04 | `GET /documents/:id/download` | Token d'un autre parent | 403 (IDOR protection) |
| I-PA-05 | `POST /parents/messages` | Envoi message | 201, notification créée pour l'équipe |

### 7.3 Tests E2E (`module4-parents.spec.ts`)

| ID | Device | Scénario | Critères |
|----|--------|----------|---------|
| E-PA-01 | iPhone 14 | Inscription complète depuis zéro | Parcours < 5 min (happy path) |
| E-PA-02 | Pixel 7 | Envoyer message, recevoir réponse push | Notification push visible < 1 min |
| E-PA-03 | Desktop Chrome | Modifier une réservation | Modification visible immédiatement |
| E-PA-04 | iPhone 14 (offline) | Consulter planning en cache | Planning affiché sans réseau |
| E-PA-05 | Android | Deep link depuis notification push | Ouverture sur la bonne section de l'app |

### 7.4 Critères d'acceptance Module 4

- [ ] Parcours inscription complet < 5 minutes (happy path)
- [ ] Compatible iOS 16+ et Android 12+
- [ ] Téléchargement document < 3 secondes (réseau 4G simulé)
- [ ] Consentement parental collecté et stocké avec horodatage

---

## 8. Module 5 — Alertes & Rapports

**Ticket :** AKZ-14

### 8.1 Tests unitaires (`alertes.service.spec.ts`)

| ID | Scénario | Résultat attendu |
|----|----------|-----------------|
| U-AL-01 | Ratio atteint — seuil configurable | Alerte générée avec niveau CRITIQUE |
| U-AL-02 | Contrat expiration dans 30j | Alerte EXPIRATION créée |
| U-AL-03 | Calcul taux remplissage | Formule `(enfants_présents / capacité_max) × 100` |
| U-AL-04 | Calcul taux absentéisme | Formule correcte sur la période |
| U-AL-05 | Export PDF rapport RH | Structure correcte (colonnes attendues) |
| U-AL-06 | Pagination rapport > 1000 lignes | Pagination correcte, pas de perte de données |

### 8.2 Tests d'intégration (`alertes.integration.spec.ts`)

| ID | Endpoint | Scénario | Attente |
|----|----------|----------|---------|
| I-AL-01 | Event ratio dépassé | Pointage déclencheur | Alerte en base < 1s, notification manager |
| I-AL-02 | `GET /reports/hr?period=2024-07` | Période valide | Rapport complet (toutes colonnes) en < 10s |
| I-AL-03 | `GET /reports/billing/export?format=pdf` | Rapport mensuel | PDF valide, non corrompu |
| I-AL-04 | `GET /reports/hr/export?format=xlsx` | 1 an, 500 enfants | Export complet < 30s |
| I-AL-05 | `GET /dashboard/kpis` | Données du jour | Réponse < 3s, toutes métriques présentes |

### 8.3 Tests E2E (`module5-alertes.spec.ts`)

| ID | Rôle | Scénario | Critères |
|----|------|----------|---------|
| E-AL-01 | DIRECTEUR (desktop) | Ouvrir dashboard → voir KPIs du jour | Chargement < 3s |
| E-AL-02 | DIRECTEUR | Générer rapport mensuel présences → export Excel | Fichier téléchargé, données correctes |
| E-AL-03 | DIRECTEUR (mobile) | Recevoir alerte sous-effectif → consulter → affecter remplaçant | Alerte visible, action complète |

### 8.4 Critères d'acceptance Module 5

- [ ] Toutes les alertes réglementaires déclenchées < 10 secondes
- [ ] Export PDF rapport mensuel conforme au template réglementaire
- [ ] Dashboard rechargé < 3 secondes (données du jour)
- [ ] Export Excel 1 an de données < 30 secondes

---

## 9. Tests transversaux

### 9.1 Conformité RGPD (cross-modules)

| ID | Test | Priorité | Fréquence |
|----|------|----------|-----------|
| RG-01 | Aucune PII dans les logs applicatifs (grep automatisé) | Critique | Chaque PR |
| RG-02 | Chiffrement colonnes sensibles au repos (pgcrypto) | Critique | Chaque PR |
| RG-03 | Audit trail pour tous les accès données médicales | Critique | Intégration |
| RG-04 | Droit à l'effacement — cascade complète sans traces PII | Haute | Intégration |
| RG-05 | Minimisation des données dans les exports | Haute | Intégration |
| RG-06 | Politique de rétention automatique (suppression > 5 ans) | Moyenne | Staging |
| RG-07 | Consentement horodaté consultable | Haute | Intégration |
| RG-08 | Logs d'audit consultables uniquement par ADMIN/DPO | Haute | Intégration |

### 9.2 Compatibilité cross-platform

| Plateforme | Cible | Priorité |
|------------|-------|----------|
| Desktop Chrome 120+ | Windows + macOS | Critique |
| Desktop Firefox 120+ | Windows + macOS | Critique |
| Desktop Safari (macOS) | macOS Sequoia | Haute |
| Desktop Edge 120+ | Windows | Haute |
| Mobile iOS Safari | iPhone 12+, iOS 16+ | Critique |
| Mobile Android Chrome | Android 12+, Pixel/Samsung | Critique |
| Tablette iPad Safari | iPad Pro, iPadOS 16+ | Haute |
| PWA installée iOS | iOS 16+ | Moyenne |
| PWA installée Android | Android 12+ | Moyenne |

### 9.3 Tests de sécurité

| ID | Test | Niveau | Outil |
|----|------|--------|-------|
| SEC-01 | RBAC : 401 sans token sur tous les endpoints | Critique | Supertest |
| SEC-02 | RBAC : 403 avec rôle insuffisant | Critique | Supertest |
| SEC-03 | IDOR : isolation multi-tenant (autre structure) | Critique | Supertest |
| SEC-04 | XSS dans champs texte libres (messagerie, notes) | Haute | Supertest + Playwright |
| SEC-05 | Injection SQL sur champs de recherche | Haute | Supertest |
| SEC-06 | JWT expiré → 401 | Critique | Supertest |
| SEC-07 | Refresh token révoqué → 401 | Critique | Intégration |
| SEC-08 | Rate limiting : > 100 req/min → 429 | Haute | Intégration |
| SEC-09 | Upload fichier malveillant (non PDF/image) | Haute | Intégration |

### 9.4 Tests de performance

| ID | Scénario | Outil | Cible |
|----|----------|-------|-------|
| PERF-01 | 100 utilisateurs simultanés sur API REST | Artillery | P95 < 500 ms |
| PERF-02 | Calcul ratio après pointage | Test unitaire chronométré | < 1s |
| PERF-03 | Chargement planning 50 employés, 6 semaines | Playwright trace | < 3s |
| PERF-04 | Rapport annuel 500 enfants | Test d'intégration | < 30s |
| PERF-05 | Export Excel 200 employés | Test d'intégration | < 10s |
| PERF-06 | Dashboard KPIs (données du jour) | Playwright trace | < 3s |

---

## 10. Priorisation et calendrier d'exécution

### 10.1 Ordre d'exécution par dépendance

```
Sprint N — Code livré module X
  └─► Tests unitaires module X (immédiat, en CI)
      └─► Tests intégration API module X (CI nightly)
          └─► Tests E2E smoke web module X (CI nightly)
              └─► Tests E2E mobile module X (staging, avant release)
                  └─► Tests RGPD transversaux (staging, avant release)
                      └─► Tests de charge + sécurité (preprod, avant MEP)
```

### 10.2 Matrice de priorisation

| Module | Tests unitaires | Tests intégration | Tests E2E web | Tests E2E mobile | RGPD |
|--------|----------------|-------------------|---------------|-----------------|------|
| Module `ratios` (commun) | **Priorité 0** | **Priorité 0** | — | — | — |
| Module 1 (RH) | P1 | P1 | P2 | P3 | P2 |
| Module 3 (Enfants) | P1 | P1 | P2 | P3 | **P1** |
| Module 2 (Plannings) | P1 | P2 | P2 | P2 | P3 |
| Module 4 (Parents) | P2 | P2 | P2 | **P1** | P2 |
| Module 5 (Alertes) | P2 | P2 | P3 | P3 | P3 |
| Auth/RBAC (transversal) | P1 | **P0** | P2 | P3 | P2 |

### 10.3 Critères de blocage release

Les releases sont bloquées si :

1. Un test unitaire échoue en CI
2. Un test d'intégration échoue en CI
3. Un test E2E critique (smoke tests parcours) échoue en staging
4. La couverture unitaire globale < 80 % ou module `ratios` < 95 %
5. Un test RGPD critique (RG-01 à RG-04) échoue
6. Un test de sécurité critique (SEC-01 à SEC-03, SEC-06) échoue

---

## 11. Critères d'acceptance globaux (DoD)

### 11.1 Definition of Done — livraison module

- [ ] Couverture unitaire ≥ 80 % sur les fichiers du module
- [ ] Module `ratios` : couverture ≥ 95 %
- [ ] 0 test unitaire ou d'intégration en échec
- [ ] Tous les scénarios E2E smoke passing en staging
- [ ] Audit RGPD : 0 fuite PII identifiée (tests RG-01 à RG-04)
- [ ] Ratios réglementaires calculés correctement (100 % cas de test U-EN-01 à U-EN-07)
- [ ] Aucun bug bloquant ou critique ouvert

### 11.2 Definition of Done — release

Tout ce qui est dans le DoD module, plus :

- [ ] Tests cross-platform passants sur toutes les plateformes critiques (9.2)
- [ ] Tests de performance : P95 API < 500 ms sous 100 utilisateurs
- [ ] Tests de sécurité critiques passants (SEC-01 à SEC-03, SEC-06)
- [ ] Rapport de test complet disponible (couverture, résultats E2E, rapport charges)
- [ ] Validation manuelle QA en preprod sur les parcours critiques
- [ ] Zéro dette technique bloquante en suspens

---

## 12. Risques et dépendances

### 12.1 Dépendances

| Dépendance | Impact | Mitigation |
|------------|--------|-----------|
| Livraison code modules AKZ-10 à AKZ-14 | Bloque exécution des tests | Tests commencent dès le premier module livré |
| Setup PostgreSQL de test en CI | Bloque tests intégration | Docker service dans GitHub Actions (inclus dans CI) |
| Accès dispositifs iOS réels pour E2E | Bloque tests iOS natifs | Playwright iPhone emulation pour phase 1 ; Browserstack pour validation |
| Infrastructure staging | Bloque tests E2E staging | Configurer via docker-compose.staging.yml en même temps que dev |

### 12.2 Risques QA

| Risque | Probabilité | Impact | Plan de mitigation |
|--------|-------------|--------|--------------------|
| Tests flaky sur drag-and-drop (timing) | Haute | Moyenne | Playwright `waitForEvent`, retry CI = 2 |
| Performances ratios dégradées sous charge | Moyenne | Critique | Benchmark unitaire chronométré, test de charge dès M3 livré |
| Fuite PII dans logs difficile à détecter | Faible | Critique | Grep automatisé sur logs en CI (RG-01) |
| Couverture module `ratios` < 95 % | Faible | Critique | Gate CI bloquant, revue manuelle systématique |
| Incompatibilité PWA iOS Safari | Moyenne | Haute | Tests Playwright WebKit dès le développement PWA |
