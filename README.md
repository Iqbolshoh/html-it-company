# 🖥️ TechPro — IT Company Website

A modern, one-page landing site for a fictional IT solutions company, **TechPro**. 🚀 It presents the company's services, a project portfolio, animated stats, a "why choose us" section and a contact form, with a **light / dark theme** and a layout that works from 360 px phones to wide desktops.

Built as a single `index.html` with **HTML + Tailwind CSS + vanilla JavaScript**. No build step and no backend. ⚡ The interface text is in **Uzbek** (new Latin alphabet).

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-%2306B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-%23528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
  <img src="https://img.shields.io/badge/UI-Uzbek-blue.svg?style=for-the-badge" alt="Uzbek UI">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌗 **Light and dark theme** with an animated toggle. It follows the system setting on the first visit and remembers your choice in `localStorage`.
- 🦸 **Hero section** with a gradient headline, floating blobs, a code-editor mockup with progress bars, a "Top Rated" badge and a chat bubble.
- 🧩 **Three service cards** (websites, mobile apps, backend systems) with hover lift and icon animations.
- 🔢 **Animated counters** (projects, clients, years, team) that count up once the stats band scrolls into view.
- 💼 **Portfolio grid** of three case studies with a "details" overlay on hover.
- ✅ **"Why choose us"** list plus a technology grid (React, Vue.js, Node.js, Python, PostgreSQL, AWS).
- 📩 **Contact form** with required fields, email validation and an inline success message.
- 📰 **Newsletter form** in the footer with its own validation and confirmation.
- 📱 **Responsive navbar** that hides on scroll down and comes back on scroll up, plus a mobile menu.
- 🖱️ **Custom cursor** on desktop, a **loading screen** and a **back-to-top** button.
- ♿ **Accessible basics:** labelled form fields and named icon-only buttons.

## 📸 Screenshots

### 🦸 Hero

| Light | Dark |
| :---: | :---: |
| ![Hero, light theme](./screenshots/hero-light.webp) | ![Hero, dark theme](./screenshots/hero-dark.webp) |

### 🧩 Services

| Light | Dark |
| :---: | :---: |
| ![Services, light theme](./screenshots/services-light.webp) | ![Services, dark theme](./screenshots/services-dark.webp) |

### 🔢 Stats

The gradient stats band looks the same in both themes; the numbers count up when it scrolls into view.

![Animated stats band](./screenshots/stats.webp)

### 💼 Portfolio

| Light | Dark |
| :---: | :---: |
| ![Portfolio, light theme](./screenshots/portfolio-light.webp) | ![Portfolio, dark theme](./screenshots/portfolio-dark.webp) |

| Card hover with the details button |
| :---: |
| ![Portfolio card hover](./screenshots/portfolio-hover.webp) |

### ✅ About

| Light | Dark |
| :---: | :---: |
| ![About, light theme](./screenshots/about-light.webp) | ![About, dark theme](./screenshots/about-dark.webp) |

### 📩 Contact

| Light | Dark |
| :---: | :---: |
| ![Contact, light theme](./screenshots/contact-light.webp) | ![Contact, dark theme](./screenshots/contact-dark.webp) |

| Filled form | Sent, with the success message |
| :---: | :---: |
| ![Filled contact form](./screenshots/contact-filled.webp) | ![Contact form sent](./screenshots/contact-success.webp) |

### 📰 Footer and newsletter

| Light | Dark |
| :---: | :---: |
| ![Footer, light theme](./screenshots/footer-light.webp) | ![Footer, dark theme](./screenshots/footer-dark.webp) |

| Newsletter subscribed | Back-to-top button |
| :---: | :---: |
| ![Newsletter success](./screenshots/newsletter-success.webp) | ![Back-to-top button](./screenshots/back-to-top.webp) |

### 📱 Mobile (390 px)

| Hero | Hero, dark | Menu open |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-hero-light.webp" alt="Mobile hero" width="240"> | <img src="./screenshots/mobile-hero-dark.webp" alt="Mobile hero, dark" width="240"> | <img src="./screenshots/mobile-menu.webp" alt="Mobile menu" width="240"> |

| Services | Portfolio | About |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-services.webp" alt="Mobile services" width="240"> | <img src="./screenshots/mobile-portfolio.webp" alt="Mobile portfolio" width="240"> | <img src="./screenshots/mobile-about.webp" alt="Mobile about" width="240"> |

| Contact | Contact, dark | Footer |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-contact.webp" alt="Mobile contact" width="240"> | <img src="./screenshots/mobile-contact-dark.webp" alt="Mobile contact, dark" width="240"> | <img src="./screenshots/mobile-footer.webp" alt="Mobile footer" width="240"> |

## 🧭 Page Sections

| Anchor | Section |
| --- | --- |
| `#home` | 🦸 Hero with the call-to-action buttons |
| `#services` | 🧩 Services: websites, mobile apps, backend systems |
| (stats band) | 🔢 Animated counters |
| `#portfolio` | 💼 Recent projects |
| `#about` | ✅ Why choose us + technologies |
| `#contact` | 📩 Contact form, address, phones, emails, socials |
| `footer` | 📰 Quick links and the newsletter form |

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-it-company.git
cd html-it-company
```

### 2️⃣ Run it

Open `index.html` in a browser. It works straight from disk.

Or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

🌐 An internet connection is needed: Tailwind CSS (Play CDN), Font Awesome and the Inter font are loaded from CDNs. It runs as is on GitHub Pages, Netlify or any static host.

> ℹ️ The forms are a front-end demo: they validate input and show a confirmation, but nothing is sent to a server. Hook them up to your own API or a form service to receive messages.

## 🎨 Customizing

- 🎨 **Colors and fonts:** edit the `tailwind.config` block at the top of `index.html` (`primary`, `secondary`, `dark`, `darker`, `fontFamily`).
- ✏️ **Texts:** all content lives in `index.html`; search for the section comment (`<!-- Services Section -->`, `<!-- Portfolio Section -->` …).
- 🔢 **Counters:** change the `data-target` value on each `.counter` element.
- 🔗 **Contacts and socials:** update the address, phones, emails and the social links in the contact section.

## 🗂 Structure

```
html-it-company/
├── index.html      # The whole site: markup, Tailwind config and JavaScript
├── screenshots/    # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections, one page, anchor navigation.
- 💨 **[Tailwind CSS](https://tailwindcss.com) (Play CDN):** utility classes, custom colors and animations, class-based dark mode.
- ⚙️ **Vanilla JavaScript:** theme toggle, mobile menu, scroll effects, `IntersectionObserver` counters, form handling.
- 🎯 **[Font Awesome 6](https://fontawesome.com)** icons and the **[Inter](https://fonts.google.com/specimen/Inter)** font.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🌍 a Russian / English language switch;
- 📨 sending the contact form to a real endpoint;
- 🏗️ a compiled Tailwind build instead of the Play CDN for production;
- 🖼️ real project images and detail pages for the portfolio.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov.

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
