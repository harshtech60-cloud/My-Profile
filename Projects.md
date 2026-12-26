# 🚀 Projects

Here are the AI applications, hackathon builds, and full-stack web projects I have built so far.

---

### 1. 🛡️ Investor Scam Check — Pre-payment Risk Checker
**Arthaton Finance Hackathon** | *Team Project*  
**Tech Stack:** React, Express, Google Gemini API, Google AI Studio

- Built a web app that screens pasted messages, screenshots, links, and UPI QR codes for investment-scam warning signs (guaranteed returns, urgency, fee demands, fake SEBI claims, lookalike domains) across **12 languages**, with direct hand-offs to official **SEBI, RBI, and 1930 cyber-crime portals**.
- Designed an explainable browser-side rule engine that highlights the exact phrases behind each flag, paired with optional, consent-gated **Gemini review** and **Gemini Vision** for screenshot reading.
- Implemented privacy-first **PII redaction** (OTPs, PINs, card numbers) before any AI call, with zero server-side data storage.
- Evaluated on 50 synthetic examples achieving **90% accuracy** (**95.8% precision**, **85.2% recall**), transparently documenting known regional-language misses and a false positive.

---

### 2. 🔄 Brightloop — Subscription Management System
**Odoo Hackathon (October 2026)** | *Team of 3*  
**Tech Stack:** Web Application / Subscription Lifecycle & Billing

- Collaborated in a 3-person team to build a subscription lifecycle and billing platform designed to replace manual spreadsheet tracking.
- Solved common operational bottlenecks including missed renewals, slow invoicing, and manual payment reconciliation.

---

### 3. 🎨 Portfolio1 (Kage — Secret Pathways Interactive Portfolio)
**Personal Web Project** | *Solo Project*  
**Tech Stack:** React, TypeScript, Vite, Three.js, Custom Shaders & CSS [0.1.7]

- Built an atmospheric, Japanese-inspired interactive portfolio (`portfolio/` / `kage.html`) featuring layered parallax visuals, custom typography, and **Three.js** rendering [0.1.7].
- Engineered modular landing-page frame and recipe components in TypeScript (`LandingPageFrame.tsx`, `pageRecipes.ts`) alongside optimized WebP foreground and environment assets [0.1.7].
- Integrated direct document hosting for resume and hackathon certification previews, configured for deployment on **Netlify** [0.1.7].

---

### 4. 📚 Ashen Press — Library Management System
**Full-Stack Role-Based Web Application** | *Solo Project*  
**Tech Stack:** React, TypeScript, Vite, Custom CSS & Shaders [0.1.8]

- Built a complete multi-role library management platform featuring dedicated portals and authentication flows for **Members**, **Staff/Librarians**, and **Admins** (`ProtectedRoute.tsx`, `auth.tsx`) [0.1.8].
- **Member Portal:** Allows borrowers to browse the book catalog, check real-time book availability (`bookAvailability.ts`), manage active loans, view borrowing history, and access a digital library card [0.1.8].
- **Staff & Admin Dashboards:** Supports book issuing and returns, catalog inventory management, member management, order tracking, and staff payroll administration [0.1.8].

---

### 5. 🍔 Swiggy Squad — MCP-Powered Group Ordering & Wing-Pool App
**Full-Stack Next.js & MCP Prototype** | *Solo / Hackathon Project*  
**Tech Stack:** Next.js, TypeScript, React, Model Context Protocol (MCP) [0.1.9]

- Built a multi-step collaborative food-ordering workflow featuring **QR-code squad invites** (`/join/[code]`), shared group carts, a campus **Wing-Pool** pickup system, and automated bill-splitting logic (`splitMath.ts`) [0.1.9].
- Integrated a **Model Context Protocol (MCP)** mock engine and live **MCP Inspector Panel** (`swiggyMcpMock.ts`, `McpInspectorPanel.tsx`) alongside real-time gate-runner order tracking and operations views (`SwiggyOpsView.tsx`) [0.1.9].
- Verified end-to-end checkout, pickup slots, split math, and order lifecycles using automated TypeScript validation scripts [0.1.9].

---

### 💡 Other Projects
- **Fantasy Character Generator** — Full-stack app built with React, Express, Tailwind CSS, and Google Gemini API (image + text generation) for creating and saving RPG characters [0.1.2].
- **Multiple Number Guesser Game** — Console-based Java game built to practice core logic, loops, and problem-solving [0.1.2].

---

[⬅️ Back to Introduction](./Introduction.md) | [🛠️ View Skills](./Skills.md) | [🏅 View Certifications](./certificates.md)
