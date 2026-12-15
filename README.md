# 🛍️ MyStore — Angular E-Commerce Application

A responsive single-page e-commerce storefront application built with **Angular (v17)** and **TypeScript**, allowing users to browse products, inspect item details, manage a shopping cart, and complete validated checkout forms.

> Developed as part of the **Udacity Full Stack JavaScript Developer** Nanodegree program.

---

## ✨ Key Features
- **Product Catalog & Detail Views:** Clean product listing with individual item detail pages via Angular routing.
- **Shopping Cart Management:** Dynamic cart state to add items, update quantities, remove products, and calculate order totals.
- **Validated Checkout Flow:** Form validation for customer shipping and payment details with order confirmation feedback.
- **Modular Architecture:** Organized Angular components, services, TypeScript models, and unit testing setup.

---

## 🛠️ Tech Stack
- **Framework:** Angular (v17.3)
- **Language:** TypeScript
- **Markup & Styling:** HTML5, CSS3
- **Testing:** Karma & Jasmine

---

## 📂 Project Structure
```text
├── src/
│   └── app/              # Components, services, models & routing modules
├── angular.json          # Angular workspace & build configuration
├── karma.conf.js         # Karma test runner configuration
├── tsconfig.json         # TypeScript compiler configuration
└── package.json          # Dependencies & npm scripts
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Walaessam27/MyStore.git
   cd MyStore
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   ng serve
   ```
   Navigate to `http://localhost:4200/` in your browser.

4. **Run unit tests**
   ```bash
   ng test
   ```
