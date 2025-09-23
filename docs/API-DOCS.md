# 📚 API Documentation — Medium → Markdown CRUD API

← [Previous: Business Requirements Document](./BRD.md)

Base URL:

```
/api
```



## 🔹 1. Create Artikel dari Medium

**POST** `/articles`

Import artikel dari Medium URL → otomatis disimpan ke DB + Redis cache.

### Request Body

```json
{
  "url": "https://medium.com/@someone/my-article"
}
```

### Response 201 (Created)

```json
{
  "id": 1,
  "title": "My Article Title",
  "slug": "my-article-title",
  "author": "Someone",
  "date": "2025-09-23T10:30:00.000Z",
  "sourceUrl": "https://medium.com/@someone/my-article",
  "contentMd": "# My Article Title\n\nLorem ipsum...",
  "contentHtml": "<h1>My Article Title</h1><p>Lorem ipsum...</p>",
  "createdAt": "2025-09-23T12:00:00.000Z",
  "updatedAt": "2025-09-23T12:00:00.000Z"
}
```



## 🔹 2. Get All Artikels

**GET** `/articles`

List semua artikel dengan pagination.

### Query Params (opsional)

* `page` → default 1
* `limit` → default 10

### Example Request

```
GET /api/articles?page=1&limit=5
```

### Response 200

```json
{
  "data": [
    {
      "id": 1,
      "title": "My Article Title",
      "slug": "my-article-title",
      "author": "Someone",
      "date": "2025-09-23T10:30:00.000Z"
    },
    {
      "id": 2,
      "title": "Second Article",
      "slug": "second-article",
      "author": "Another",
      "date": "2025-09-22T09:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 5,
    "total": 42
  }
}
```



## 🔹 3. Get Artikel by Slug

**GET** `/articles/:slug`

Ambil detail artikel berdasarkan slug.

### Example Request

```
GET /api/articles/my-article-title
```

### Response 200

```json
{
  "id": 1,
  "title": "My Article Title",
  "slug": "my-article-title",
  "author": "Someone",
  "date": "2025-09-23T10:30:00.000Z",
  "sourceUrl": "https://medium.com/@someone/my-article",
  "contentMd": "# My Article Title\n\nLorem ipsum...",
  "contentHtml": "<h1>My Article Title</h1><p>Lorem ipsum...</p>",
  "createdAt": "2025-09-23T12:00:00.000Z",
  "updatedAt": "2025-09-23T12:00:00.000Z"
}
```

### Response 404

```json
{
  "error": "Artikel not found"
}
```



## 🔹 4. Update Artikel

**PUT** `/articles/:slug`

Update artikel tertentu. Bisa ubah title, author, content manual.

### Request Body

```json
{
  "title": "Updated Title",
  "author": "Someone Else"
}
```

### Response 200

```json
{
  "id": 1,
  "title": "Updated Title",
  "slug": "updated-title",
  "author": "Someone Else",
  "contentMd": "# Updated Title\n\nOld content...",
  "contentHtml": "<h1>Updated Title</h1><p>Old content...</p>",
  "updatedAt": "2025-09-23T13:00:00.000Z"
}
```



## 🔹 5. Delete Artikel

**DELETE** `/articles/:slug`

Hapus artikel dari DB & cache.

### Response 200

```json
{
  "message": "Artikel deleted successfully"
}
```

### Response 404

```json
{
  "error": "Artikel not found"
}
```



## 🔹 6. Healthcheck

**GET** `/health`

Untuk cek apakah API berjalan.

### Response 200

```json
{
  "status": "ok",
  "uptime": 12345
}
```

[Next: Super TODO →](./TODO.md)

