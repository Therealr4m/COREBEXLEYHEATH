# Core Bexleyheath Concrete Services

A lightweight, responsive, three-page static website for domestic concrete services.

## Pages

- `index.html` — main Bexleyheath service page
- `locations/welling.html` — Welling location landing page
- `contact.html` — contact details and free quote enquiry form

## Run locally

Open `index.html` in a browser, or serve the folder using:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. No build step or external libraries are required.

## Source files

All CSS and JavaScript are under `assets/`; the location hero is styled in `assets/styles.css`, not in the HTML. The six WebP photos are optimised versions of the images supplied in the client brief.

## Before publishing

- Replace the five marked review placeholders in `index.html` with genuine, client-approved customer reviews. No review or rating is invented.
- Add new area pages under `locations/`. Add each new location link to the “Areas we cover” dropdown on every page, using the correct relative path.
- Replace the “Guides coming soon” placeholder in the “Useful guides” dropdown with real guide links when the client supplies them. No additional service or guide pages have been created.
- Confirm the business phone number, email, and canonical domain.
- The enquiry form opens a prefilled email draft in the visitor's email app. The visitor must send the email themselves; no backend is configured. To accept submissions directly on the website, connect an approved form service or server-side endpoint and test delivery.
- Host the root directory on the client's chosen hosting provider.
