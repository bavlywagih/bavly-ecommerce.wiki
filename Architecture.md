# Architecture

## Page composition

The current home page is deliberately small and composes two main UI areas:

```mermaid
flowchart TD
    Page[app/page.tsx] --> Header[Header]
    Page --> Hero[HeroSlider]
    Header --> Top[TopHeader]
    Header --> Bottom[BtmHeader]
    Bottom --> API[DummyJSON Categories API]
    Hero --> Swiper[Swiper Carousel]
```

## Server and client components

`app/page.tsx` is a server component by default. It renders:

- `Header`, which contains `BtmHeader`, a client component that uses state, effects, and pathname detection.
- `HeroSlider`, a client component because Swiper runs in the browser.

## Category data flow

1. `BtmHeader` mounts in the browser.
2. Its `useEffect` requests `https://dummyjson.com/products/categories`.
3. The response is stored in the `categories` state.
4. Clicking **Browse Categories** changes `isCategoryOpen`.
5. Category links are rendered from the API response.

The category menu relies on a public development API. A production catalog should eventually use the project’s own backend or a controlled commerce API.

## Hero carousel flow

1. `HeroSlider` configures Swiper with `Autoplay` and `Pagination` modules.
2. Swiper renders three `SwiperSlide` banners.
3. Autoplay advances a slide every five seconds and continues after user interaction.
4. Pagination lets visitors select a slide directly.

## Metadata and fonts

The root layout defines the site title, description, icon, Open Graph image, and the Geist font variables through `next/font`.
