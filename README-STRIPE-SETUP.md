# Stripe setup for Vercel

This version is meant to be deployed on **Vercel**, not GitHub Pages.

## Required environment variables in Vercel

Add these in your Vercel project settings:

- `STRIPE_SECRET_KEY` = your Stripe secret key
- `STRIPE_PUBLISHABLE_KEY` = your Stripe publishable key

## What changed

- `/api/public-config` returns your Stripe publishable key
- `/api/create-stripe-session` creates a real Stripe Checkout Session
- `cart.html` sends cart items to Stripe and redirects to Checkout
- `success.html` and `cancel.html` handle the post-checkout flow

## Deploy steps

1. Upload this whole folder to a new GitHub repo.
2. Import that repo into Vercel.
3. Add the two environment variables above.
4. Redeploy the project.
5. Open your Vercel site, add items to cart, and test checkout.

## Important

Stripe Checkout requires a backend. GitHub Pages cannot run `/api` routes.
Use Vercel for this version.
