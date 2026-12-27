<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# Hypocaps

Site web du projet Hypocaps : une solution de resucrage au goût neutre et son distributeur, destinés aux personnes atteintes d'hypoglycémie. Le site présente le projet et son équipe, et recueille les retours des utilisateurs via un questionnaire dynamique.

## Fonctionnalités

- Questionnaire en quatre étapes FR/EN avec questions conditionnelles
- Réponses et messages de contact enregistrés dans Supabase
- Formulaire de contact avec notification email facultative via SMTP
- Pages et blog construits à partir de fichiers Markdown et JSON dans `content/`
- Bloc de recherche du blog adossé à Algolia
- Limitation de débit sur les API contact et questionnaire

## Prérequis

- Node.js 20
- Un projet Supabase avec le schéma de `supabase/schema.sql`

## Installation

```bash
npm install
cp .env.example .env
```

Renseigne `.env` (voir Configuration).

## Utilisation

```bash
npm run dev
```

Ouvre [http://localhost:3000](http://localhost:3000) ; le questionnaire se trouve sur `/questionnaire`.

```bash
npm run build
npm test          # tests unitaires Vitest
npm run test:e2e  # tests de bout en bout Playwright
```

Avec Docker :

```bash
docker compose up --build
```

## Configuration

| Variable | Rôle |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | URL du projet Supabase |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Clé publiable Supabase, utilisée côté serveur pour les insertions |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Serveur SMTP pour les notifications email du formulaire de contact |
| `SMTP_FROM`, `CONTACT_EMAIL` | Expéditeur et destinataire des emails de contact |
| `NEXT_PUBLIC_ALGOLIA_APP_ID`, `NEXT_PUBLIC_ALGOLIA_INDEX_NAME`, `NEXT_PUBLIC_ALGOLIA_SEARCH_API_KEY` | Recherche Algolia |
| `ALGOLIA_ADMIN_API_KEY` | Clé admin Algolia pour l'indexation |
| `URL` | URL publique du site, utilisée dans `robots.txt` et `sitemap.xml` |
| `STACKBIT_PREVIEW` | Indicateur d'aperçu Stackbit |

## Licence

MIT
