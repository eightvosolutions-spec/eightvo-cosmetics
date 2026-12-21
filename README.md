# BeautyDoor

BeautyDoor, powered by Eightvo Solutions. Online shop (single file, `index.html`): Japanese hair care and Korean skin care at 35% off, prices in CAD.

- Host the repository root as a static site (GitHub Pages: Settings > Pages > Deploy from branch > `main` / root).
- Payments are not connected. Set `CHECKOUT_URL` in `index.html` to a server endpoint that creates a hosted checkout (for example Stripe Checkout) and returns `{url}`. Keep secret keys on the server, never in this file.
- Supplier cost prices are intentionally not included in this repository.
