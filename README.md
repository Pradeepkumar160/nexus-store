# NEXUS — Future Tech Store 🚀

<div align="center">

![NEXUS Logo](./logo.svg)

**A fully functional, immersive 3D e-commerce store built with pure HTML, CSS & JavaScript.**  
No frameworks. No build tools. Just open `index.html` and it works.

[![Live Demo](https://img.shields.io/badge/Live-Demo-7c6fff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pradeepkumar160.github.io/nexus-store)
[![GitHub Stars](https://img.shields.io/github/stars/pradeepkumar160/nexus-store?style=for-the-badge&color=7c6fff)](https://github.com/pradeepkumar160/nexus-store/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-3de8cf?style=for-the-badge)](./LICENSE)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%2FCSS%2FJS-f9c846?style=for-the-badge)](./index.html)

</div>

---

## 📸 Screenshots

### 🏠 Hero — Scroll-to-Zoom 3D Effect
![Hero Section](./screenshots/hero.svg)

### 🛍️ Store — Product Grid with 3D Tilt Cards
![Store Section](./screenshots/store.svg)

### 🔍 Product Detail — 3D Drag & Floating Spec Labels
![Product Detail Modal](./screenshots/product-detail.svg)

### 🛒 Cart Sidebar
![Cart](./screenshots/cart.svg)

### ⚙️ Admin Panel — Full Product Management
![Admin Panel](./screenshots/admin.svg)

---

## ✨ Features

### 🎨 Visual & 3D Effects
| Feature | Description |
|---|---|
| **Scroll-to-Zoom Hero** | Page zooms + blurs as you scroll down — true parallax depth |
| **3D Card Tilt** | Product cards respond to mouse position with live X/Y rotation |
| **Drag-to-Rotate Modal** | Click any product → 3D object spins with inertia on drag/touch |
| **Floating Spec Labels** | Animated labels with pulsing dots point to product features |
| **Ambient Orbs** | Glowing background orbs drift across the page |
| **Custom Cursor** | Smooth lag-ring cursor with hover state changes |
| **Scroll Animations** | Feature cards fade in on scroll via IntersectionObserver |

### 🛒 E-Commerce
| Feature | Description |
|---|---|
| **15 Products** | Phones, Laptops, Headphones, Watches, Tablets, Cameras, Speakers, Gaming, Accessories, TV, AR |
| **Category Filter** | Filter products by category with animated pill buttons |
| **Product Detail Modal** | Full spec sheet, color swatches, rating, discount badge |
| **Shopping Cart** | Slide-in sidebar, qty controls, free shipping logic, checkout |
| **Wishlist** | Heart toggle on every product card |
| **localStorage** | Cart, products, and settings persist across browser sessions |

### ⚙️ Admin Panel
| Feature | Description |
|---|---|
| **Add Products** | Full form — name, category, price, badge, emoji, colors |
| **Edit Products** | Click Edit on any product to pre-fill the form |
| **Delete Products** | Remove products with confirmation |
| **Unlimited Specs** | Add as many spec rows as you want |
| **Floating Labels** | Add custom spec labels shown in the 3D modal |
| **Store Settings** | Change name, currency symbol, accent color, hero text |
| **📧 Email Setup** | Connect EmailJS — enter keys directly in the Admin UI |
| **Subscriber List** | View all collected email subscribers in Admin |

### 📧 Email Subscription
- Real emails to your Gmail via **EmailJS** (free, no backend needed)
- Subscriber list saved to localStorage
- Duplicate detection — same email can't subscribe twice
- Error handling with clear messages

---

## 🚀 Quick Start

### Option 1 — Just open it
```bash
# Clone the repo
git clone https://github.com/pradeepkumar160/nexus-store.git

# Open in browser — that's it!
open index.html
```

### Option 2 — Serve locally
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Then open http://localhost:8000
```

> **No npm install. No build step. No dependencies to install.**  
> Everything runs in the browser from a single HTML file.

---

## 📁 File Structure

```
nexus-store/
│
├── index.html              ← Entire app (HTML + CSS + JS)
├── logo.svg                ← NEXUS brand logo (Option 3)
├── README.md               ← You are here
├── LICENSE                 ← MIT License
│
└── screenshots/
    ├── hero.svg            ← Hero section screenshot
    ├── store.svg           ← Product grid screenshot
    ├── product-detail.svg  ← 3D detail modal screenshot
    ├── cart.svg            ← Cart sidebar screenshot
    └── admin.svg           ← Admin panel screenshot
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Semantic structure, single-file architecture |
| **CSS3** | Custom properties, Grid, Flexbox, animations, backdrop-filter |
| **Vanilla JavaScript** | All interactivity — zero frameworks |
| **EmailJS** | Free email delivery (no backend server needed) |
| **localStorage** | Client-side data persistence |
| **Google Fonts** | Syne (headings) + DM Sans (body) |
| **SVG** | Product illustrations, logo, decorative elements |

---

## 📧 Email Setup (EmailJS — Free)

To receive real emails when someone subscribes:

1. Go to [emailjs.com](https://www.emailjs.com) → Create free account
2. **Email Services** → Add New Service → Gmail → Connect your account → copy **Service ID**
3. **Email Templates** → Create New Template → set body to:
   ```
   New subscriber: {{subscriber_email}}
   Store: {{store_name}}
   Time: {{message}}
   ```
   Copy the **Template ID**
4. **Account → API Keys** → copy your **Public Key**
5. Open your NEXUS site → **⚙ Admin** → **📧 Email Setup** → paste all 3 keys → Save

✅ Every new subscriber triggers an instant email to your Gmail!

---

## 🎨 Customization

### Change Store Name & Colors
Click **⚙ Admin** → **Settings** tab:
- Store name, currency symbol
- Accent color (color picker)
- Hero headline & subtext

### Add Your Own Products
Click **⚙ Admin** → **Add / Edit** tab:
- Fill in name, category, price, description
- Add spec rows (unlimited)
- Add floating labels for the 3D modal
- Use any emoji as the product icon

### Change the Logo
Replace the `<div id="navLogo">` text in `index.html` with:
```html
<img src="logo.svg" height="36" alt="Your Store Name"/>
```

---

## 📦 Products Included (15)

| # | Product | Category | Price |
|---|---|---|---|
| 1 | Nexus Pro 15 | Smartphone | ₹89,999 |
| 2 | Nexus Blade X | Laptop | ₹1,49,999 |
| 3 | Nexus Aura X | Headphones | ₹34,999 |
| 4 | Nexus Watch Ultra | Smartwatch | ₹49,999 |
| 5 | Nexus Tab Pro | Tablet | ₹79,999 |
| 6 | Nexus Lens 1 | Camera | ₹1,24,999 |
| 7 | Nexus Boom Max | Speaker | ₹19,999 |
| 8 | Nexus Buds Pro | Headphones | ₹22,999 |
| 9 | Nexus Pad 55 | TV | ₹69,999 |
| 10 | Nexus Ring Pro | Accessories | ₹12,999 |
| 11 | Nexus GamePad X | Gaming | ₹8,999 |
| 12 | Nexus Frame 4K | Camera | ₹39,999 |
| 13 | Nexus AirPurifier X | Accessories | ₹18,999 |
| 14 | Nexus Desk Mat Pro | Accessories | ₹3,999 |
| 15 | Nexus View AR | Accessories | ₹1,89,999 |

---

## 🌐 Deploy to GitHub Pages (Free Hosting)

1. Push this repo to GitHub
2. Go to **Settings** → **Pages**
3. Source: **Deploy from branch** → `main` → `/ (root)`
4. Click **Save**
5. Your site is live at `https://yourusername.github.io/nexus-store` 🎉

---

## 📄 License

MIT License — free to use, modify and distribute.  
Built by **Pradeep Kumar** · [GitHub](https://github.com/pradeepkumar160)

---

<div align="center">
  <strong>⭐ If you found this useful, please star the repo!</strong><br/><br/>
  Made with ❤️ and Claude AI
</div>
