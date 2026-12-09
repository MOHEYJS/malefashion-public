# Male Fashion

## Project Overview

Male Fashion is a static, multi-page fashion storefront template. It provides a visual starting point for a clothing shop, with product discovery, product details, cart and checkout layouts, editorial pages, and contact information.

The project is intended for designers and developers who need a ready-made storefront interface to customize. It demonstrates the presentation and navigation of an online fashion shop; it is not a complete commerce service. There is no server-side application, persistent database, user account system, payment processing, or order submission.

## Screenshots

The screenshots below were supplied with the project and are shown without modification. They represent the pages and sections identified from their contents.

### Home page

![Home page hero](./Screenshot%20From%202026-12-09%2000-49-04.webp)

![Home page category banners](./Screenshot%20From%202026-12-09%2000-49-15.webp)

![Home page product cards](./Screenshot%20From%202026-12-09%2000-49-18.webp)

![Home page promotion and Instagram-style gallery](./Screenshot%20From%202026-12-09%2000-49-24.webp)

![Home page editorial section and footer](./Screenshot%20From%202026-12-09%2000-49-27.webp)

### Shop and product pages

![Shop sidebar and product grid](./Screenshot%20From%202026-12-09%2000-49-37.webp)

![Product detail options](./Screenshot%20From%202026-12-09%2000-50-13.webp)

![Shopping cart page](./Screenshot%20From%202026-12-09%2000-50-31.webp)

![Checkout form and example order summary](./Screenshot%20From%202026-12-09%2000-50-22.webp)

### About, blog, and contact pages

![Contact page and contact form](./Screenshot%20From%202026-12-09%2000-49-56.webp)

![About page](./Screenshot%20From%202026-12-09%2000-50-02.webp)

![Blog listing](./Screenshot%20From%202026-12-09%2000-49-45.webp)

![Blog article](./Screenshot%20From%202026-12-09%2000-50-27.webp)

> Screenshots are retained as supplied. Some show template placeholder content that differs from the storefront domain (for example, food items in the checkout summary); they illustrate the page layout, not a working order flow. Page descriptions below are based on the source files.

## Features

- Separate HTML pages for the home page, shop, product details, cart, checkout, about, blog listing, blog article, and contact.
- Responsive layout rules for desktop, tablet, and narrow/mobile viewports.
- Home page hero carousel, product gallery, category banners, promotional countdown, image gallery, and blog previews.
- Shop page with a static product grid and sidebar controls presented for category, brand, price, size, and color selection.
- Product detail layout with image gallery, size/color choices, quantity control, product information tabs, and related products.
- Client-side cart prototype that stores cart items and selected colors in browser `localStorage`, updates a cart count, and renders cart rows from `products.json`.
- Static content sections for company information, team, testimonials, blog posts, contact details, and an embedded Google Map.
- Local CSS, JavaScript, image, and font assets, plus Sass sources for the site styles.

### Functional limitations

The project is a front-end template rather than a production e-commerce system:

- The cart is browser-local only. It is not tied to an account, server, or database.
- `products.json` contains two product records, while the HTML pages contain a larger, separately hard-coded product set. The cart script can therefore fail to display or accurately describe products that do not match those records.
- The checkout form and order summary are static examples; placing an order does not submit or process an order.
- The contact, newsletter, search, and coupon forms have no application handlers. Sidebar filter links, wishlist, compare, sign-in, and payment controls are not backed by corresponding services.
- The embedded map is a third-party Google Maps iframe; no map API key or application API is configured in this repository.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript (browser-side)
- Sass/SCSS source files

### Backend

- None. The pages are static and there is no server-side application code.

### Database

- None. Cart state is stored in the browser's `localStorage`; the small product data file is JSON.

### Frameworks and libraries

- Bootstrap 4 — local distribution files are included; the `Source/` archive is named `bootstrap-4.2.1-dist.zip`.
- jQuery 3.3.1 — local copy.
- Owl Carousel — hero carousel.
- MixItUp — product gallery filtering initialization.
- SlickNav — mobile navigation.
- Magnific Popup — popup integration.
- jQuery Nice Select and NiceScroll — select and scrolling enhancements.
- jQuery Countdown — promotional timer.
- Swiper 11 — product image gallery, loaded from jsDelivr on `shop-details.html`.
- Font Awesome 4.7.0 and Elegant Icons — icon fonts and styles.
- Nunito Sans — loaded from Google Fonts.

The repository includes vendor files and source archives, but no dependency manifest or package installation step. Bootstrap's local distribution is included; Swiper and Nunito Sans are external resources.

### Tools and external integrations

- Google Maps embed on the contact page.
- `products.json`, read by the front-end cart script.
- No application API endpoints or payment integrations are present.

## Project Structure

```text
.
├── index.html              # Home page and featured storefront sections
├── shop.html               # Product grid and sidebar controls
├── shop-details.html       # Product details and image gallery
├── shopping-cart.html      # Cart layout
├── checkout.html           # Static billing and example order layout
├── about.html              # About, team, testimonial, and client sections
├── blog.html               # Blog listing
├── blog-details.html       # Static blog article and comment form
├── contact.html            # Contact information, map, and form
├── main.html               # Template attribution/notice page
├── products.json           # Small product dataset consumed by the cart script
├── css/                    # Compiled site stylesheet and vendor CSS
├── sass/                   # Sass source, shared variables, and page partials
├── js/                     # Site behavior and locally included vendor scripts
├── img/                    # Logos, product photos, editorial images, and icons
├── fonts/                  # Local Elegant Icons and Font Awesome font files
├── Source/                 # Vendor distribution/source archives
└── documentation/
    ├── README.md           # This documentation
    └── *.webp              # Supplied project screenshots
```

