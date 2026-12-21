# Oud Luxury Salla theme: setup guide

A premium perfumery theme for Salla, built on Salla's official **Raed** theme (Twilight engine).
Use it to run the **Oudara demo store**: a fictional rare-perfumery brand for your portfolio.

> **Label it honestly.** In your Upwork portfolio and proposals, describe this as a *demo/concept store
> you designed and built to show your Salla skills*. Do not present it as a client project.

---

## What was added on top of Raed

| Area | Change | Files |
|---|---|---|
| Design | Ivory surfaces, deep navy header, obsidian footer, antique gold accents, serif headings (Cormorant Garamond for English, Amiri for Arabic). Works in RTL and LTR. | `src/assets/styles/06-oud-luxury/oud-luxury.scss`, `src/views/layouts/master.twig` |
| Product page | **Provenance & Authenticity** panel that shows the product's Salla custom fields (origin, species, specimen number, certificate...) | `src/views/pages/product/single.twig` |
| Unique specimens | "One of a kind" badge when stock is exactly 1, "Sold" badge when out of stock; gold "Sold" badge on product cards | same files |
| Theme settings | New section **Oud luxury design**: turn the design on/off, show/hide the provenance panel, and write your own authenticity note (Arabic and English) | `twilight.json` |
| Translations | Arabic and English labels for the new elements | `src/locales/ar.json`, `src/locales/en.json` |

| Cinematic hero | New homepage section **"Oud: Cinematic Hero"**: drifting smoke, gold shimmer headline, gold call-to-action with a light sweep, optional background photo with slow zoom | `src/views/components/home/oud-hero.twig`, `src/assets/styles/06-oud-luxury/oud-showcase.scss` |
| Origin stories | New section **"Oud: Origins Stories"**: editorial cards for Cambodia, Assam, Indonesia (or your own), with numbers, photos and links | `src/views/components/home/oud-origins.twig` |
| House promise | New section **"Oud: House Promise"**: four elegant cards (authenticity, expert curation, gifting, insured delivery) | `src/views/components/home/oud-promise.twig` |
| Motion | Sections fade up as you scroll, product photos zoom gently on hover, gold focus rings. All motion turns off automatically for visitors who prefer reduced motion. | `master.twig`, `oud-showcase.scss` |

Everything is switchable from the theme settings, so Raed's original look is one toggle away.
All new sections work in **Arabic (RTL) and English (LTR)**: every text field is multilingual, and empty fields
fall back to built-in Arabic or English text in the visitor's language.

---

## Step 1: Create your Salla Partner account and demo store (you)

1. Register at **partners.salla.com** (free).
2. In the Partners Portal, create a **demo store**. Partner accounts can create demo stores for testing themes.

## Step 2: Put the theme on GitHub

```bash
cd oud-theme
git init            # or keep the existing history
git add .
git commit -m "Oud Luxury theme based on Raed"
git remote add origin https://github.com/<your-username>/oud-luxury-theme.git
git push -u origin main
```

## Step 3: Connect it to Salla

Choose one:

- **Partners Portal:** *My Themes* → create a theme by **importing** your GitHub repository, then install it on your demo store.
- **Salla CLI:**
  ```bash
  npm install -g @salla.sa/cli
  salla login
  salla theme preview      # pick your demo store
  pnpm watch               # in a second terminal, rebuilds on every change
  ```

After changing styles or templates, run `pnpm install` once and `pnpm run production` before you push,
because the compiled files in `public/` are part of the repository.

## Step 4: Store settings in the demo store dashboard

1. **Primary colour:** `#0E1A2B` (deep navy). The gold accents come from the theme itself.
2. **Languages:** Arabic as the default, then add **English**.
3. **Theme settings → Oud luxury design:** keep the design and provenance panel on; write your authenticity note in both languages.
4. **Categories:** Rare Specimens, Agarwood, Oud Oils, Perfumes, Rare Ingredients.

## Step 4b: Build the homepage

In the store's theme editor, add these sections in order:
1. **Oud: Cinematic Hero** (add a dark photo of oud or a bottle if you have one; it also looks good without)
2. A Raed products section, e.g. *Rare Specimens* or latest products
3. **Oud: Origins Stories**
4. Another products section, e.g. *Oud Oils*
5. **Oud: House Promise**

## More languages

Arabic and English are fully translated in the theme. Salla's own Languages feature can add more store languages;
to translate the theme's own labels for one, copy `src/locales/en.json` to the new language code (for example
`fr.json`) and translate the values. Confirm in Salla's help centre which languages your plan supports.

## Step 5: Add the demo products

Use `demo-content/demo-products.csv` as your content sheet (English and Arabic names, descriptions, prices, stock, variants).

- **Unique specimens:** create each as its own product with **quantity 1**. Never make them variants of one product.
  Set the ambergris piece to quantity 0 so the "Sold" state shows in your screenshots.
- **Variants:** gram weights for oud chips, tola sizes for oils, ml sizes for perfumes.
- **Provenance fields:** add Origin, Species, Specimen no., Distillation/Age and Certificate as the product's
  **custom fields** (the data Salla renders through its `salla-metadata` component). The theme shows them in the
  Provenance panel automatically. Check Salla's help centre for the current name and location of this setting.
- **Photos:** use your own product photos or properly licensed stock images. Don't use other brands' photos.

## Step 6: Test before you show it

- [ ] Arabic and English pages both look right on mobile and desktop
- [ ] A quantity-1 product shows "One of a kind"; a sold one shows "Sold"
- [ ] Provenance panel shows the custom fields in both languages
- [ ] Add to cart and checkout work in the demo store
- [ ] Theme settings toggles switch the design and panel on and off

## Step 7: Use it on Upwork

Take 3 to 4 screenshots (homepage, category, product page with provenance panel, mobile view) and add a portfolio
project such as **"Oudara | Luxury Perfume Store on Salla (Demo)"**, with the demo store link.


---

## How this demo answers a luxury-perfumery brief

Clients selling rare oud on Salla typically ask for the points below. Use this list in proposals, and say plainly that it is a demo:

| Typical requirement | Where the demo shows it |
|---|---|
| Premium, editorial look (navy, obsidian, antique gold), not a template | Luxury design layer, cinematic hero, origin stories |
| Arabic-first with English, correct RTL/LTR | Every section and label in both languages |
| Built on a theme that keeps Salla's language support | Built on Raed, one of Salla's language-supporting themes |
| Provenance: origin, species, batch/specimen number, certificate | Provenance & Authenticity panel from native custom fields |
| Unique numbered specimens that can't be sold twice | Each specimen is its own product with quantity 1; Salla's stock blocks overselling; "One of a kind" and "Sold" badges |
| Mobile-first | Tested at phone width; stacked buttons and cards |
| Staff can maintain it without a developer | Every section, text and toggle is editable in the theme settings |

Before sending a proposal, do your own test of two simultaneous checkouts for the same quantity-1 product in the demo store,
and only claim what you have actually tested.
