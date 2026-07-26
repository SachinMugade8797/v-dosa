# V-DOSA (Venkateswara Loni Dosa) - Luxury Website Prototype

An award-winning agency-grade static website prototype for **Venkateswara Loni Dosa (V-DOSA)** in Kolhapur, Maharashtra. Designed specifically for **cold outreach** to demonstrate how a top-tier digital presence elevates a famous South Indian restaurant brand.

---

## 🌟 Executive Pitch & Cold Outreach Hook

> *"Your customers already love your 4.7★ Loni Dosas. Now give them a website experience that matches your food."*

This prototype presents V-DOSA not just as a local eatery, but as a premium culinary destination. It balances high-end luxury aesthetics (gold & dark charcoal color palette, glassmorphism, fluid typography) with high-conversion business features (1-click WhatsApp ordering with pre-filled default messages, direct phone dialing, embedded Google Maps directions, and 2,499+ Google Review social proof).

---

## 🎨 Design System & Highlights

- **Color Palette**: Golden Dosa (`#E5A93C`), White Loni Butter (`#FFF8EA`), Curry Leaf & Chutney Green (`#2E5A44`), Obsidian Charcoal (`#0D0C0A`).
- **Typography**: `Playfair Display` (Headings & Luxury Editorial) + `Plus Jakarta Sans` (Clean Modern Body & UI Controls).
- **Glassmorphism**: Backdrop blur headers, glowing card borders, and floating status cards.
- **Micro-Interactions**:
  - Parallax floating image elements.
  - Hover zoom on food cards & gallery images.
  - Category tab filtering for menu items.
  - Animated number counters for 2,499+ Google reviews.
  - Fullscreen Lightbox modal preview for food photography.
  - Persistent WhatsApp floating action button with pulsing notification ring.

---

## 💬 WhatsApp Integration & Default Messages

All WhatsApp buttons are dynamically configured via `js/main.js` with pre-filled default messages:

- **Global CTA**: `"Hi V-DOSA! 👋 I visited your website and would like to place an order / inquire about your signature Loni Butter Dosas!"`
- **Dish-Specific CTAs**: E.g., `"Hi V-DOSA! I would like to order Signature Loni Dosa (₹70)."`

---

## 🚀 File Structure

```
V-DOSA/
├── index.html            # Semantic HTML5 with SEO JSON-LD schema
├── css/
│   ├── styles.css        # Design tokens, variables & components
│   └── responsive.css    # Breakpoints (Mobile, Tablet, Desktop)
├── js/
│   └── main.js           # Tabs, Lightbox, Counters & WhatsApp builder
├── assets/               # Provided restaurant images & logo
└── README.md             # Project documentation & pitch guide
```

---

## ⚡ How to View Locally

1. Open `index.html` directly in any web browser.
2. Or serve using a simple HTTP server:
   ```bash
   python -m http.server 8000
   ```
   and navigate to `http://localhost:8000`.

---

## 🛠️ GitHub Pages Deployment

1. Commit and push the repository to GitHub.
2. In your GitHub repository settings, go to **Pages**.
3. Select the `main` branch and `/ (root)` folder.
4. Save. Your live cold outreach prototype will be online instantly!
