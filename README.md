MacBook GSAP Vite Demo

A small React + Vite demo showcasing a 3D MacBook product viewer with GSAP scroll animations and Three.js models.

Features
- React + Vite app
- 3D models via three.js and @react-three/fiber
- Video/textured screens using @react-three/drei
- Scroll-driven animations with GSAP
- Lightweight state with Zustand
- Tailwind CSS utilities

Local setup
1. Install dependencies
```bash
npm install
```
2. Run dev server
```bash
npm run dev
```
Open http://localhost:5173

Build
```bash
npm run build
```
Production files are output to the `dist` folder.

Netlify deployment
- Via Netlify UI (recommended):
	- Connect your Git repo.
	- Build command: `npm run build`
	- Publish directory: `dist`
- Or with Netlify CLI:
```bash
npm run build
npx netlify-cli deploy --dir=dist --prod
```

SPA routing (Netlify)
Add `netlify.toml` to the repo root with:
```toml
[build]
	command = "npm run build"
	publish = "dist"

[[redirects]]
	from = "/*"
	to = "/index.html"
	status = 200
```

Project structure (key files)
- `src/` — React app source
- `src/components/` — UI and 3D components
- `public/` — static assets (fonts, models, videos)
- `package.json` — scripts (`dev`, `build`, `preview`)

Notes
- Vite build command is `vite build` (invoked via `npm run build`).
- If you deploy via Netlify make sure `dist` is the publish directory and include redirects for SPA routing.

License & Credits
- 3D models auto-generated with gltfjsx; check model files for original author and license.
- Project code: add your preferred license here.

