# Schooly

<p align="center">
  <strong>La plateforme de gestion scolaire pensée pour les établissements d'Afrique de l'Ouest.</strong><br />
  Admissions · Élèves · Structure académique · Finance · Pédagogie · Portail parent · Trouvetou
</p>

<p align="center">
  <a href="https://schooly.refontiq.com">Application Schooly</a> ·
  <a href="https://github.com/refontiq-dotcom/schooly">Dépôt GitHub</a> ·
  <a href="https://portfolio.refontiq.com">Portfolio Refontiq</a>
</p>

<p align="center">
  <a href="https://github.com/refontiq-dotcom/schooly/actions/workflows/ci.yml">
    <img src="https://github.com/refontiq-dotcom/schooly/actions/workflows/ci.yml/badge.svg" alt="Schooly CI" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-149ECA?logo=react" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript" alt="TypeScript strict" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase" alt="Supabase PostgreSQL" />
</p>

---

## Présentation

**Schooly est une plateforme SaaS de gestion scolaire multi-établissements** développée par Refontiq. Elle centralise les opérations administratives, académiques et financières d'un établissement dans un environnement web unique, avec un portail distinct destiné aux parents.

Le produit est conçu pour les réalités des écoles de Côte d'Ivoire et d'Afrique de l'Ouest : inscriptions au guichet ou à distance, connectivité parfois instable, paiements en FCFA et coexistence des élèves affectés par l'État et des élèves inscrits à titre privé.

Schooly vise à remplacer les registres papier, les fichiers dispersés et les outils isolés par un système cohérent, traçable et accessible selon le rôle de chaque utilisateur.

> **En une phrase :** Schooly relie l'administration de l'école, le suivi de l'élève, les opérations financières et la relation avec les familles.

## Le problème auquel Schooly répond

La gestion d'un établissement mobilise plusieurs équipes et de nombreux processus qui doivent rester synchronisés :

- Le secrétariat doit traiter les nouvelles inscriptions, les réinscriptions et les dossiers reçus au guichet.
- La direction doit connaître les effectifs, les capacités des classes et l'organisation de l'année scolaire.
- La caisse doit suivre les paiements, les soldes et les mouvements de trésorerie.
- Les équipes pédagogiques doivent disposer d'un cadre commun pour le suivi des élèves.
- Les parents doivent pouvoir retrouver les informations scolaires utiles sans dépendre systématiquement d'un déplacement à l'école.
- Les établissements qui choisissent d'être visibles sur Trouvetou doivent pouvoir publier leurs informations et leurs disponibilités à partir de données cohérentes avec Schooly.

Schooly rassemble ces parcours autour d'une même base de données et d'une gestion des accès par établissement et par rôle.

## Fonctionnalités

Les éléments ci-dessous distinguent les fonctionnalités présentes dans la base de code publiée sur `main` des fonctionnalités encore décrites comme cible produit. Les travaux présents uniquement dans des Pull Requests non fusionnées ne sont pas présentés comme déjà livrés.

### 1. Admissions et inscriptions

Le parcours d'admission prend en compte les familles qui souhaitent effectuer leurs démarches en ligne comme celles qui préfèrent se rendre directement à l'établissement.

- Pré-inscription publique depuis un téléphone, sans obligation de créer un compte parent au préalable.
- Saisie directe au guichet par le secrétariat : le numérique ne constitue pas une condition d'accès à l'inscription.
- Formulaire guidé avec informations de l'élève, niveau souhaité, scolarité antérieure, type d'inscription, orientation et coordonnées du parent ou tuteur.
- Conservation d'un brouillon de saisie afin de limiter la perte d'informations en cas d'interruption.
- Code de suivi temporaire permettant au secrétariat de retrouver une demande.
- Vérification des places disponibles avant l'acceptation d'une inscription.
- Validation humaine du dossier au guichet, puis création du dossier élève et de son inscription.
- Réinscription simplifiée pour les familles déjà connues, avec reprise des informations existantes.
- Traçabilité du canal d'origine : formulaire de l'école, Trouvetou ou saisie au guichet.
- Normalisation des numéros de téléphone afin de limiter les doublons entre les différents canaux.

L'objectif est de faire converger les demandes en ligne et les inscriptions physiques vers un même dossier, sans imposer le parcours numérique aux familles.

### 2. Gestion des élèves et des dossiers

Schooly structure les informations autour de l'élève, de ses responsables et de ses inscriptions par année scolaire.

- Dossier élève et informations de scolarité.
- Rattachement aux parents ou tuteurs et conservation du contact d'urgence.
- Historique de scolarité antérieure et informations d'orientation.
- Gestion des inscriptions par établissement et année académique.
- Prise en compte des élèves affectés par l'État et des élèves inscrits à titre privé.
- Prévention des doublons lors des parcours d'inscription et de réinscription.

