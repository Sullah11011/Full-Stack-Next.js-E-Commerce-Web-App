# Full-Stack Next.js E-Commerce Web App

An online store built with **Next.js**, **Sanity** as the headless CMS for products and banners, and **Stripe Checkout** for payments.

## ✨ Features

- Product catalogue and product detail pages (`/product/[slug]`) loaded from Sanity
- Hero and footer banners managed in the CMS
- Shopping cart with quantity controls, shared app-wide through React Context
- Stripe Checkout through a Next.js API route (`/api/stripe`), with a success page
- Toast notifications and a confetti celebration on successful purchase

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| Front end | Next.js 12, React 17, react-icons, react-hot-toast |
| Content | Sanity Studio v3 (`sanity_ecommerce/`) with `product` and `banner` schemas |
| Payments | Stripe (`stripe`, `@stripe/stripe-js`) |

## 📁 Structure

```
components/          UI: Navbar, Cart, Product, HeroBanner, FooterBanner, Footer, Layout
context/             StateContext — cart state
lib/                 Sanity client, Stripe loader, helpers
src/pages/           Home, product/[slug], success, api/stripe
sanity_ecommerce/    Sanity Studio and schemas
```

## 🚀 Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env.local` in the project root (never commit it):
   ```bash
   NEXT_PUBLIC_SANITY_TOKEN=your-sanity-read-token
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
   STRIPE_SECRET_KEY=sk_test_...
   ```
   Use Stripe **test** keys while developing. The secret key is read only by the server-side API route.
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000.
4. Manage products in the Sanity Studio:
   ```bash
   cd sanity_ecommerce && npm install && npm run dev
   ```

## 👤 Author

**Saad Ullah** — [GitHub](https://github.com/Sullah11011) · [LinkedIn](https://www.linkedin.com/in/saadullah-/)
