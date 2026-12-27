<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# Hypocaps

Website of the Hypocaps project: a neutral-tasting sugar rescue product and its dispenser for people with hypoglycemia. The site presents the project and its team, and collects user feedback through a dynamic questionnaire.

## Features

- Four-step FR/EN questionnaire with conditional questions
- Answers and contact messages stored in Supabase
- Contact form with optional SMTP notification
- Pages and blog built from Markdown and JSON files in `content/`
- Blog search block backed by Algolia
- Rate limiting on contact and questionnaire APIs

## Requirements

- Node.js 20
- A Supabase project with the schema from `supabase/schema.sql`

## Installation

```bash
npm install
cp .env.example .env
```

Fill in `.env` (see Configuration).

## Usage

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000); the questionnaire is at `/questionnaire`.

```bash
npm run build
npm test          # Vitest unit tests
npm run test:e2e  # Playwright end-to-end tests
```

With Docker:

```bash
docker compose up --build
```

## Configuration

| Variable | Role |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key, used server-side for inserts |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | SMTP server for contact email notifications |
| `SMTP_FROM`, `CONTACT_EMAIL` | Sender and recipient of contact emails |
| `NEXT_PUBLIC_ALGOLIA_APP_ID`, `NEXT_PUBLIC_ALGOLIA_INDEX_NAME`, `NEXT_PUBLIC_ALGOLIA_SEARCH_API_KEY` | Algolia search |
| `ALGOLIA_ADMIN_API_KEY` | Algolia admin key for indexing |
| `URL` | Public site URL, used in `robots.txt` and `sitemap.xml` |
| `STACKBIT_PREVIEW` | Stackbit preview flag |

## License

MIT