### 3. Structure académique

Le module de structure académique permet à l'établissement de configurer son organisation scolaire.

- Création et gestion des années académiques.
- Organisation des niveaux et des cycles.
- Création des classes, avec leur capacité d'accueil.
- Gestion des matières et de leurs coefficients.
- Affectations entre classes, matières et enseignants.
- Sélection transversale de l'année académique.
- Assistant de bascule d'année pour accompagner le passage d'une année scolaire à la suivante.

La capacité des classes alimente également le calcul des places disponibles utilisé dans les parcours d'admission et dans l'intégration avec Trouvetou.

### 4. Finance et gestion de caisse

Le socle financier couvre les opérations quotidiennes de l'établissement et distingue le suivi des paiements de la gestion des sessions de caisse.

- Paramétrage des frais et des échéances.
- Consultation des paiements et des soldes par inscription.
- Encaissements avec prise en compte de plusieurs modes de paiement.
- Gestion des références de paiement selon le moyen utilisé.
- Sessions de caisse, historique et clôture.
- Suivi des situations financières et des demandes de moratoire.
- Fonctions de facturation et de reporting partagées dans le package `@refontiq/billing`.

Les montants financiers sont manipulés en unités entières de FCFA afin d'éviter les erreurs liées aux nombres décimaux.

### 5. Pédagogie et vie scolaire

L'application administrative comprend des espaces dédiés au suivi pédagogique et à la vie scolaire :

- Espace pédagogique et suivi des activités de cours.
- Cahier de texte et devoirs.
- Présence et absences.
- Discipline et suivi des événements de vie scolaire.
- Espaces de gestion des notes et des bulletins.

Le moteur avancé d'évaluation — règles de calcul, pondérations, périodes, verrouillage des saisies, validation des décisions et versions des bulletins — fait l'objet d'une spécification dédiée et d'un développement progressif. Il n'est donc pas présenté ici comme un ensemble entièrement achevé.

### 6. Portail parent (PWA)

Schooly possède une application distincte destinée aux parents, conçue comme une Progressive Web App.

- Connexion à un espace parent séparé de l'administration de l'école.
- Tableau de bord et consultation des informations liées à l'inscription sélectionnée.
- Accès aux bulletins et à leur consultation au format PDF.
- Accès aux informations financières et aux parcours de paiement disponibles.
- Consultation et suivi des demandes de moratoire.
- Interface adaptée aux usages mobiles, avec prise en compte de l'état de connexion.

L'architecture produit prévoit un compte parent durable, pouvant être relié à plusieurs enfants et établissements, avec des droits déterminés par les inscriptions et les années scolaires.

### 7. Intégration avec Trouvetou

Schooly peut être connecté à **Trouvetou**, la plateforme de découverte et de mise en relation avec les établissements.

Cette intégration permet notamment :

- La publication des établissements qui ont explicitement activé leur visibilité.
- La consultation des fiches d'établissement et des niveaux proposés.
- La consultation des disponibilités calculées à partir des capacités et des inscriptions de Schooly.
- La création de demandes de place et de réservations.
- La transmission des demandes vers le secrétariat pour leur traitement.
- Le parcours de réinscription initié depuis Trouvetou.
- Des routes dédiées à l'administration et à la synchronisation des informations.

Schooly demeure la source de référence pour les données de l'établissement, sa structure académique et ses capacités d'accueil. Trouvetou constitue le canal de découverte et d'entrée des familles.

### 8. Modules complémentaires

Le dépôt comprend également des espaces et des fondations destinés à étendre la gestion de l'établissement, notamment autour du transport scolaire, de la cantine et de l'internat. Leur périmètre et leur niveau de réalisation évoluent avec le développement du produit.

## Architecture technique

Schooly est organisé en monorepo avec des applications et des packages séparés.

| Répertoire | Responsabilité |
|---|---|
| `apps/schooly/` | Application administrative web — Next.js App Router |
| `apps/pwa-parent/` | Portail parent sous forme de PWA |
| `packages/ui/` | Composants d'interface partagés |
| `packages/db/` | Configuration Supabase, migrations et tests SQL |
| `packages/billing/` | Logique et composants partagés de facturation Refontiq |
| `supabase/` | Ressources de migration présentes à la racine du dépôt |
| `docs/` | Documentation produit, architecture, sécurité et déploiement |
| `e2e/` | Tests de parcours avec Playwright |
| `scripts/` | Scripts de maintenance et d'exploitation |

### Technologies principales

