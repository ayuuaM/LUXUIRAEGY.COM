# Storefront template

A lightweight, bilingual (Arabic/English) product storefront with prices, a cart, and WhatsApp ordering. It is a static site: no server, paid hosting, build tools, or dependencies are required.

## Create a site for a client

1. Enable **Template repository** under **Settings → General** on this source repository, then choose **Use this template** to create a separate repository for the client.
2. In `products.js`, edit the store settings at the top of `window.STORE`:
   - `storeId`: unique lowercase ID for this store.
   - `name`: shop name.
   - `siteUrl`: leave empty when using the free GitHub Pages URL; set the full URL only when a custom domain is configured.
   - `whatsappNumber`: international number using digits only, with country code (for example `201001234567`).
   - `phoneDisplay`, `phoneLink`, `instagramUrl`, and `instagramHandle`: update or leave optional contact details blank.
   - `currencyLabels`: currency text shown in Arabic and English.
   - `hero`: featured image, alt text, eyebrow, and caption.
   - `categories`: category labels in Arabic and English.
3. Replace the sample `products` array in the same file. Each item needs a unique `id`, `name`, `brand`, `category`, `size`, numeric `price`, and an `images` array of image URLs. `note_ar`, `note_en`, and `madeInItaly` are optional.
4. In the new repository, open **Settings → Pages**, choose **GitHub Actions** as the build and deployment source, and save.
5. Push a commit to `main`. The included workflow publishes the site at `https://OWNER.github.io/REPOSITORY/`; the deployment URL also appears under **Actions**.

Make `storeId` unique for every client. GitHub Pages project sites share the same browser origin, so this keeps each shop's saved cart and language preference separate.

The sample checkout is configured for Egyptian mobile numbers and governorates. If a client serves another country, update the phone validation and governorate lists in `app.js`, and the shipping copy in `index.html`.

## Domain and cost

GitHub Pages hosting and the `github.io` address are free for public repositories. A custom domain such as `client.com` is not provided free by GitHub; it must be purchased from a domain registrar. Clients can share the free Pages URL without buying a domain.

## Product photos

Use publicly accessible HTTPS image URLs. Keep images reasonably compressed for fast mobile loading. Avoid linking to private drives or temporary upload pages.
