# Aurelie

### Objects for a considered life

Aurelie is an editorial e-commerce storefront concept for thoughtfully made apparel, accessories, and home goods. It combines a curated product catalog with product details, a shopping bag, customer account screens, and a guided checkout experience.

**Live storefront:** [saifeddinedev.github.io/Aurelie-ecommerce](https://saifeddinedev.github.io/Aurelie-ecommerce/)  
**Repository:** [SaifEddineDev/Aurelie-ecommerce](https://github.com/SaifEddineDev/Aurelie-ecommerce)

## Features

- Editorial storefront and product catalog
- Product detail pages with options and additional imagery
- Shopping bag with quantity controls and order summary
- Sign-in and account interface
- Shipping form, order confirmation, and order history screens
- Responsive layouts for desktop and mobile
- Hash-based routing for static hosting on GitHub Pages

## Technology

- React 19 and TypeScript
- Vite 6
- React Router DOM 7
- Tailwind CSS 4
- Motion and Lucide React
- GitHub Pages deployment through `gh-pages`

## Getting started

### Requirements

- Node.js 20 or newer
- npm 10 or newer
- Git

### Install and run

```bash
git clone https://github.com/SaifEddineDev/Aurelie-ecommerce.git
cd Aurelie-ecommerce
npm ci
npm run dev
```

Vite serves the development site at `http://localhost:3000`.

### Build and validate

```bash
npm run build
npm run preview
npm run lint
```

`npm run build` creates the production site in `dist/`. `npm run preview` serves that build locally, and `npm run lint` runs the TypeScript check.

## Storefront routes

The app uses hash-based routing. Routes are therefore available as URLs such as:

| Page | Example URL |
| --- | --- |
| Home | `/#/` |
| Catalog | `/#/catalog` |
| Product detail | `/#/product/1` |
| Sign in | `/#/login` |
| Shopping bag | `/#/cart` |
| Account | `/#/account` |
| Order history | `/#/orders` |
| Checkout | `/#/checkout` |

On GitHub Pages, the repository base path comes before the hash, for example [`/Aurelie-ecommerce/#/catalog`](https://saifeddinedev.github.io/Aurelie-ecommerce/#/catalog).

## Deploy to GitHub Pages

The repository is configured to publish the `gh-pages` branch from its root. With Git and GitHub CLI authentication available, deploy the current build with:

```bash
npm run deploy
```

The `predeploy` script builds the app before `gh-pages -d dist` publishes it. The Vite base path is configured for `/Aurelie-ecommerce/`.

## Project structure

```text
public/              Static files and product imagery
src/
  context/           Shared account and shopping bag state
  data/              Demo product catalog
  layout/            Storefront shell and navigation
  lib/               Shared utilities
  pages/             Home, catalog, product, account, and checkout screens
  routes.tsx         Hash router configuration
  App.tsx            Application entry component
vite.config.ts       Vite and development media configuration
```

## Demo scope

This repository is a front-end prototype. Product data is defined in `src/data/products.ts`; account, shopping bag, and order state are held in React context and are not backed by a server or database. The sign-in and registration screens are interface demonstrations, and checkout creates a client-side confirmation without processing a card payment or submitting an order to a commerce service. Product photography currently uses remote Unsplash image URLs and requires an internet connection.
