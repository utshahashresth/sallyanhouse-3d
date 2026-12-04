<div align="center">

# 🏛️ Sallyan House — 3D Courtyard Stall Planner

**Plan, arrange and share market stalls for the Sallyan House courtyard and hallway — in 2D and real-time 3D.**

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Three.js](https://img.shields.io/badge/Three.js-r171-049EF4?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)

</div>

---

## ✨ Features

| | |
| --- | --- |
| 🗺️ **2D floor plan** | Drag-and-drop tables and stalls on a 0.25 m snap grid, drawn to the real building dimensions (courtyard 25.13 × 13.43 m, from drawing A-03). |
| 🧊 **Live 3D view** | A Three.js model of the courtyard, hallway, columns and facade. Camera presets: *All*, *Court*, *Hall*, *Top*, *Eye-level* and *Mine*. |
| 🪑 **Table & stall types** | Small, medium and large tables plus 2×2, 3×2 and 3×3 m canopy stalls. You can edit every size. |
| 🔢 **Auto-numbering** | Spaces are numbered by zone, for example `C01–C14` in the courtyard and `H01–H22` down the hallway. |
| 🧑‍🤝‍🧑 **Vendor assignment** | Assign spaces to vendors, colour-code them and see the total footprint for each vendor. |
| 🔗 **Private vendor links** | Each vendor gets a `/stall/<token>` page that highlights only their tables in 3D. |
| 🔐 **Admin protection** | The planner and API sit behind HTTP Basic auth. Vendor pages are public but `noindex`. |
| ☁️ **Cloud saved** | Layouts are stored in MongoDB Atlas and can also be encoded into self-contained share links. |

---

## 🚀 Quick start

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env.local   # fill in MONGODB_URI; ADMIN_PASSWORD is optional locally

# 3. Run
npm run dev                  # → http://localhost:3000/courtyard
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run typecheck` | Type-check with `tsc --noEmit` |

> Requires **Node.js ≥ 18.18**.

---

## 🔧 Environment variables

| Name | Required | Description |
| --- | :---: | --- |
| `MONGODB_URI` | ✅ | MongoDB Atlas connection string |
| `MONGODB_DB` | | Database name (default: `sallyan-market`) |
| `NEXT_PUBLIC_SITE_URL` | | Public site URL used to build vendor links, with no trailing slash |
| `ADMIN_USER` | | Admin login name (default: `admin`) |
| `ADMIN_PASSWORD` | ✅ in prod | Admin password. Without it, `/courtyard` returns **503** in production |

> ⚠️ Never commit `.env` files. `.gitignore` already excludes them, and only `.env.example` is tracked.

---

## 📁 Project structure

```
src/
├── app/
│   ├── courtyard/          # 🔐 Admin planner page
│   ├── stall/[token]/      # 🔗 Public vendor view
│   ├── api/courtyard/      # REST endpoint for saving and loading layouts
│   └── robots.ts           # Disallows all crawlers
├── components/courtyard/
│   ├── CourtyardPlanner.tsx  # Main planner UI
│   ├── PlanCanvas.tsx        # 2D drag-and-drop floor plan
│   ├── Scene3D.tsx           # Three.js 3D scene
│   └── VendorView.tsx        # Vendor-facing highlight view
├── lib/courtyard/
│   ├── geometry.ts         # Zones, numbering, collision and layout math
│   ├── codec.ts            # Compact URL-safe layout encoding
│   ├── constants.ts        # Building dimensions and table types
│   └── seed.ts             # Default seeded layout
├── models/                 # Mongoose schemas
└── middleware.ts           # HTTP Basic auth for admin routes
```

---

## ☁️ Deploy to Vercel

1. **Import** this repo in Vercel (**Add New → Project**). The framework preset is Next.js and the build settings need no changes.
2. **Add environment variables** under **Settings → Environment Variables** (see the table above).
3. **MongoDB Atlas → Network Access**: allow `0.0.0.0/0`, because Vercel functions have no fixed IP addresses.
4. **Deploy**, then add your domain under **Settings → Domains**.
   Redeploy after you change `NEXT_PUBLIC_SITE_URL`, because it is baked in at build time.

---

## 🔒 Access model

| Route | Access |
| --- | --- |
| `/courtyard` | 🔐 Admin login |
| `/api/courtyard/*` | 🔐 Admin login |
| `/stall/<token>` | 🌐 Public, `noindex` |
| `robots.txt` | Disallows everything |

---

<div align="center">

Made with ❤️ for **Sallyan House**

</div>
