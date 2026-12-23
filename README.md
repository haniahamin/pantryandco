# Pantry & Co.

A responsive React + Vite grocery store prototype for the business oriented website assignment.

## Features
- Home, Shop Groceries, The Recipe Box, About Us, Contact and Shopping Bag views
- Recipe to cart bundles with sample ingredients
- Recipe variation selector and serving-count control
- Product category filters and search
- Cart quantity editing and simulated checkout
- Responsive layouts for mobile and desktop

## Run locally for development
```bash
npm install
npm run dev
```

## Build for deployment
```bash
npm run build
```

The production site is generated in `dist/`.

## Deploy to Netlify
1. Push this project to a GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Connect the GitHub repository.
4. Set build command to `npm run build` and publish directory to `dist`.
5. Deploy. Netlify will provide a public `*.netlify.app` URL.

This is an academic demonstration. Products, prices, contact details, recipe quantities and checkout are sample/demo content. No real orders or payments are processed.
