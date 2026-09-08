# Development Notes

## Current scope

The project currently delivers the visual foundation of an e-commerce home page:

- Header and navigation
- Category dropdown backed by DummyJSON
- Search UI
- Wishlist and cart indicators
- Promotional hero carousel

## Planned areas to implement

The following routes and features are referenced by the UI but are not yet implemented as complete storefront flows:

- Product listing and product detail pages
- Category pages
- Search results
- Wishlist and shopping cart state
- Login and registration pages
- Checkout and payment processing

## Development recommendations

1. Replace the public DummyJSON category endpoint with a controlled API or project backend before production use.
2. Add loading and error states around category fetching.
3. Use real product route paths for every **Shop Now!** link.
4. Connect the search, wishlist, and cart controls to application state and data.
5. Add responsive navigation behavior for smaller screens.
6. Prefer `next/image` for production image optimization when image sizes and layout are defined.
7. Add accessible labels and meaningful `alt` text to images and icon-only controls.

## Documentation maintenance

Update this Wiki whenever a new page, component, external API, environment variable, or deployment requirement is added. Keep the Home page links in sync with new Wiki pages.
