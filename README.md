# Seoul Mirage (TypeScript)

TypeScript edition of the Seoul Mirage skincare store, with a storefront and admin panel. Built with Next.js.

**Live:** https://ecommerce-with-ts.vercel.app

## Features

- Shop with product pages, cart, checkout and order details
- Sign-up, sign-in and password reset
- Customer profile
- Admin panel for products, categories, orders, customers and settings

## Tech stack

Next.js, TypeScript, Tailwind CSS, Axios, Framer Motion, Recharts, Swiper

## Run locally

```bash
git clone https://github.com/imamhossenbu/ecommerce-with-ts.git
cd ecommerce-with-ts
npm install
```

Create a `.env.local` file with your own values:

```env
NEXT_PUBLIC_API_URL=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [ecommerce-server-ts](https://github.com/imamhossenbu/ecommerce-server-ts): TypeScript e-commerce API: auth, categories, orders, image uploads and SSLCommerz payments. Express and MongoDB.
- [ecommerce-with-next](https://github.com/imamhossenbu/ecommerce-with-next): Seoul Mirage: Korean skincare store with an admin panel for products, orders and customers. Built with Next.js.
