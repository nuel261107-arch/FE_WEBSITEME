# FE WEBME — Medan Explore

Frontend React dan Vite. UI, halaman, dan fitur dipertahankan dari aplikasi sebelumnya.

### Immanuel M.Siringoringo (251401113)
### Andhika Rianda Harahap (251401149)
### Zu Alfarizi Lubis (2514011098)
### Raziqul Athar (2514011035)

## Lokal

```sh
npm ci
npm run dev
```

Untuk request lokal, jalankan backend di `http://localhost:3000`; Vite meneruskan request `/api` ke sana.

## Deploy ke Vercel

- Root Directory: root project ini
- Framework Preset: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Environment variable: `VITE_API_URL` = origin backend Vercel, mis. `https://be-webme.vercel.app` (tanpa `/api`)

Build frontend:

```sh
npm run build
```