`main.html` is a template notice page rather than one of the storefront pages. `css/style.css` is the stylesheet used by the pages; `sass/style.scss` imports the Sass partials. No Sass build configuration is included.

## Application Architecture

The browser loads the individual HTML pages directly. Each page links the shared compiled stylesheet, local vendor libraries, `js/main.js`, and `js/mohey.js`. `main.js` initializes shared presentation behavior such as the mobile menu, carousel, product filtering, search overlay, select styling, countdown, and quantity controls.

`mohey.js` contains the separate cart prototype. It reads product records from `products.json`, keeps cart entries in `localStorage`, updates the cart badge, and fills the table identified as `checkout-list` on the cart page. There is no application server, route/controller/model layer, database, or API. HTML page links provide the site's navigation.

## How It Works

1. Open `index.html` to view the home page and navigate to the other static HTML pages.
2. The shop and home pages render product cards directly from their HTML markup. The home page's product gallery is initialized for client-side filtering.
3. Cart controls handled by `mohey.js` save item identifiers, quantities, and selected options in browser storage. The cart page reads those items and attempts to match them against `products.json`.
4. The cart page links to a standalone checkout mock-up. The checkout fields and displayed order are not connected to the cart or to an order-processing service.

Because the cart depends on `localStorage` and loads `products.json` using an HTTP request, use a local web server instead of opening the pages using a `file://` URL.

## Installation and Setup

### Prerequisites

- A modern web browser.
- Python 3 (only if using the simple local server command below).
- Internet access for the Google Fonts and Swiper CDN resources, and for the embedded map.

No package manager, backend runtime, database, or build tool is required to view the static pages.

### Run locally

From the project root, start a static HTTP server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) and navigate to `index.html`. The server command is a local development convenience, not an application dependency.

There are no dependency-install, migration, or seeding commands in the repository. The Sass source can be edited, but no Sass compilation command or build configuration is supplied.

## Configuration

There are no environment files, environment variables, credentials, or application configuration options in the repository. The application does not configure database access, authentication, payment processing, or API credentials.

Some resources are external: Nunito Sans is requested from Google Fonts, Swiper CSS/JavaScript is requested from jsDelivr on the product detail page, and the contact page embeds Google Maps. Those resources may not load without an internet connection.

## Main Features Explained

### Storefront and product browsing

`index.html` combines the hero carousel with promotional imagery, product cards, category banners, a countdown section, an Instagram-style image grid, and editorial previews. `shop.html` provides a separate product listing and sidebar UI. The sidebar labels and links are presentational and do not implement catalog filtering.

### Product details

`shop-details.html` presents a sample garment, product description, image gallery, size and color options, quantity input, related items, and descriptive tabs. Swiper powers the thumbnail/main-image gallery. The add-to-cart button uses the front-end cart handler; wishlist and compare links are placeholders.

### Cart prototype

`js/mohey.js` stores cart data in `localStorage` and can update quantities, remove rows, change options, and update the displayed item count. This behavior is limited by the mismatch between the small JSON dataset and the hard-coded page products. The cart's sample totals/coupon UI and the checkout page's order summary are not a complete synchronized checkout flow.

### Editorial and informational pages

`about.html`, `blog.html`, `blog-details.html`, and `contact.html` provide static sample content. The contact page includes a Google Maps embed, while the contact and comment forms do not send data to a service.

## Database Design

There is no database schema, migration, or seeder in this project. The only structured product data is in `products.json`; its entries contain `id`, `name`, `price`, `image`, `label`, `rating`, `colors`, and `size`. Cart entries are saved in browser `localStorage`, not in a relational database.

## API Documentation

There are no application API endpoints to document. `products.json` is a static file requested by the browser-side cart script; it is not an API service and does not provide authentication or server-side validation.

## Future Improvements

The following are suggestions and are not implemented features:

- Connect the product pages, JSON product catalog, cart, and checkout to one consistent data source.
- Add a secure backend for catalog management, customer accounts, inventory, order processing, and payment-provider integration.
- Implement or remove the placeholder search, catalog filters, coupon, newsletter, contact, and comment interactions.
- Add accessible form validation, clear success/error feedback, and automated responsive/accessibility checks.
- Add a documented Sass build workflow and dependency/version management if the styles are to be maintained from source.

## Author and Attribution

No individual project author is identified in the application pages. The JavaScript template metadata attributes the Male Fashion template to Colorib/Colorlib. The repository includes a Colorlib template notice; review the applicable template license before redistributing or deploying the assets.

## Verification Notes

- The screenshots section references the 13 `.webp` images supplied in `documentation/`; the image files are unchanged.
- Page names and behaviors above were checked against the HTML, JavaScript, Sass, JSON, and local asset structure.
- No browser session or live deployment was used to test the pages. Responsive behavior is described from the authored CSS breakpoints, not from cross-device runtime testing.
