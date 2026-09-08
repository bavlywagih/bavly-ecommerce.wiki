# Project Structure

```text
ecommerce/
├── app/
│   ├── globals.css                 # Global styles and CSS variables
│   ├── layout.tsx                  # Root HTML layout and metadata
│   └── page.tsx                    # Home page composition
├── component/
│   ├── header/
│   │   ├── header.tsx              # Fixed header wrapper
│   │   ├── topheader/TopHeader.tsx # Logo, search, wishlist, and cart
│   │   ├── btmheader/BtmHeader.tsx # Navigation and categories dropdown
│   │   └── css/header.module.css   # Header CSS Module
│   └── heroSlider/
│       ├── HeroSlider.tsx          # Swiper hero carousel
│       └── HeroSlider.css          # Carousel styles
├── public/
│   └── img/                        # Logo, favicon, and hero banner assets
├── wiki/                           # Project documentation for GitHub Wiki
├── package.json                    # Scripts and dependencies
├── next.config.ts                  # Next.js configuration
└── tsconfig.json                   # TypeScript configuration
```

## Routing

The project uses the Next.js App Router:

- `app/layout.tsx` is the root layout shared by all routes.
- `app/page.tsx` represents the `/` route.
- Header navigation currently references `/about`, `/accessories`, `/blog`, `/contact`, `/login`, and `/register`. Corresponding pages can be added under `app/` as the project expands.

## Static assets

Assets placed in `public/` are served from the site root. For example:

```text
public/img/banner_Hero1.jpg  →  /img/banner_Hero1.jpg
```
