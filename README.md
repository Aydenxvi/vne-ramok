# VNE RAMOK

A streetwear shop where you can pick an item straight from a lookbook photo, put together an outfit on a 3D mannequin and print a fictional receipt.

[Open the demo](https://vne-ramok-portfolio.onrender.com/) · [Source](https://github.com/Aydenxvi/vne-ramok) · [Design and code](docs/CASE_STUDY.md)

The public demo discards contact details and orders. Run it locally to try the accounts, SQLite order history and admin pages. Neither version charges a card.

![VNE RAMOK — storefront](docs/screenshots/portfolio/01-home.webp)

## Try it

| Interactive LOOKBOOK | 3D OUTFIT STUDIO |
| :--- | :--- |
| ![Lookbook with clickable clothing hotspots](docs/screenshots/portfolio/03-lookbook.webp) | ![3D outfit builder](docs/screenshots/portfolio/04-outfit-studio.webp) |
| Explore an editorial shoot and its product hotspots. | Rotate the model and combine tops, bottoms and accessories. |

| DROP PASS | Demo receipt |
| :--- | :--- |
| ![Interactive DROP PASS](docs/screenshots/portfolio/05-drop-pass.webp) | ![Fictional paper receipt after checkout](docs/screenshots/portfolio/09-receipt.webp) |
| A tactile brand badge with motion effects. | A receipt-printer animation completes a fictional order. |

**[See all nine project screenshots](docs/SCREENSHOTS.md)**

## Two details to look at

The mannequin and all six garments share the same pose and scale. [The WebGL viewer](outfit-glb.js) loads pieces as you select them. [The wardrobe](wardrobe.js) tracks selections and the running total.

The same server has two modes. [Public demo rules](server/public-demo.js) keep the hosted checkout separate from the local order database.

## Tech stack

| Layer | Tools and approach |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript; no frontend framework or bundler |
| 3D | WebGL and small original procedural `.glb` assets |
| Backend | Node.js HTTP server and built-in `node:sqlite` |
| Authentication | Scrypt password hashing, session cookies in local mode |
| Testing | JavaScript unit checks and HTTP integration tests |
| Deployment | Docker and Render Blueprint (`render.yaml`) |

## Run locally

Requires **Node.js 22.13+**. On Windows, run `start_windows.bat` in the project folder, or from a terminal:

```bash
node server.js
```

Open **http://localhost:3000**. To create an administrator for the local version, run:

```bash
npm run admin:setup
```

Local data lives in `data/` and is intentionally excluded from Git. Do not upload database files, accounts or secrets to a public repository.

For a privacy-safe public demonstration:

```powershell
# Windows PowerShell
$env:PUBLIC_DEMO="1"
node server.js
```

```bash
# macOS / Linux
PUBLIC_DEMO=1 node server.js
```

## Tests

```bash
npm test
```

The tests cover the cart, wardrobe, receipt, HTTP routes and the restrictions in public mode. To check the WebGL view on a particular device, switch garments and rotate the mannequin in a browser.

## Deployment

The [Render configuration](render.yaml) uses Docker. The first visit after inactivity may take a little longer. [Инструкция на русском](docs/GITHUB_RENDER_25_RU.md).

The editorial photos illustrate the storefront. The 3D models are stylized and do not simulate fabric or fit. Payment processing, shipping and stock verification are outside the demo.
