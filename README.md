# Arda & Sean Photography

A simple React + Vite + Tailwind site with a working Formspree contact form.

## Quick Start

```bash
npm install
cp .env.example .env        # put your real Formspree endpoint
npm run dev                 # open http://localhost:5173
```

## Build & Deploy

```bash
npm run build               # outputs to dist/
npm run preview
```

### Deploy to Vercel (recommended)
1. Push this folder to a GitHub repo.
2. Create a Vercel project → **Framework Preset: Vite**.
3. Add an env var: `VITE_FORM_ENDPOINT` with your Formspree endpoint.
4. Deploy.

### Deploy to Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Environment variable: `VITE_FORM_ENDPOINT`

### Swap Portfolio Images
Edit `src/App.jsx` → `images` array.

### Contact Form
Create a free form at https://formspree.io and use the provided endpoint.
