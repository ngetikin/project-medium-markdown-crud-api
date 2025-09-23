# 📰 Medium → Markdown → CRUD API

Convert artikel Medium jadi **Markdown + HTML** otomatis, simpan ke **Postgres**, cache pake **Redis**, dan expose lewat **CRUD API** pakai **Hono + Bun**.



## 📐 System Design

```mermaid
flowchart TD
  A[Client] --> B[API Hono+Bun]
  B --> C[Redis Cache]
  B --> D[Medium Fetch HTML]
  D --> E[Converter: Turndown+Marked]
  E --> F[Postgres DB]
````



## ⚡ Tech Stack

### Runtime & Framework

* [Bun](https://bun.sh/) → runtime super cepat, TS-native
* [Hono](https://hono.dev/) → web framework ringan & modern
* TypeScript → type-safety

### Database & Cache

* [Postgres](https://www.postgresql.org/) → database utama
* [Drizzle ORM](https://orm.drizzle.team/) → schema-first ORM
* [Upstash Redis](https://upstash.com/) → cache artikel

### Content Processing

* [Turndown](https://github.com/mixmark-io/turndown) → HTML → Markdown
* [Marked](https://marked.js.org/) → Markdown → HTML
* [slugify](https://www.npmjs.com/package/slugify) → generate slug

### Validation & Config

* [Zod](https://zod.dev/) → validasi input
* [Dotenv](https://github.com/motdotla/dotenv) → env config

### Logging & Developer Experience

* [Pino](https://github.com/pinojs/pino) → structured logger
* [pino-pretty](https://github.com/pinojs/pino-pretty) → dev-friendly logs
* ESLint + Prettier → code style konsisten



## 🗄 Database Schema

```ts
import { pgTable, serial, text, varchar, timestamp } from "drizzle-orm/pg-core";

export const artikels = pgTable("artikels", {
  id: serial("id").primaryKey(),
  title: varchar("title", { length: 255 }).notNull(),
  slug: varchar("slug", { length: 255 }).notNull().unique(),
  author: varchar("author", { length: 255 }),
  date: timestamp("date"),
  sourceUrl: text("source_url").notNull(),
  contentMd: text("content_md").notNull(),
  contentHtml: text("content_html").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});
```



## 🚀 API Endpoints

### Create Artikel

```http
POST /api/artikels
Content-Type: application/json

{
  "url": "https://medium.com/some-article"
}
```

✅ Cek cache → Fetch Medium → Convert → Save DB → Return artikel



### List Artikel

```http
GET /api/artikels
```

✅ Ambil list artikel (support pagination)



### Get Artikel by Slug

```http
GET /api/artikels/:slug
```

✅ Ambil artikel by slug



### Update Artikel

```http
PUT /api/artikels/:slug
Content-Type: application/json

{
  "title": "Judul Baru",
  "content_md": "# Update...",
  "content_html": "<h1>Update...</h1>"
}
```



### Delete Artikel

```http
DELETE /api/artikels/:slug
```

## ⚙️ Getting Started

### 1. Clone & Install

```bash
git clone https://github.com/ngetikin/project-medium-markdown-crud-api.git
cd project-medium-markdown-crud-api
To install dependencies:
```sh
bun install
```

### 2. Setup Env

Buat file `.env`:

```bash
DATABASE_URL=postgres://user:pass@localhost:5432/dbname
REDIS_URL=redis://default:password@host:6379
```

### 3. Run Migration

```bash
bunx drizzle-kit generate
bunx drizzle-kit push
```

### 4. Run Dev Server

```bash
bun run dev
# open http://localhost:3000
```


## 📜 License
MIT © 2025
