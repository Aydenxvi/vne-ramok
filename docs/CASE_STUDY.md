# VNE RAMOK — Project case study

**Interactive fashion commerce · Full-stack portfolio demo · 2026**

**[Live experience](https://vne-ramok-portfolio.onrender.com/) · [GitHub](https://github.com/Aydenxvi/vne-ramok) · [Screenshots](SCREENSHOTS.md)**

![VNE RAMOK homepage](screenshots/portfolio/01-home.webp)

## Starting point

The lookbook and the catalog share products. Selecting a hotspot opens the item in the photo. The challenge was keeping the same choices, prices and colors visible when switching between the catalog, the 3D studio and checkout.

The big type and lime accents carry over to the smaller controls, including the cart and receipt.

## Experience and key interactions

**1 — Discovery.** Visitors enter through a bold campaign hero, then explore animated new arrivals and editorial images. Hover and scroll effects are designed to complement, not replace, clear navigation.

**2 — Editorial lookbook.** Clickable outfit hotspots connect fashion storytelling with the actual product catalog.

![Interactive lookbook](screenshots/portfolio/03-lookbook.webp)

**3 — Interactive outfit builder.** An original lightweight mannequin and modular garment set allow tops, trousers and accessories to change in a rotatable 3D scene. The scene renders on demand and selected outfit data remains connected to the cart. This is a stylized configurator, not size-accurate garment simulation.

![3D outfit studio](screenshots/portfolio/04-outfit-studio.webp)

**4 — Checkout and feedback.** A coherent shopping flow takes a selected product through cart, delivery choice, price calculation and a fictional order. The memorable final touch is a receipt emerging from a branded printer — clearly labelled as a demo.

![Checkout](screenshots/portfolio/08-checkout.webp)

![Receipt](screenshots/portfolio/09-receipt.webp)

## Engineering decisions

| Challenge | Approach |
| --- | --- |
| Distinctive UI without heavy dependencies | Vanilla JS, CSS motion, progressive interactions |
| 3D outfits from incompatible external assets | Unified custom procedural GLB garment set with shared coordinates |
| Graphics smoothness | On-demand WebGL rendering, selective visual effects and fallbacks |
| Reliable order calculations | Recompute prices and stock server-side in local mode |
| Protect demo visitors | `PUBLIC_DEMO=1` disables accounts/admin and prevents order/contact persistence |
| Maintainability after many iterations | Split frontend features and backend routes into focused files and add tests |

## How it works

```mermaid
flowchart LR
  A[Visitor] --> B[Vanilla JS storefront]
  B --> C[Outfit Studio / WebGL]
  B --> D[Node.js API]
  D --> E{Mode}
  E -->|Public demo| F[Fictional checkout / no personal data saved]
  E -->|Local development| G[SQLite / accounts / orders / admin]
```

Public/demo and local modes share the same core interface but have intentionally different permissions. The hosted version does not accept real payments, even though the checkout and receipt are interactive.

## Testing the two modes

With `PUBLIC_DEMO=1`, finish a fictional order and reload the page. No customer record should be created. With the default local setup, check the same flow against the SQLite order history. The [HTTP tests](../tests/public-demo.integration.test.js) cover the public restrictions.

Motion can be reduced through the operating system preference. The mannequin shows color and silhouette. It cannot predict sizing or fit.

**[Open VNE RAMOK](https://vne-ramok-portfolio.onrender.com/) · [View code](https://github.com/Aydenxvi/vne-ramok)**