- **Applications web :** Next.js 16, React 19 et TypeScript.
- **Interface :** Tailwind CSS v4, composants inspirés de shadcn/ui, Radix UI et Framer Motion.
- **Backend et données :** Supabase, PostgreSQL, Supabase Auth et Realtime.
- **Validation :** Zod.
- **Tests :** Vitest, tests SQL et Playwright.
- **Qualité :** ESLint et TypeScript en mode strict.
- **Documents et données :** génération PDF, QR codes et prise en charge des imports/exports tabulaires selon les modules.

## Sécurité et isolation des établissements

La séparation des données entre établissements est un principe central de l'architecture.

- Les données métier sont rattachées à un établissement, directement ou par relation.
- PostgreSQL Row Level Security (RLS) participe à l'application des règles d'accès au niveau de la base.
- Les permissions sont organisées selon les profils et responsabilités des utilisateurs.
- Les accès parents sont conçus autour de la relation entre le parent, l'élève, l'inscription, l'établissement et l'année scolaire.
- Les tests SQL couvrent notamment le socle de tenancy et des règles métier sensibles.
- Les secrets et clés de service doivent rester dans les variables d'environnement serveur et ne doivent pas être publiés dans le dépôt.

La sécurité ne repose donc pas uniquement sur le masquage d'écrans dans l'interface : elle fait partie du modèle de données et des contrôles backend.

## Qualité et tests

Le dépôt dispose d'une chaîne d'intégration continue GitHub Actions. Le workflow vérifie notamment :

1. L'installation reproductible des dépendances avec npm.
2. Le typage TypeScript des packages et applications.
3. L'exécution des tests automatisés.
4. Le lint sans avertissement.
5. La compilation de l'application administrative.

Vitest est utilisé pour les tests unitaires et de logique métier. Des tests SQL sont présents pour les règles de base de données, et Playwright est configuré pour les tests de parcours.

## Démarrage du projet

### Prérequis

- Node.js 20 ou supérieur.
- npm 11 (version utilisée par le dépôt).
- Un projet Supabase ou un environnement Supabase local.
- Supabase CLI pour les opérations sur la base de données.

### Installation

```bash
git clone https://github.com/refontiq-dotcom/schooly.git
cd schooly

npm ci
cp .env.example .env.local
```

Renseigner ensuite les variables Supabase et les autres paramètres nécessaires dans `.env.local`. Les valeurs réelles et les secrets ne doivent jamais être commités.

### Lancer les applications

```bash
# Application administrative — port 3000
npm run dev:admin

# Portail parent — port 3001
npm run dev:parent
```

### Commandes utiles

```bash
npm run typecheck
npm test
npm run lint
npm run build
npm run test:e2e
```

Les commandes de base de données locales sont également disponibles via `db:start`, `db:stop`, `db:reset` et `db:types`.

## Documentation du projet

La documentation détaillée est organisée dans le répertoire `docs/` :

- [Cahier des charges Schooly](./docs/product/cahier-des-charges-schooly.md) — vision, rôles, modules et exigences fonctionnelles.
- [Architecture du compte parent](./docs/product/architecture-compte-parent.md) — identité parent, inscriptions annuelles et règles d'accès.
- [Architecture de l'écosystème Refontiq](./docs/specs/refontiq-architecture-ecosysteme.md) — composants transverses.
- [Plan de travail Refontiq](./docs/specs/refontiq-plan-de-travail-prompts.md) — organisation des travaux de l'écosystème.
- [Intégration Trouvetou](./docs/integration-trouvetou.md) — échanges entre Schooly et Trouvetou.
- [Guide de déploiement Vercel](./docs/deployment/vercel-deploy.md) — procédure de déploiement.
- [Documentation sécurité](./docs/security/) — audits et éléments de sécurité.
- [Guide de démarrage utilisateur](./docs/user-guide/getting-started.md) — parcours de prise en main.

## À propos de Refontiq

Schooly est un produit conçu et développé par **Refontiq**, dans une logique d'écosystème de solutions numériques interconnectées.

- Site du projet : [schooly.refontiq.com](https://schooly.refontiq.com)
- Organisation GitHub : [refontiq-dotcom](https://github.com/refontiq-dotcom)
- Portfolio : [portfolio.refontiq.com](https://portfolio.refontiq.com)

## Licence

Schooly est un logiciel propriétaire. Le code source est rendu public uniquement à des fins de présentation, d'inspection et d'évaluation. Cette publication ne confère aucun droit de copie, de réutilisation, de modification, de distribution ou d'exploitation sans autorisation écrite préalable du titulaire des droits.

Consultez le fichier [LICENSE](./LICENSE) pour les conditions complètes.

---

<p align="center">
  <strong>Schooly — Une gestion scolaire plus claire, plus cohérente et mieux connectée.</strong><br />
  © 2026 Refontiq. Tous droits réservés.
</p>
