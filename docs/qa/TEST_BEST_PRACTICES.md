# KidCare Manager — Test Best Practices

**Version :** 1.0  
**Date :** 2026-04-16  
**Auteur :** Agent QA  
**Stack :** NestJS 10 (TypeScript) · Jest · Supertest · Playwright · PostgreSQL · Redis

---

## Table des matières

1. [Principes généraux](#1-principes-généraux)
2. [Tests Unitaires](#2-tests-unitaires)
3. [Tests d'Intégration](#3-tests-dintégration)
4. [Tests End-to-End (Système)](#4-tests-end-to-end-système)
5. [Tests RGPD & Sécurité](#5-tests-rgpd--sécurité)
6. [Tests de Performance](#6-tests-de-performance)
7. [Organisation et conventions](#7-organisation-et-conventions)
8. [CI/CD & Gates de qualité](#8-cicd--gates-de-qualité)

---

## 1. Principes généraux

### 1.1 La pyramide de tests

```
         /\
        /E2E\          ~10 % — lents, coûteux, fragiles
       /------\
      /Intégrn \       ~30 % — API + base de données
     /----------\
    / Unitaires  \     ~60 % — rapides, isolés, fiables
   /--------------\
```

Respecter la pyramide évite la "glace de test" (trop d'E2E, peu d'unitaires), source de suites lentes et d'incertitudes sur l'origine des pannes.

### 1.2 F.I.R.S.T.

| Lettre | Critère | En pratique |
|--------|---------|-------------|
| **F**ast | Rapide | Les unitaires < 1 s/fichier, intégration < 10 s/suite |
| **I**solated | Isolé | Chaque test peut tourner seul, sans ordre imposé |
| **R**epeatable | Reproductible | Même résultat en local, CI, staging |
| **S**elf-validating | Auto-validant | Pass/fail sans inspection manuelle |
| **T**imely | Opportun | Écrits avant ou en même temps que le code de prod |

### 1.3 Règle AAA (Arrange – Act – Assert)

```typescript
it('approuve un congé et déduit le solde', async () => {
  // Arrange
  const conge = { id: 'cng-1', type: TypeConge.CONGE_ANNUEL, nombreJours: 5 };
  prisma.conge.findUnique.mockResolvedValue(conge);
  prisma.soldeConge.updateMany.mockResolvedValue({ count: 1 });

  // Act
  await service.updateStatutConge('cng-1', { statut: StatutConge.APPROUVE }, 'user-id');

  // Assert
  expect(prisma.soldeConge.updateMany).toHaveBeenCalledWith(
    expect.objectContaining({ data: { pris: { increment: 5 } } }),
  );
});
```

### 1.4 Un seul comportement par test

Chaque `it()` vérifie **un seul comportement observable**. Si le titre du test contient « et », envisagez de le découper.

---

## 2. Tests Unitaires

### 2.1 Outillage

| Outil | Usage |
|-------|-------|
| `jest` (v29) | Runner + assertions |
| `ts-jest` | Compilation TypeScript à la volée |
| `@nestjs/testing` | Création du module NestJS en isolation |
| `jest.fn()` / `jest.spyOn()` | Mocks et espions |

### 2.2 Scope et responsabilité

- **Ce qu'on teste :** la logique métier des `*Service`, les fonctions utilitaires (calcul ratios, calcul jours ouvrés, génération PDF…), les DTOs (class-validator).
- **Ce qu'on ne teste pas** dans les unitaires : accès réel à la BDD, HTTP, WebSocket, filesystem.
- **Règle d'or :** si votre test nécessite un vrai `PrismaClient`, c'est un test d'intégration.

### 2.3 Mocking de Prisma

Créer une **factory de mock** pour éviter la duplication :

```typescript
// test/helpers/prisma.mock.ts
export const makePrismaMock = () => ({
  employe: {
    create: jest.fn(),
    findMany: jest.fn(),
    findFirst: jest.fn(),
    update: jest.fn(),
    updateMany: jest.fn(),
  },
  // ... autres modèles
  $transaction: jest.fn((ops: unknown[]) => Promise.all(ops)),
});
```

Réinitialiser les mocks dans `beforeEach` pour éviter les contaminations :

```typescript
beforeEach(() => {
  prisma = makePrismaMock();
  jest.clearAllMocks(); // reset compteurs et implémentations
});
```

### 2.4 Nommage des tests

```
describe('NomDuService', () => {
  describe('nomDeLaMethode', () => {
    it('[contexte] — [attendu]', () => { ... });
  });
});
```

Exemples :
- `it('email déjà existant dans la structure — lève ConflictException')`
- `it('date fin < date début — lève BadRequestException')`
- `it('solde CA suffisant — crée le congé et déduit le solde')`

### 2.5 Couverture cible

| Module | Cible couverture lignes | Seuil bloquant CI |
|--------|------------------------|-------------------|
| `rh/rh.service.ts` | ≥ 90 % | 80 % |
| `plannings/plannings.service.ts` | ≥ 85 % | 80 % |
| `enfants/enfants.service.ts` | ≥ 90 % | 80 % |
| `parents/parents.service.ts` | ≥ 85 % | 80 % |
| `alertes/alertes.service.ts` | ≥ 85 % | 80 % |
| `common/ratios/` | **100 %** | 95 % |
| `common/auth/` | ≥ 90 % | 85 % |

Le module `ratios` est réglementaire : toute régression peut entraîner une non-conformité légale, d'où la cible à 100 %.

### 2.6 Cas limites à toujours couvrir

- Entrée vide / `null` / `undefined`
- Dépassement de bornes (solde congé = 0, capacité groupe = 0)
- Transition d'états invalides (congé déjà approuvé → refuser à nouveau)
- Dates limites : veille/lendemain d'expiration, passages d'année

---

## 3. Tests d'Intégration

### 3.1 Outillage

| Outil | Usage |
|-------|-------|
| `supertest` | Requêtes HTTP sur l'app NestJS en mémoire |
| `@nestjs/testing` | `createTestingModule()` avec vraies dépendances |
| PostgreSQL de test | Base isolée, remise à zéro entre les suites |
| `jest-each` | Tests paramétrés sur plusieurs jeux de données |

### 3.2 Base de données de test

**Ne jamais tester contre la base de développement.** Utiliser une base dédiée :

```bash
# .env.test
DATABASE_URL="postgresql://kidcare:kidcare@localhost:5432/kidcare_test"
REDIS_URL="redis://localhost:6379/1"  # DB Redis isolée
```

Stratégie de reset entre les suites :

```typescript
// test/helpers/db.helper.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({ datasources: { db: { url: process.env.DATABASE_URL } } });

export async function clearDatabase() {
  // Vider dans l'ordre inverse des contraintes FK
  await prisma.auditLog.deleteMany();
  await prisma.document.deleteMany();
  await prisma.conge.deleteMany();
  await prisma.soldeConge.deleteMany();
  await prisma.contrat.deleteMany();
  await prisma.qualification.deleteMany();
  await prisma.employe.deleteMany();
  // ... autres tables
}
```

Utiliser `beforeAll` pour monter l'app, `afterEach` pour nettoyer les données :

```typescript
let app: INestApplication;

beforeAll(async () => {
  const module = await Test.createTestingModule({ imports: [AppModule] }).compile();
  app = module.createNestApplication();
  await app.init();
});

afterEach(async () => {
  await clearDatabase();
});

afterAll(async () => {
  await app.close();
});
```

### 3.3 Structure et nommage des fichiers

```
backend/
  src/
    modules/
      rh/
        rh.service.spec.ts          # Tests unitaires
      plannings/
        plannings.service.spec.ts
  test/
    integration/
      rh.integration.spec.ts        # Tests d'intégration
      plannings.integration.spec.ts
      enfants.integration.spec.ts
      parents.integration.spec.ts
      alertes.integration.spec.ts
    e2e/
      rh.e2e.spec.ts
    helpers/
      db.helper.ts
      auth.helper.ts                # Génération de tokens JWT de test
    jest-integration.json
    jest-e2e.json
```

### 3.4 Helpers d'authentification

Chaque test d'intégration doit s'authentifier avec le rôle approprié :

```typescript
// test/helpers/auth.helper.ts
import * as jwt from 'jsonwebtoken';

export function makeToken(role: 'ADMIN' | 'DIRECTEUR' | 'EDUCATEUR' | 'PARENT', structureId = 'struct-1') {
  return jwt.sign(
    { sub: `test-${role.toLowerCase()}`, role, structureId },
    process.env.JWT_SECRET,
    { expiresIn: '1h' },
  );
}
```

### 3.5 Exemples de patterns d'intégration

**Test d'un endpoint POST + GET :**

```typescript
it('POST /rh/employes → crée l\'employé et le retrouve via GET', async () => {
  const token = makeToken('DIRECTEUR');
  const dto = { nom: 'Martin', prenom: 'Paul', email: 'paul@test.fr', dateEmbauche: '2024-01-01', poste: 'AUX', structureId: 'struct-1' };

  const created = await request(app.getHttpServer())
    .post('/rh/employes')
    .set('Authorization', `Bearer ${token}`)
    .send(dto)
    .expect(201);

  const fetched = await request(app.getHttpServer())
    .get(`/rh/employes/${created.body.id}`)
    .set('Authorization', `Bearer ${token}`)
    .expect(200);

  expect(fetched.body.email).toBe(dto.email);
});
```

**Test de conflit HTTP 409 :**

```typescript
it('POST /plannings/shifts — 409 si conflit horaire', async () => {
  // Pré-requis : créer un shift existant
  await createShift(app, { employeId: 'emp-1', debut: '2024-07-01T08:00:00Z', fin: '2024-07-01T16:00:00Z' });

  // Shift qui chevauche
  await request(app.getHttpServer())
    .post('/plannings/shifts')
    .set('Authorization', `Bearer ${makeToken('DIRECTEUR')}`)
    .send({ employeId: 'emp-1', debut: '2024-07-01T14:00:00Z', fin: '2024-07-01T22:00:00Z' })
    .expect(409);
});
```

### 3.6 Ne pas tester les contrats d'infrastructure

Les tests d'intégration vérifient le **comportement observable de l'API** (codes HTTP, corps de réponse, effets en base), pas les détails d'implémentation internes (requêtes SQL spécifiques, nombre d'appels Prisma).

---

## 4. Tests End-to-End (Système)

### 4.1 Outillage

| Outil | Usage |
|-------|-------|
| `playwright` (v1.40+) | Tests E2E web (Chrome, Firefox, WebKit) |
| Playwright Mobile emulation | Tests responsive + PWA |
| `@playwright/test` | Runner intégré avec fixtures et rapports |

### 4.2 Scope des tests E2E

Les E2E couvrent les **parcours utilisateurs critiques** — ils ne remplacent pas les tests d'intégration :

- Connexion et déconnexion (tous les rôles)
- Parcours "happy path" par module (voir section Scénarios)
- Cas d'erreur visibles dans l'UI (formulaires invalides, accès refusé)
- Comportement mobile (viewport < 768 px, touch events)
- PWA : installation, fonctionnement offline partiel

### 4.3 Configuration Playwright

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  timeout: 30_000,
  retries: process.env.CI ? 2 : 0,
  reporter: [['html', { open: 'never' }], ['junit', { outputFile: 'reports/e2e-results.xml' }]],
  use: {
    baseURL: process.env.E2E_BASE_URL ?? 'http://localhost:5173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'Desktop Chrome', use: { ...devices['Desktop Chrome'] } },
    { name: 'Desktop Firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'Desktop Safari', use: { ...devices['Desktop Safari'] } },
    { name: 'Mobile iOS', use: { ...devices['iPhone 14'] } },
    { name: 'Mobile Android', use: { ...devices['Pixel 7'] } },
    { name: 'Tablet iPad', use: { ...devices['iPad Pro'] } },
  ],
});
```

### 4.4 Page Object Model (POM)

Chaque page ou section fonctionnelle est encapsulée dans un objet :

```typescript
// tests/e2e/pages/employe.page.ts
export class EmployePage {
  constructor(private page: Page) {}

  async navigateTo() {
    await this.page.goto('/rh/employes');
  }

  async createEmploye(data: EmployeFormData) {
    await this.page.getByRole('button', { name: 'Nouvel employé' }).click();
    await this.page.getByLabel('Nom').fill(data.nom);
    await this.page.getByLabel('Prénom').fill(data.prenom);
    await this.page.getByLabel('Email').fill(data.email);
    await this.page.getByRole('button', { name: 'Enregistrer' }).click();
  }

  async expectEmployeVisible(nom: string) {
    await expect(this.page.getByText(nom)).toBeVisible();
  }
}
```

### 4.5 Fixtures et état partagé

Utiliser les fixtures Playwright pour l'authentification :

```typescript
// tests/e2e/fixtures/auth.fixture.ts
export const test = base.extend<{ loginAs: (role: string) => Promise<void> }>({
  loginAs: async ({ page }, use) => {
    await use(async (role) => {
      await page.goto('/login');
      await page.getByLabel('Email').fill(`test-${role}@kidcare.fr`);
      await page.getByLabel('Mot de passe').fill('TestPassword!1');
      await page.getByRole('button', { name: 'Connexion' }).click();
      await page.waitForURL('/dashboard');
    });
  },
});
```

### 4.6 Scénarios à couvrir par module

**Module 1 (RH) :**
1. Manager crée un employé, uploade un contrat, vérifie que l'alerte d'expiration apparaît à J-30
2. RH exporte la liste des employés en Excel — fichier téléchargé, colonnes correctes

**Module 2 (Plannings) :**
1. Manager crée un planning semaine par drag-and-drop, publie
2. Employé (mobile) consulte son planning, soumet une demande de congé, reçoit notification

**Module 3 (Enfants) :**
1. Directrice crée un profil enfant avec informations médicales, affecte à un groupe
2. Pointage successif de 5 enfants → alerte ratio visible immédiatement

**Module 4 (Portail Parents) :**
1. Parent (iOS) s'inscrit, ajoute un enfant, réserve un créneau, télécharge une facture
2. Parent envoie un message, l'équipe répond, parent reçoit une notification push

**Module 5 (Alertes) :**
1. Dashboard KPIs s'affiche en < 3 secondes
2. Manager génère un rapport mensuel présences, l'exporte en Excel

### 4.7 Stabilité des sélecteurs

Privilegier dans l'ordre :

1. `data-testid="..."` attributs dédiés au testing
2. `getByRole()` (ARIA) — ex : `getByRole('button', { name: 'Enregistrer' })`
3. `getByLabel()`, `getByPlaceholder()`
4. **Éviter :** classes CSS, sélecteurs nth-child, XPath complexes

---

## 5. Tests RGPD & Sécurité

### 5.1 Tests RGPD obligatoires

Ces tests sont **bloquants** pour la mise en production :

| Test | Outil | Fréquence |
|------|-------|-----------|
| Aucune PII dans les logs applicatifs | grep logs + assertions API | Chaque PR |
| Données médicales chiffrées au repos | Vérification pgcrypto + schéma Prisma | Chaque PR |
| Audit trail sur accès données sensibles | Requête `audit_log` post-action | Intégration |
| Droit à l'effacement — cascade complète | Test d'intégration + assertions BDD | Intégration |
| Accès documents limité au propriétaire | Test IDOR en intégration | Intégration |
| Consentements horodatés et stockés | Assert champ `consentAt` non null | Intégration |

### 5.2 Tests de sécurité

À inclure dans les tests d'intégration pour chaque endpoint exposé :

```typescript
// Vérifier l'IDOR : parent A ne doit pas voir les docs du parent B
it('GET /documents/:id — 403 si l\'utilisateur n\'est pas propriétaire', async () => {
  const tokenParentB = makeToken('PARENT', { enfantId: 'enfant-b' });
  await request(app.getHttpServer())
    .get(`/documents/${documentDeEnfantA}`)
    .set('Authorization', `Bearer ${tokenParentB}`)
    .expect(403);
});
```

**Checklist RBAC à tester pour chaque endpoint sensible :**

- [ ] Sans token → 401
- [ ] Token expiré → 401
- [ ] Token valide mais rôle insuffisant → 403
- [ ] Token valide, rôle correct, mauvaise structure → 403 (isolation multi-tenant)

### 5.3 Injection et XSS

Pour les champs texte libres (messagerie, notes médicales, commentaires) :

```typescript
const xssPayloads = ['<script>alert(1)</script>', '"><img src=x onerror=alert(1)>', 'javascript:alert(1)'];

for (const payload of xssPayloads) {
  it(`XSS — champ message avec payload: ${payload}`, async () => {
    const response = await request(app.getHttpServer())
      .post('/parents/messages')
      .send({ contenu: payload })
      .set('Authorization', `Bearer ${makeToken('PARENT')}`);

    // Le payload doit être stocké tel quel (échappement côté rendu, pas stockage)
    // mais ne doit jamais être reflété sans échappement dans une réponse JSON
    expect(response.body.contenu).not.toContain('<script>');
  });
}
```

---

## 6. Tests de Performance

### 6.1 Benchmarks cibles

| Scénario | Cible P95 | Outil |
|----------|-----------|-------|
| API REST sous 100 utilisateurs simultanés | < 500 ms | k6 / Artillery |
| Chargement planning 50 employés, 6 semaines | < 3 s | Playwright trace |
| Calcul ratio après pointage | < 1 s | Test unitaire chronométré |
| Génération rapport annuel 500 enfants | < 30 s | Test d'intégration |
| Export Excel 200 employés | < 10 s | Test d'intégration |

### 6.2 Test de charge basique avec Artillery

```yaml
# test/performance/api-load.yml
config:
  target: "http://localhost:3000"
  phases:
    - duration: 60
      arrivalRate: 10
      rampTo: 100
      name: "Montée en charge"
  defaults:
    headers:
      Authorization: "Bearer {{ $env.LOAD_TEST_TOKEN }}"

scenarios:
  - name: "Consultation planning"
    flow:
      - get:
          url: "/plannings/shifts?semaine=2024-W28"
          expect:
            - statusCode: 200
            - maxResponseTime: 500
```

---

## 7. Organisation et conventions

### 7.1 Structure des dossiers

```
backend/
  src/
    modules/
      rh/
        rh.service.spec.ts          # Unitaires co-localisés
        rh.controller.spec.ts
  test/
    integration/
      rh.integration.spec.ts
      plannings.integration.spec.ts
      enfants.integration.spec.ts
      parents.integration.spec.ts
      alertes.integration.spec.ts
      ratios.integration.spec.ts    # Critique — 100 % cible
    e2e/
      fixtures/
        auth.fixture.ts
        seed.fixture.ts
      pages/
        employe.page.ts
        planning.page.ts
        enfant.page.ts
        parent.page.ts
        dashboard.page.ts
      specs/
        module1-rh.spec.ts
        module2-plannings.spec.ts
        module3-enfants.spec.ts
        module4-parents.spec.ts
        module5-alertes.spec.ts
        rgpd-transversal.spec.ts
    helpers/
      db.helper.ts
      auth.helper.ts
      seed.helper.ts
    performance/
      api-load.yml
    jest-integration.json
    jest-e2e.json

frontend/
  src/
    components/
      __tests__/                    # Unitaires React (Vitest)
  tests/
    e2e/                            # Playwright (partagé avec backend ou séparé)
```

### 7.2 Configuration Jest par niveau

**`jest.config.ts` (racine — unitaires) :**
```json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": "src",
  "testRegex": ".*\\.spec\\.ts$",
  "transform": { "^.+\\.(t|j)s$": "ts-jest" },
  "collectCoverageFrom": ["**/*.(t|j)s", "!**/node_modules/**", "!**/*.dto.ts", "!**/main.ts"],
  "coverageDirectory": "../coverage",
  "coverageThresholds": {
    "global": { "branches": 80, "functions": 80, "lines": 80, "statements": 80 }
  },
  "testEnvironment": "node"
}
```

**`test/jest-integration.json` :**
```json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": "..",
  "testMatch": ["**/test/integration/**/*.spec.ts"],
  "transform": { "^.+\\.(t|j)s$": "ts-jest" },
  "testEnvironment": "node",
  "globalSetup": "./test/helpers/global-setup.ts",
  "globalTeardown": "./test/helpers/global-teardown.ts",
  "testTimeout": 30000
}
```

### 7.3 Variables d'environnement de test

```bash
# .env.test
NODE_ENV=test
DATABASE_URL="postgresql://kidcare:kidcare@localhost:5432/kidcare_test"
REDIS_URL="redis://localhost:6379/1"
JWT_SECRET="test-secret-not-for-production"
JWT_EXPIRES_IN="1h"
REFRESH_TOKEN_EXPIRES_IN="7d"
```

Ne jamais commiter `.env.test` avec de vraies clés. Utiliser `.env.test.example` pour le template.

### 7.4 Scripts npm

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:integration": "jest --config ./test/jest-integration.json",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:all": "npm run test && npm run test:integration && npm run test:e2e"
  }
}
```

---

## 8. CI/CD & Gates de qualité

### 8.1 Pipeline GitHub Actions

```yaml
# .github/workflows/ci.yml (extrait section tests)
jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run test:cov
      - name: Upload coverage
        uses: codecov/codecov-action@v4

  integration-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_DB: kidcare_test, POSTGRES_USER: kidcare, POSTGRES_PASSWORD: kidcare }
        options: --health-cmd pg_isready --health-interval 10s
      redis:
        image: redis:7
        options: --health-cmd "redis-cli ping" --health-interval 10s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npx prisma migrate deploy
        env: { DATABASE_URL: "postgresql://kidcare:kidcare@localhost:5432/kidcare_test" }
      - run: npm run test:integration
        env:
          DATABASE_URL: "postgresql://kidcare:kidcare@localhost:5432/kidcare_test"
          REDIS_URL: "redis://localhost:6379/1"

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [unit-tests, integration-tests]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

### 8.2 Gates obligatoires (PR merge bloqué si)

| Gate | Seuil | Niveau |
|------|-------|--------|
| Couverture unitaire lignes | < 80 % | ERREUR |
| Couverture unitaire branches | < 80 % | ERREUR |
| Couverture module `ratios` | < 95 % | ERREUR |
| Tests unitaires en échec | 1 ou plus | ERREUR |
| Tests d'intégration en échec | 1 ou plus | ERREUR |
| Tests E2E smoke (critical paths) | 1 ou plus | ERREUR |
| Lint ESLint | 1 erreur ou plus | ERREUR |
| Build TypeScript | Erreur de compilation | ERREUR |

### 8.3 Métriques de qualité à suivre

- **Taux de flakiness** : ratio tests instables / tests totaux (cible < 2 %)
- **Durée suite unitaire** (cible < 60 s totaux)
- **Durée suite intégration** (cible < 5 min)
- **Durée suite E2E** (cible < 15 min)

### 8.4 Bonnes pratiques de maintenance

- **Ne jamais commiter un `.skip`** sans ticket associé
- **Ne jamais utiliser `jest.setTimeout`** en production sans justification commentée
- **Reviewer les tests comme le code de prod** : les tests faux négatifs sont pires que l'absence de tests
- **Revue régulière des tests flaky** : un test instable est supprimé ou corrigé sous 48h
- **Documenter les scénarios RGPD** : chaque test qui vérifie une exigence RGPD doit être annoté `// RGPD: Article X`
