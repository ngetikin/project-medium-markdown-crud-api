# 🔧 System Design — Medium → Markdown → CRUD API

← [Previous: Super TODO](./TODO.md)

## 🚦 Flow Utama

```
Client -> API (Hono + Bun) -> Redis (cache)
                         -> Medium (fetch HTML)
                         -> Turndown + Marked (konversi)
                         -> Postgres (simpan konten)
```

## 🧩 Komponen
1. **Client**
   * Kirim request `POST /api/articles { url }`
   * Ambil artikel `GET /api/articles/:slug`
2. **API (Bun + Hono)**
   * Router endpoint CRUD
   * Validasi input (Zod)
   * Logging (Pino + pino-pretty)
3. **Redis (Upstash)**
   * Cek cache dulu biar nggak scrape Medium tiap kali
   * Simpan hasil artikel sementara
4. **Fetcher + Converter**
   * Ambil HTML dari Medium
   * Convert → Markdown (Turndown)
   * Convert → HTML bersih (Marked)
   * Slug otomatis (slugify)
5. **Database (Postgres + Drizzle)**
   * Simpan `title, slug, content_md, content_html, source_url`
   * Bisa di-query lagi lewat API

## 📂 Alur CRUD
* **POST /api/articles { url }**
  * Cek cache → kalau miss fetch Medium → convert → save DB → set cache
* **GET /api/articles**
  * Ambil list artikel dari DB (paginated)
* **GET /api/articles/\:slug**
  * Ambil detail artikel by slug (dari DB / cache)
* **PUT /api/articles/\:slug**
  * Update artikel manual (opsional)
* **DELETE /api/articles/\:slug**
  * Hapus artikel dari DB + cache

## 🗄 Data yang Disimpan
* `id`
* `title`
* `slug` (SEO-friendly)
* `author`
* `date`
* `source_url` (Medium URL)
* `content_md` (Markdown)
* `content_html` (HTML)
* `created_at` / `updated_at`


## 📊 Simple Diagram (ASCII)
```
+---------+       +----------------+       +----------+
| Client  | --->  | API (Hono+Bun) | --->  |  Redis   |
+---------+       +----------------+       +----------+
                       |   |
                       |   v
                       | Medium (fetch HTML)
                       v
                 +----------------+
                 | Converter      |
                 | (Turndown+Marked) 
                 +----------------+
                       |
                       v
                 +-------------+
                 | Postgres DB |
                 +-------------+
```

## 🛠 Teknologi Wajib

### ⚡ Runtime & Framework

* **Bun** → runtime utama (fast, TS-native, bundling & test bawaan)
* **Hono** → API framework ringan, routing cepat
* **TypeScript** → type-safety & maintainability

### 🗄 Database & Cache

* **Postgres** → database utama
* **Drizzle ORM** → schema-first ORM untuk Postgres
* **Upstash Redis** → caching artikel (biar gak selalu fetch Medium)

### 📝 Content Processing

* **Turndown** → convert HTML → Markdown
* **Marked** → convert Markdown → HTML
* **slugify** → generate slug otomatis dari judul
* **content\_md + content\_html** → disimpan di DB untuk fleksibilitas frontend

### 🛡 Validation & Config

* **Zod** → validasi input (URL, slug, body request)
* **Dotenv** → environment config (DB, Redis, dsb)

### 📊 Logging & DX

* **Pino** → structured logging (production)
* **pino-pretty** → readable logging (dev mode)
* **ESLint + Prettier** → konsistensi style & rapihin kode

[Next: Business Requirements Document →](./BRD.md)
