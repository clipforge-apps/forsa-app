# فرصة (Forsa) MVP
Moroccan micro-task / opportunity marketplace. Arabic RTL, mobile first. No payments.
## Run
    node --version   # 22+
    ADMIN_EMAIL=you@example.com ADMIN_PASSWORD='strong-pass-123' APP_ENV=development node src/server.js
    open http://localhost:3000   (dev OTP codes: GET /api/dev/outbox, development only)
## Test
    npm test            # 21 API tests
    npm run e2e         # real Chrome end-to-end flow + screenshots (needs puppeteer-core + Chrome)
    npm run backup && npm run restore-test
Backup/restore: scripts/backup.js (SQLite VACUUM INTO + uploads); scripts/restore-test.js proves a copy opens with matching rows and integrity ok. See scripts/restore.md.
## Docs
docs/ERD.md, docs/STATUS.md (PRD traceability and honest report), docs/SECURITY.md. OpenAPI is generated from the route table (see /api/openapi.json if enabled in src/lib.js).
## Deploy (free)
Any host with Node 22 and a persistent disk. Needs a free host account (decision pending from the owner). Set env from .env.example.
## Deviations from PRD
SQLite not Postgres; scrypt not Argon2id; vanilla JS not Next.js; uploads on local disk; email OTP via outbox/Resend, no SMS/WhatsApp (decided: email only).
