# SKL Furniture — Sree Krishna Steels & Furniture (React.js)

An editorial, high-performance eCommerce and lifestyle website for **Sree Krishna Steels & Furniture** (in short **SKL Furniture** / **SKL**), featuring modern Scandinavian and Japanese minimalist ("Japandi") design inspired by [formrest-furniture.myshopify.com](https://formrest-furniture.myshopify.com/).

Built with **React 18**, **Vite**, **Tailwind CSS**, and **Lucide Icons**.

---

## 🏷️ Brand Identity
- **Brand Name (Short):** **SKL Furniture** *(or **SKL**)*
- **Full Business Name:** **Sree Krishna Steels & Furniture**
- **Tagline:** *"Sree Krishna Steels & Furniture — Quality Craft & Everyday Living"*

---

## 🎨 Design System & Color Palette
- **Forest Green (`#1E3A2F`, `#142720`):** Primary brand accent, primary CTA buttons, selected pills, and "The Object Edit" showcase container.
- **Ecru / Bone (`#FBF9F5`, `#FAF8F5`, `#F3EFE6`):** Warm, natural off-white background creating editorial breathing space.
- **Terracotta Clay (`#B85D3B`):** Earth tone accent for ceramic lamps, swatches, and active badges.
- **Oat Bouclé (`#D8CEBE`):** Tactile fabric tone for modern lounge chairs and daybeds.
- **Honey & Natural Oak (`#C88A42`, `#D1B58C`):** Warm European timber tones with natural hardwax oil sheen.

---

## ✨ Implemented Features & Sections

### 1. Hero Section & Header (`HeroSlider.jsx`)
- **Floating Frosted Glass Pill Navbar:**
  - `SKL Furniture` wordmark logo
  - Active `Home v`, `Catalog v` dropdown, `About us`, `Journal`, `Contact`
  - 4 circular frosted utility buttons: Search, User Account, Shopping Bag (with badge counter), and More Options
- **Hero Carousel:**
  - Headline: `A little colour. A lot of home.`
  - Subtitle: `Considered furniture for rooms that feel like you.`
  - Dark pine green CTA pill: `Explore the collection ->`
  - Shoppable product pill card: `Ledge 2-Seat Sofa • Oat linen`
  - Pagination controls pill: `<- 01 / 03 ->`

### 2. Sticky Header & Mobile App Dock (`Navbar.jsx`)
- **Announcement Bar:** White glove delivery guarantee with animated pulse.
- **Sticky Scroll Header:** Slides in when scrolling down.
- **Mobile Bottom App Dock:** Quick thumb-reachable navigation for Home, Catalog, Materials, Search, and Bag.
- **Off-Canvas Mobile Drawer:** Full category cards and search bar.

### 3. Category Grid: Find Your Starting Point (`CategoryGrid.jsx`)
- 4 staggered luxury category cards (Seating, Tables, Storage, Lighting) with smooth image zoom on hover and rotating circular arrow badges.

### 4. The Considered Edit (`ProductCarousel.jsx` & `ProductCard.jsx`)
- Interactive category filter pills (`All`, `Seating`, `Tables`, `Storage`, `Lighting`).
- Smooth carousel scroll with navigation arrows.
- **Interactive Color Swatches:** Clicking color dot swatches dynamically updates the product photo and finish title in real time.
- **Mobile One-Tap Quick Add & Desktop Hover Actions.**

### 5. The Object Edit (`ObjectEdit.jsx`)
- Signature full-width deep Forest Green showcase container (`#1E3A2F`).
- **Interactive Perspective Switcher:** Segmented toggle between `[Silhouette]` (studio isolated cutout) and `[In A Room]` (warm 2700K ambient bedroom lighting).
- Technical specification badges.

### 6. Guidance Columns (`GuidanceColumns.jsx`)
- 3 minimalist value pillars (*A little clarity*, *Closer to the details*, *A question in mind?*).

### 7. Materials & Details Accordion (`MaterialsAccordion.jsx`)
- Split 2-column layout:
  - Left: High-resolution macro zoom texture photography syncing with active selection.
  - Right: 3 expandable numbered accordions (*Upholstery & Weaves*, *Solid Wood & Finishes*, *Joinery & Hardware*).

### 8. Shoppable Living Scene (`ShoppableScene.jsx`)
- Editorial lifestyle living room ("The Reading Corner").
- **Pulsing Hotspot Pins:** Numbered markers (`01`, `02`, `03`) with animated radar rings.

### 9. The Finishing Touches (`FinishingTouchesGrid.jsx`)
- 4-column curated grid of accent pieces (Arc Pendant, Bedside Table, Arc Ottoman, Disc Side Table).

### 10. Find Your Palette (`MoodPaletteSwitcher.jsx`)
- Interactive room mood switcher with 3 distinct design directions (*Warm Neutrals*, *Earth Tones*, *Quiet Contrast*).

### 11. Editorial Vignettes & Journal (`EditorialStories.jsx` & `JournalSection.jsx`)
- Horizontal room story cards and editorial design articles with modal reader.

### 12. Slide-out Cart Drawer (`CartDrawer.jsx`)
- Free white-glove shipping progress bar ($500 threshold indicator).
- Quantity controls, finish indicators, and item removal.
- Promo discount voucher support (Use `SKL10` for 10% off).
- Order checkout simulation with encrypted checkout feedback.

### 13. Luxury Frosted Glass Footer (`Footer.jsx`)
- Full-bleed interior photography background with frosted glass overlay card.
- Brand watermark header `SKL Furniture.` with tagline *"Sree Krishna Steels & Furniture — Quality Craft & Everyday Living"*.
- Newsletter subscription (`The SKL Letter`) and back-to-top button.

---

## 🚀 Running the Project

### 1. Development Mode
To start the Vite development server:
```bash
npm run dev
```
Open `http://localhost:3000` (or the port shown in your terminal).

### 2. Production Build
To create an optimized production build:
```bash
npm run build
```

To preview the production build locally:
```bash
npm run preview
```
