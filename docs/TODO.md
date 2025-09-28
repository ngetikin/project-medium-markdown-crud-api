# 📋 Super TODO - Medium → Markdown → CRUD API

← [Previous: API Documentation](./API-DOCS.md)

Berikut adalah rencana kerja menyeluruh dari awal hingga akhir proyek Medium → Markdown → CRUD API, dibagi ke dalam berbagai fase pengembangan.

## 🔹 Setup (Persiapan) - v1.0.0

- [x] v1.0.0 Buat struktur dasar proyek
  - [x] v1.0.0 Inisialisasi package.json
  - [x] v1.0.0 Konfigurasi TypeScript
  - [x] v1.0.0 Setup Hono framework
  - [x] v1.0.0 Tambahkan dependensi utama (Bun, Hono, TypeScript, tsx)
- [x] v1.1.0 Konfigurasi environment
  - [x] v1.1.0 Buat template .env.example
  - [x] v1.1.0 Setup dotenv untuk manajemen environment variable
  - [x] v1.1.0 Konfigurasi variabel DATABASE_URL dan REDIS_URL
- [x] v1.2.0 Setup development tools
  - [x] v1.2.0 Tambahkan ESLint untuk linting
  - [x] v1.2.0 Konfigurasi Prettier untuk formatting
  - [x] v1.2.0 Setup lint-staged untuk pre-commit hooks
  - [x] v1.2.0 Tambahkan editorconfig untuk konsistensi editor
- [ ] v1.3.0 Setup testing framework
  - [x] v1.3.0 Tambahkan Vitest untuk unit testing
  - [x] v1.3.0 Konfigurasi testing utils
  - [x] v1.3.0 Buat template test file

## 🔹 Development (Pengembangan) - v2.0.0

### Database & Schemas

- [ ] v2.1.0 Setup database Postgres
  - [ ] v2.1.0 Buat database schema
  - [ ] v2.1.0 Konfigurasi Drizzle ORM
  - [ ] v2.1.0 Buat migration files
  - [ ] v2.1.0 Setup koneksi database
- [ ] v2.2.0 Implementasi model Artikel
  - [ ] v2.2.0 Definisikan tabel artikels (lihat dokumentasi schema)
  - [ ] v2.2.0 Tambahkan relasi jika diperlukan
  - [ ] v2.2.0 Buat type definitions untuk TypeScript

### External Services Integration

- [ ] v2.3.0 Setup Redis caching
  - [ ] v2.3.0 Konfigurasi koneksi Redis
  - [ ] v2.3.0 Implementasi caching mechanism
  - [ ] v2.3.0 Setup cache invalidation
- [ ] v2.4.0 Setup Medium fetcher
  - [ ] v2.4.0 Implementasi web scraping untuk Medium
  - [ ] v2.4.0 Error handling untuk fetch failure
  - [ ] v2.4.0 Rate limiting dan anti-block measures
- [ ] v2.5.0 Content conversion tools
  - [ ] v2.5.0 Setup Turndown (HTML → Markdown)
  - [ ] v2.5.0 Setup Marked (Markdown → HTML)
  - [ ] v2.5.0 Testing konversi format
  - [ ] v2.5.0 Optimasi output konversi

### Core API Development

- [ ] v2.6.0 Router & middleware setup
  - [ ] v2.6.0 Buat base router untuk /api/articles
  - [ ] v2.6.0 Setup Zod middleware untuk validasi
  - [ ] v2.6.0 Implementasi error handling global
  - [ ] v2.6.0 Setup logging (Pino) middleware
- [ ] v2.7.0 Create endpoint (`POST /api/articles`)
  - [ ] v2.7.0 Implementasi validasi URL (Zod)
  - [ ] v2.7.0 Implementasi cek cache Redis
  - [ ] v2.7.0 Fetch dari Medium jika cache miss
  - [ ] v2.7.0 Konversi konten (HTML → Markdown → HTML)
  - [ ] v2.7.0 Generate slug auto (dengan slugify)
  - [ ] v2.7.0 Simpan ke database
  - [ ] v2.7.0 Set cache Redis
  - [ ] v2.7.0 Return response format sesuai dokumentasi
- [ ] v2.8.0 List endpoint (`GET /api/articles`)
  - [ ] v2.8.0 Implementasi pagination (page, limit)
  - [ ] v2.8.0 Query dari database
  - [ ] v2.8.0 Response format sesuai dokumentasi
  - [ ] v2.8.0 Sorting opsional (tanggal, judul)
- [ ] v2.9.0 Get by slug endpoint (`GET /api/articles/:slug`)
  - [ ] v2.9.0 Query dari DB atau cache
  - [ ] v2.9.0 Response format sesuai dokumentasi
  - [ ] v2.9.0 Error handling jika tidak ditemukan
