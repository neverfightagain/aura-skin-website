# AURA SKIN

A minimalist beauty, fragrance, and skincare e-commerce storefront built with React, TypeScript, Vite, and Tailwind CSS.

**Live Demo:** https://neverfightagain.github.io/aura-skin-website/

## Features

- **Product Catalog (`/`):** Fetches products across `beauty`, `fragrances`, and `skin-care` categories from the [DummyJSON API](https://dummyjson.com), displaying original and discounted prices with inline add-to-bag and quantity controls.
- **Filter & Sort Drawer:** Slide-over panel supporting category filtering (`all`, `beauty`, `fragrances`, `skin-care`), sorting (`featured`, `price: low to high`, `price: high to low`), min/max price filtering, `Escape` key dismissal, and one-click filter reset.
- **Product Details (`/product/:id`):** Dedicated product view featuring a scroll-snap image carousel with clickable thumbnails, discount pricing, bag quantity stepper, and expandable **Details & Shipping** (brand, availability, shipping, warranty, return policy) and **Reviews** (average rating and customer reviews) accordions.
- **Persistent Shopping Cart (`/cart`):** Cart state managed with Zustand and persisted to `localStorage` (`user-cart`), including item quantity controls, item removal, and automatic discount-adjusted subtotal calculation.
- **Validated Checkout (`/checkout`):** Shipping form validated with React Hook Form and Zod (`name`, `email`, `address`, 5-digit `postalCode`, `city`), simulated payment submission (`sendPayment`), cart clearing on submit, and an order confirmation modal.
- **Motion Animations:** Staggered grid entrances, drawer/dropdown transitions, and animated accordions powered by `motion`.

## Tech Stack

- **Framework & Build:** React 19, TypeScript, Vite 8
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`), Cormorant Garamond & Plus Jakarta Sans typography
- **Routing:** React Router (`react-router-dom`)
- **Data Fetching & Caching:** TanStack React Query, Axios
- **State Management:** Zustand (with `persist` middleware)
- **Forms & Validation:** React Hook Form, Zod, `@hookform/resolvers`
- **UI & Animations:** Motion (`motion/react`), Lucide React

## Project Structure

```text
src/
├── app/
│   ├── layouts/
│   │   └── MainLayout.tsx        # Shared Header, Outlet, and Footer layout
│   ├── main.tsx                  # App entry point and QueryClientProvider
│   └── router.tsx                # BrowserRouter routes with BASE_URL basename
├── assets/                       # Static GIF assets
├── features/
│   ├── cart/
│   │   ├── model/useCartStore.ts # Persisted Zustand cart store
│   │   └── ui/                   # Cart page and CartCard item row
│   ├── checkout/
│   │   ├── api/                  # Simulated payment request (sendPayment)
│   │   ├── types/
│   │   ├── ui/                   # CheckOut page, CheckoutCard, Input, OrderModal
│   │   └── validation/           # Zod checkoutValidation schema
│   ├── productPage/
│   │   ├── api/getProduct.ts     # Single product fetcher
│   │   ├── types/
│   │   └── ui/                   # ProductPage and UserReview
│   └── products/
│       ├── api/getProducts.ts    # Multi-category catalog fetcher
│       ├── types/
│       └── ui/                   # MainStore, ProductCard, FilterModal, filter store
├── index.css
└── shared/
    ├── api/productApi.ts         # Axios instance (https://dummyjson.com)
    ├── functions/                # Shared helpers (getTotalPrice)
    └── ui/                       # Header, Footer, MainTitle
```

## Getting Started

### Prerequisites

- Node.js 20+ (CI uses Node 22)
- npm

### Installation & Local Development

```bash
git clone https://github.com/neverfightagain/aura-skin-website.git
cd aura-skin-website
npm install --legacy-peer-deps
npm run dev
```

> **Note:** `--legacy-peer-deps` is used in CI (`.github/workflows/deploy.yml`) to resolve peer dependency constraints.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build for production |
| `npm run lint` | Run ESLint across the repository |
| `npm run preview` | Preview the production build locally |

## Deployment

The repository is configured for **GitHub Pages** via `.github/workflows/deploy.yml`:

- `vite.config.ts` sets `base: '/aura-skin-website/'` (used by both Vite assets and React Router's `basename`).
- Pushes to `master` trigger the workflow, which runs `npm ci --legacy-peer-deps`, builds `dist/`, copies `dist/index.html` to `dist/404.html` for client-side SPA routing fallback, and deploys to GitHub Pages.
