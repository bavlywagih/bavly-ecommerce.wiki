# Components

## Header

**File:** `component/header/header.tsx`

The Header is fixed to the top of the viewport. The global body uses top padding so page content is not hidden beneath it.

### TopHeader

**File:** `component/header/topheader/TopHeader.tsx`

Provides:

- A link-wrapped store logo.
- A search form with a search icon.
- Wishlist and cart icons, each with a current count of `0`.

The search field is presentational at this stage; it does not yet submit a query or filter products.

### BtmHeader

**File:** `component/header/btmheader/BtmHeader.tsx`

Provides:

- Main navigation links: Home, About, Accessories, Blog, and Contact.
- Active-link styling based on `usePathname()`.
- Login and registration links.
- A toggleable **Browse Categories** menu.
- Runtime category loading from DummyJSON.

`BtmHeader` uses the `"use client"` directive because it uses browser-side hooks and fetches categories after the component mounts.

## HeroSlider

**File:** `component/heroSlider/HeroSlider.tsx`

The HeroSlider shows the main promotional banners on the home page.

| Setting | Current value |
| --- | --- |
| Carousel library | Swiper |
| Slides | Xbox 360 Controller, Blueair Joy S, iPod Classic |
| Autoplay delay | 5 seconds |
| Loop | Enabled |
| Pagination | Enabled |

Each slide includes a heading, supporting text, image, and a **Shop Now!** link. Banner images are loaded from `public/img/`.

## Shared UI conventions

- Use `next/link` for internal navigation.
- Keep static assets in `public/` and reference them with root-relative paths such as `/img/logo.png`.
- Use the reusable `.container` class to align page sections to the same maximum width.
