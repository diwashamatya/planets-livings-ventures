# 🌿 Planet Living Ventures — React + Node.js Ecommerce

A proper React 19 ecommerce app, bundled with esbuild, served by Express.

## Project Structure

```
planet-living-ventures/
├── src/                        ← React source code
│   ├── index.jsx               ← Entry point (createRoot)
│   ├── App.jsx                 ← Root component
│   ├── styles.css              ← Global CSS design system
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── CartDrawer.jsx
│   │   ├── ProductCard.jsx
│   │   ├── Footer.jsx
│   │   └── Toasts.jsx
│   ├── context/
│   │   ├── CartContext.jsx     ← useReducer cart state
│   │   └── AppContext.jsx      ← Navigation + wishlist + toasts
│   ├── hooks/
│   │   └── index.js            ← useScrolled, useCursor, useIntersection
│   ├── pages/
│   │   ├── HomePage.jsx        ← Hero, Categories, Featured, Editorial, Values, Newsletter
│   │   ├── ShopPage.jsx        ← Filtered product grid + sidebar
│   │   ├── ProductPage.jsx     ← Detail, tabs, reviews, related
│   │   └── OtherPages.jsx      ← Cart, Checkout, About, Contact
│   └── data/
│       └── products.js         ← Product + category data
├── server/
│   └── index.js                ← Express server + REST API
├── public/                     ← Built assets (generated)
│   ├── index.html
│   ├── bundle.js               ← Bundled React app
│   └── styles.css
├── build.js                    ← esbuild bundler script
└── package.json
```

## Running Locally

### Requirements
- Node.js 18+
- The project uses React 19 and React DOM 19 via the globally installed npm packages

### Option 1: Run the built app (no install needed if you have the bundle)
```bash
node server/index.js
# Open: http://localhost:3000
```

### Option 2: Rebuild from source then run
```bash
node build.js          # bundles src/ → public/bundle.js
node server/index.js   # starts Express server
```

## REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | All products. Query: `?category=&sort=&limit=&search=` |
| GET | `/api/products/:slug` | Single product + related items |
| GET | `/api/categories` | All categories with counts |
| POST | `/api/newsletter` | Subscribe `{ email }` |
| POST | `/api/contact` | Contact form submission |
| POST | `/api/checkout` | Place order `{ items }` |

## Design System

| Token | Value |
|-------|-------|
| Background | `#0a0a08` (near-black) |
| Gold accent | `#c8a96e` |
| Display font | Cormorant Garamond (editorial serif) |
| Body font | Outfit (clean modern) |
| Mono font | DM Mono (utility labels) |

### Features
- ✅ React 19 with hooks (useState, useReducer, useEffect, useCallback, useContext, createContext)
- ✅ Context API: CartContext (useReducer) + AppContext
- ✅ Custom hooks: useScrolled, useCursor, useIntersection
- ✅ 6 pages: Home, Shop, Product Detail, Cart, Checkout, About, Contact
- ✅ Real JSX component files, not browser-compiled
- ✅ localStorage cart + wishlist persistence
- ✅ Slide-out cart drawer
- ✅ Toast notification system
- ✅ Custom animated cursor
- ✅ Animated marquee ticker
- ✅ Product filtering + sorting
- ✅ Multi-step checkout
- ✅ Responsive (mobile, tablet, desktop)
- ✅ Node.js + Express REST API backend