- [ ] v2.10.0 Update endpoint (`PUT /api/articles/:slug`)
  - [ ] v2.10.0 Validasi input (Zod)
  - [ ] v2.10.0 Update data di database
  - [ ] v2.10.0 Update cache Redis
  - [ ] v2.10.0 Response format sesuai dokumentasi
  - [ ] v2.10.0 Update slug jika title berubah
- [ ] v2.11.0 Delete endpoint (`DELETE /api/articles/:slug`)
  - [ ] v2.11.0 Validasi slug ada
  - [ ] v2.11.0 Hapus dari database
  - [ ] v2.11.0 Hapus dari cache Redis
  - [ ] v2.11.0 Response format sesuai dokumentasi
- [ ] v2.12.0 Healthcheck endpoint (`GET /api/health`)
  - [ ] v2.12.0 Implementasi status API
  - [ ] v2.12.0 Cek koneksi DB
  - [ ] v2.12.0 Cek koneksi Redis
  - [ ] v2.12.0 Response format sesuai dokumentasi

### Security & Validation

- [ ] v2.13.0 Validasi input
  - [ ] v2.13.0 Validasi URL Medium (Zod)
  - [ ] v2.13.0 Validasi konten artikel
  - [ ] v2.13.0 Validasi pagination params
- [ ] v2.14.0 Rate limiting
  - [ ] v2.14.0 Implementasi rate limiting per IP
  - [ ] v2.14.0 Konfigurasi batas request
- [ ] v2.15.0 Sanitasi konten
  - [ ] v2.15.0 Sanitize HTML output
  - [ ] v2.15.0 Sanitize Markdown input

### Performance & Optimization

- [ ] v2.16.0 Optimasi database
  - [ ] v2.16.0 Tambahkan indexing pada kolom sering diquery
  - [ ] v2.16.0 Optimasi query
- [ ] v2.17.0 Caching
  - [ ] v2.17.0 Implementasi cache dengan TTL
  - [ ] v2.17.0 Optimasi strategi cache
- [ ] v2.18.0 Response compression
  - [ ] v2.18.0 Setup gzip/deflate compression
  - [ ] v2.18.0 Optimasi size response

## 🔹 Testing (Pengujian) - v3.0.0

- [ ] v3.1.0 Unit testing
  - [ ] v3.1.0 Testing fungsi konversi konten
  - [ ] v3.1.0 Testing validasi input
  - [ ] v3.1.0 Testing fungsi utils
- [ ] v3.2.0 Integration testing
  - [ ] v3.2.0 Testing endpoint API
  - [ ] v3.2.0 Testing database operations
  - [ ] v3.2.0 Testing cache operations
- [ ] v3.3.0 End-to-end testing
  - [ ] v3.3.0 Testing full flow dari fetch hingga response
  - [ ] v3.3.0 Testing error scenarios
  - [ ] v3.3.0 Testing performance under load

## 🔹 Deployment (Penyebaran) - v4.0.0

- [ ] v4.1.0 Setup deployment config
  - [ ] v4.1.0 Konfigurasi environment production
  - [ ] v4.1.0 Setup secrets management
  - [ ] v4.1.0 Konfigurasi domain dan SSL
- [ ] v4.2.0 CI/CD Pipeline
  - [ ] v4.2.0 Setup GitHub Actions
  - [ ] v4.2.0 Testing otomatis di pull request
  - [ ] v4.2.0 Deployment otomatis ke staging
  - [ ] v4.2.0 Deployment manual ke production
- [ ] v4.3.0 Monitoring & Logging
  - [ ] v4.3.0 Setup monitoring kinerja API
  - [ ] v4.3.0 Setup alerting untuk error
  - [ ] v4.3.0 Konfigurasi log retention
- [ ] v4.4.0 Documentation
  - [ ] v4.4.0 Update API documentation
  - [ ] v4.4.0 Deployment guide
  - [ ] v4.4.0 Troubleshooting guide

## 🔹 Maintenance (Pemeliharaan) - v5.0.0

- [ ] v5.1.0 Backup & Recovery
  - [ ] v5.1.0 Setup backup database otomatis
  - [ ] v5.1.0 Setup recovery procedure
- [ ] v5.2.0 Performance Monitoring
  - [ ] v5.2.0 Monitoring response time
  - [ ] v5.2.0 Monitoring resource usage
  - [ ] v5.2.0 Load testing periodik
- [ ] v5.3.0 Security Updates
  - [ ] v5.3.0 Update dependensi secara berkala
  - [ ] v5.3.0 Audit security dependensi
- [ ] v5.4.0 Feature Enhancement
  - [ ] v5.4.0 Evaluasi fitur berdasarkan penggunaan
  - [ ] v5.4.0 Penambahan fitur baru
  - [ ] v5.4.0 Improvisasi user experience

[Next: System Design →](./SYSTEM-DESIGN.md)
