# Nepal Ride Rental — demo website

A static, GitHub Pages-compatible demonstration for a single vehicle rental business. It has no backend, payment system, live availability or booking confirmation. Vehicle and destination cards use locally stored AI-generated illustrative images; other landscape imagery remains an original local SVG placeholder. Replace these with licensed, accurate photographs of the client?s actual fleet before launch.

## Preview locally

From this folder run `npx serve .` if Node.js and the free serve package are available, or `py -m http.server 8000` if Python is installed. Open the local address printed by the server. The HTML files also work directly from disk in modern browsers. No build step is required.

## Customize before launch

- Edit `assets/js/config.js` for the name, phone, WhatsApp number (international digits without +), email, address, hours, social links and shared image paths. WhatsApp enquiries remain in preview-only demo mode until `demoMode` is set to `false` and a correctly formatted WhatsApp number is supplied. A valid format does not verify ownership.
- Replace `assets/images/logo.svg`, the generated `vehicle-*.jpg` images and the local landscape illustration with properly licensed, optimized photographs. Use accurate vehicle photos. Keep useful alt text; update the image calls in `assets/js/main.js` for individual assets.
- Edit the `vehicles`, `places`, `tours`, `services` and `faqs` arrays in `assets/js/main.js`. Capacities, fuel and other specifications are examples. Add confirmed pricing only with the client's approval; no prices are currently displayed.
- Edit brand colors in the CSS `:root` variables. Replace sample claims, policies, owner information, location, hours and map placeholder with verified client content. Review the legal pages with an appropriate professional.
- Replace the placeholder journal cards only with complete, reviewed articles. Do not publish thin articles.
- Review unique page titles, descriptions and Open Graph metadata in each HTML file. Add the real canonical URLs and OG image after selecting the deployment URL. Remove `noindex, nofollow` only when the client is ready to launch.
- `sitemap.xml` intentionally contains no placeholder domain URLs. Before launch, add the actual absolute HTTPS URLs for the approved public pages. Review `robots.txt` and submit the sitemap to search engines only after launch.
- For GitHub Pages, commit these files to the chosen repository and enable Pages for the desired branch and folder. Links are relative and support repository subpaths. This project does not deploy itself.

## Reusable SEO page templates

The destination and vehicle catalogues are data-driven, but do not create indexable pages for each entry. To create a location or vehicle page, copy an existing HTML page, change its title, description, OG title and description, and add a unique page case in `main.js`. Write substantial, accurate and locally specific content: routes and practical considerations for a location; confirmed capacity, features and suitability for a vehicle. Link to it from the relevant catalogue. Use client-approved photography, verify all claims, and keep `noindex` until reviewed. Avoid creating near-identical pages merely by substituting names. Never add business structured data until the business details are verified.

## Enquiries

The booking form validates required fields, passenger count and dates. In demo mode it displays an on-page preview and sends nothing. For production, set `demoMode` to `false` and configure a valid WhatsApp number; the booking form then opens WhatsApp with a prefilled message which the visitor must still send. The separate contact form always displays a local demo confirmation and sends nothing; its call and WhatsApp buttons are disabled placeholders. The business checks availability and confirms independently. No data is stored by this static site. Social links are shown only when configured as HTTPS URLs.
