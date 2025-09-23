# 📑 Business Requirements Document (BRD)
**Project**: Medium → Markdown CRUD API

← [Previous: System Design](./SYSTEM-DESIGN.md)

## 1. 🎯 Purpose

Membangun sebuah API service yang dapat:

1. Mengambil artikel dari **Medium (via URL)**.
2. Mengonversi artikel ke **Markdown** & **HTML**.
3. Menyediakan **CRUD API** untuk menyimpan, mengelola, dan mengakses artikel di database internal.
4. Memungkinkan artikel ditampilkan di website dengan SEO-friendly (slug, structured content).


## 2. 📌 Objectives

* Memberikan cara otomatis import artikel dari Medium → disimpan di DB internal.
* Menyediakan API standar REST (`/api/articles`) untuk integrasi dengan frontend/website.
* Meningkatkan SEO website dengan konten terstruktur.
* Memanfaatkan caching agar tidak berulang kali scrape Medium.



## 3. 📂 Scope

### ✅ In-Scope

* API endpoint CRUD artikels.
* Middleware validasi (Zod).
* Konversi konten Medium ke Markdown & HTML.
* DB schema untuk menyimpan artikel (Postgres + Drizzle).
* Redis caching untuk optimisasi fetch.
* Logging & monitoring request (Pino).
* Slug otomatis untuk setiap artikel.
* API dokumentasi dasar (OpenAPI/Swagger JSON).

### ❌ Out-of-Scope

* UI/Frontend untuk baca artikel.
* Auth system (user login, RBAC).
* Multi-source import (hanya Medium).



## 4. 👥 Stakeholders

* **Founder/CEO** → pemilik product.
* **Developer Team** → implementasi API.
* **Content Team** → input artikel Medium URL.
* **SEO/Marketing** → memanfaatkan artikel untuk indexing & traffic.



## 5. ⚙️ Functional Requirements

### API Endpoints
```
| Method   | Endpoint              | Deskripsi                                         |
| `POST`   | `/api/articles`       | Tambah artikel baru dari Medium URL               |
| `GET`    | `/api/articles`       | List semua artikel (pagination + filter opsional) |
| `GET`    | `/api/articles/:slug` | Ambil detail artikel by slug                      |
| `PUT`    | `/api/articles/:slug` | Update artikel (title, content, dsb)              |
| `DELETE` | `/api/articles/:slug` | Hapus artikel dari DB                             |
```
### Detail Flow `POST /api/articles`
1. Input: `{ url: string }`.
2. Validasi URL dengan **Zod**.
3. Cek di **Redis cache**:
   * Kalau ada → ambil dari cache.
   * Kalau tidak ada → fetch Medium HTML → convert → Markdown & HTML.
4. Generate slug (pakai `slugify`).
5. Simpan ke Postgres via Drizzle.
6. Set Redis cache.
7. Return response JSON artikel.



## 6. 📊 Non-Functional Requirements

* **Performance** → Respon < 500ms (kalau cache hit).
* **Scalability** → Bisa scale horizontal (stateless API + Redis).
* **Logging** → Semua request masuk & error dilogging (Pino).
* **Maintainability** → Codebase dengan ESLint + Prettier.
* **SEO Friendly** → Slug konsisten & unique.
* **Portability** → Jalan di Bun runtime (TS-native).



## 7. 📂 Data Model

**Table: artikels**

* id (serial, pk)
* title (varchar, required)
* slug (varchar, unique)
* author (varchar, optional)
* date (timestamp, optional)
* sourceUrl (text, required)
* contentMd (text, required)
* contentHtml (text, required)
* createdAt (timestamp)
* updatedAt (timestamp)

```mermaid
erDiagram
    artikels {
        int id PK "serial"
        varchar title "required"
        varchar slug "unique"
        varchar author "optional"
        timestamp date "optional"
        text sourceUrl "required"
        text contentMd "required"
        text contentHtml "required"
        timestamp createdAt
        timestamp updatedAt
    }
```


## 8. 🚦 Success Criteria

* Artikel dari Medium bisa diimport hanya dengan **URL**.
* CRUD API bekerja sesuai dokumentasi.
* Artikel tersimpan di DB + tersedia dalam **Markdown** & **HTML**.
* Cache aktif → repeated fetch tidak hit Medium.
* Dokumentasi API tersedia (JSON OpenAPI).

[Next: API Documentation →](./API-DOCS.md)

