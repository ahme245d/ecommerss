# ecommerss

A storefront built on a REST API: browse products, categories and brands, add items to a cart, and check out through Stripe.

**Live demo:** https://ahme245d.github.io/ecommerss

The demo opens on a login screen, because the whole app sits behind auth. Use the Register page to create an account with any email and a password of 3 to 9 lowercase letters or digits, then sign in.

## What it does

- Register and sign in against the API. The token is kept in `localStorage`, and `ProtectedRoute` redirects to `/login` when it is missing.
- Home page with a hero slider, a category slider and a product grid.
- Products page with server-side pagination, using the API's `metadata.numberOfPages` to drive the pager.
- Product details page at `/ProductDetails/:id`.
- Categories and brands pages, both loaded from the API.
- Cart: add a product, change its quantity, remove it, and a live item count in the navbar.
- Checkout form (details, city, phone) that creates a Stripe Checkout session and redirects the browser to it.
- Password reset in three steps: request a code at `/forget`, verify it at `/resetCode`, set the new password at `/newpassword`.
- Offline banner with `react-detect-offline`, toast notifications with `react-hot-toast`, and a catch-all 404 route.

## Stack

- React 18 on Vite 5
- React Router 6, set up with `createBrowserRouter`
- Context API for the user token and the cart state
- axios for every API call
- Formik + Yup for the login, register, checkout and password forms
- Tailwind CSS for layout, CSS Modules for component styles

## Run it locally

```bash
git clone https://github.com/ahme245d/ecommerss.git
cd ecommerss
npm install
npm run dev
```

`npm run build` writes the production bundle to `dist/`. `npm run deploy` builds and publishes it to GitHub Pages with `gh-pages`.

## API

All data comes from the public Route Academy e-commerce API at `https://ecommerce.routemisr.com/api/v1`.

## Notes

- The orders page at `/allOrders` is a placeholder; it does not list past orders yet.
- `react-query` is in `package.json`, but no component imports it. Data fetching is plain axios inside the components and the cart context.
