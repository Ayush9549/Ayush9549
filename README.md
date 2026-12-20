# 👋 Hi, I'm Ayush Kumawat! 
### Full Stack Developer & DevOps @ WAE (We Are Engineer)

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=22D3EE&center=true&vCenter=true&width=435&lines=Full+Stack+Developer;DevOps+%26+AWS;React+Native+Specialist;Building+Scalable+Solutions" alt="Typing SVG" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/-Full_Stack_Developer-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/-MERN_Expert-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/-DevOps_%26_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/-React_Native_Developer-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
</p>

---

### 🚀 About Me:
- 👨‍💻 **Full Stack Developer & DevOps** at **WAE (We Are Engineer)**.
- 🛠️ Expertise: **MERN Stack**, **Next.js**, **Supabase**, **React Native**.
- 📱 Building cross-platform mobile apps with **Expo** and publishing them on Google Play and the App Store.
- ☁️ DevOps on **AWS**: Docker, GitHub Actions CI/CD, ECS, EC2, S3, daily backups and server hardening.

---

### 📌 Highlights:
- 🧩 Own the delivery cycle for **10+ web and mobile products** (coding, testing, deployment, databases, releases).
- 📲 Shipped **8+ Android and iOS apps** with Expo EAS and Capacitor.
- 🔁 Moved two Supabase projects (**74 tables, 76 auth users, 143 storage files**) to self-hosted Supabase on AWS EC2, and compared rows and content hashes of every table to confirm both databases match.
- 🔐 **Daily encrypted backups** to a private, versioned S3 bucket, SSH key-only access, fail2ban, closed database ports and JWT key rotation.
- 🚦 GitHub Actions CI/CD for Growati: tests, Docker build to ECR, ECS deploy with OIDC and **one-click rollback**, plus **25+ Bun test files**.

---

### 🛠️ My Tech Stack:

<div align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,js,nodejs,express,bun,supabase,postgres,mongodb,mysql,redis,php,html,css,tailwind,aws,firebase,docker,git,github,figma" />
</div>

---

### 📊 GitHub Analysis Dashboard:

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Ayush9549&show_icons=true&theme=dracula&hide_border=true" alt="GitHub Stats" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Ayush9549&theme=dracula&hide_border=true" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/22D3EE/Ayush9549" alt="Contribution Graph" />
</p>

---

### 🏆 Featured Projects (built with the WAE team):

<div align="center">

| Project | Description | Links / Platforms |
| :--- | :--- | :--- |
| **Growati** | AI tool for YouTube post-production: thumbnails, titles, descriptions and chapters with version history. | [Visit Web](https://growati.com) |
| **BizBill** | Restaurant billing and POS with PDF invoices, WhatsApp delivery, loyalty stamp cards and staff salary panel. | [Visit Web](https://billing.magicaltreat.com) |
| **FestBuzz** | College fest platform: events, ticket sales, QR check-in, multi-round judging and PDF certificates. | [Visit Web](https://www.festbuzz.in) |
| **ShareItClub** | Book exchange app with distance search, real-time chat and a points system. | [Play Store](https://play.google.com/store/apps/details?id=com.shareitclubs) / [App Store](https://apps.apple.com/in/app/shareit-club-book-sharing/id6761313329) |
| **WAE Social** | Student community app: feed, chat, clubs, jobs, news and a coin wallet. | [Visit Web](https://app.wae.social) / [Play Store](https://play.google.com/store/apps/details?id=com.waeapps.social) |
| **TextTileTrade** | B2B textile app with OTP login, chat, group chats, broadcast lists and GSTIN-verified business profiles. | [Visit Web](https://textiletrade.in) / [Play Store](https://play.google.com/store/apps/details?id=com.textiletrade.in) / [App Store](https://apps.apple.com/in/app/textile-trade/id6764899520) |
| **HyrUp** | Home services marketplace with live booking, chat, worker onboarding (Aadhaar OCR, DigiLocker) and customer and worker apps. | [Visit Web](https://www.hyrup.co.in) / [Worker App](https://hyrup-worker-app.vercel.app/) / [Play Store](https://play.google.com/store/apps/details?id=com.hyrup.worker&pli=1) |
| **WAE Academy & ERP** | ERP and LMS for admins, franchisees and students with certificates, Zoho invoicing and live classes. | [Visit Web](https://weareengineer.com) / [ERP & LMS](https://resources.weareengineer.com) / [Colleges Portal](https://colleges.weareengineer.com) |
| **Dlabs** | Diagnostic lab test booking platform with website, customer app and rider app. | [Visit Web](https://www.dilatelabs.com) / [Play Store](https://play.google.com/store/apps/details?id=com.lokesh_kabra.dlabs_app) / [Rider App](https://play.google.com/store/apps/details?id=com.lokesh_kabra.dlabs_rider) |
| **Magical Treat** | Food ordering platform with customer and partner apps, wallet, coupons and loyalty stamps. | [Visit Web](https://www.magicaltreat.com) / [Play Store](https://play.google.com/store/apps/details?id=com.magicaltreat.app) |
| **RoastNest** | React feedback widget published on npm (`@roastnest/react`); I built its referral module. | [Visit Web](https://roastnest.com) |

</div>

---

### 🔍 What I built in each project:

<details>
<summary><b>Growati</b>: AI tool for YouTube post-production</summary>

- Stack: Next.js, Bun, ElysiaJS, Drizzle ORM, PostgreSQL, Redis, AWS (ECS, ECR, Bedrock, Transcribe), Gemini, Docker, GitHub Actions.
- Generates thumbnails, titles, descriptions and chapters for a video and saves every version so users can compare or revert.
- Built **credit billing with Dodo Payments**, AppSumo codes, YouTube OAuth, team roles, the PWA frontend, the admin panel and **an MCP server for AI agents**.
- Built onboarding: Google and email-OTP signup, a **9-step wizard** that saves progress at each step, and an SSE generation backend (Gemini first, Bedrock fallback with retries). Credits include a **25-credit signup bonus** and a **50-credit referral reward** via webhook.
- Built hourly lifecycle email campaigns in the worker, static pages for the free tools and a two-step account deletion flow.
- Built the affiliate program: **30-day last-click attribution**, self-referral protection, checkout discount, a commission ledger with a **7-day refund hold** driven by signed Dodo webhooks and cron jobs, **weekly payout batching**, an affiliate dashboard and an admin console.
</details>

<details>
<summary><b>WAE Academy & ERP</b>: ERP and LMS</summary>

- Stack: Next.js, TypeScript, Express, Supabase (PostgreSQL), Docker, AWS App Runner, Puppeteer, Zoho API.
- Rebuilt the existing platform end to end and added many new pages (admin, master franchisee, unit franchisee and student roles with a JWT and Supabase Auth hierarchy), plus **most of the backend**.
- **Puppeteer certificate generator** with email delivery, **Zoho Books invoicing** and live classes through Jitsi. The backend runs in Docker on AWS App Runner.
- Also worked on the WAE Academy website: polished the existing site, built the missing pages, and **moved the Firebase logic to Supabase** with a compatibility layer so the existing code kept working without a rewrite.
</details>

<details>
<summary><b>WAE Social</b>: student community app</summary>

- Stack: React Native (Expo Router), TypeScript, Supabase Realtime, Firebase Auth, Razorpay, EAS.
- Rebuilt the existing app end to end and added many new pages (courses, wallet, chat, jobs board, notifications, voice notes), plus **most of the backend**.
- Feed, chat, clubs, jobs, news and a coin wallet; Academy course purchases with Razorpay, Firebase phone login, push notifications and English, Arabic and Turkish support.
- **Cut realtime load** by moving likes, comments and connections from `postgres_changes` subscriptions to broadcast channels.
</details>

<details>
<summary><b>HyrUp</b>: home services marketplace</summary>

- Stack: Next.js, TypeScript, Express, Socket.io, Supabase, Google Maps API, Cashfree, Capacitor.
- Built the original web platform, both Android apps (customer and worker, Capacitor) and **about half of the backend**: live booking requests, real-time chat, push notifications, worker registration with **Aadhaar OCR and DigiLocker**, and Cashfree payments.
</details>

<details>
<summary><b>Magical Treat</b> and <b>BizBill</b>: ordering and restaurant billing</summary>

- Magical Treat stack: React Native (Expo), React + Vite, Node.js/Express, Supabase, Razorpay, PhonePe.
- Built the customer app, the partner app, the admin dashboard and **most of the backend** (ordering system, wallet, coupons, loyalty stamps, table QR ordering, WhatsApp and scheduled notifications), plus dine-in ordering and order history on the website.
- BizBill stack: MongoDB, Express, React (Vite), Node.js, Razorpay, WhatsApp Business API, PDFKit.
- Built the restaurant side of BizBill: dashboard, POS tables, restaurant registration and login, WhatsApp notifications and custom alerts, loyalty stamp cards, nearby alerts and a staff salary panel. The software has PDF invoices, WhatsApp delivery, Excel import/export, tax reports and **five user roles**.
</details>

<details>
<summary><b>TextTileTrade</b>: B2B textile app</summary>

- Stack: React Native (Expo), TypeScript, Node.js/Express, Supabase, Next.js, React (Vite), MSG91, Cashfree, AWS App Runner.
- Built a large part of the mobile app (OTP login, chat with media and voice messages, groups and invite deep links, profile and business registration, explore) and the backend (MSG91 OTP, Cashfree GSTIN verification, blocking, reporting and automated moderation, account deletion), plus the admin panel and the website's deep-link and download pages.
</details>

<details>
<summary><b>Dlabs</b>, <b>FestBuzz</b>, <b>ShareItClub</b>, <b>RoastNest</b> and more</summary>

- **Dlabs** (React.js, Expo/React Native, Node.js/Express, MongoDB, Razorpay, Google Maps API): built the customer app and the rider app, major parts of the website (cart and payment, sign-in, orders, profile, prescription upload) and the rider APIs. The platform has **slot locking** and report uploads.
- **FestBuzz** (Next.js, Node.js, MongoDB, AWS S3, Easebuzz): built QR check-in and attendee management, the judging dashboard and scoring pages, and certificate generation (PDF on S3), in a larger team. The platform has **seven roles** and multi-round judging.
- **ShareItClub** (React Native, TypeScript, Node.js, MongoDB, AWS S3, Socket.io): worked on the mobile app (home, chat, wishlist, location and pickup, referral and convert-leaves screens), the points system, chat and search in the backend, and the book-share deep-link page. Distance search uses MongoDB geospatial queries.
- **RoastNest** (React, TypeScript, Rollup): built the referral module (referral card, popup and button, lifecycle, event queue, local storage and API client) of this npm-published feedback widget.
- **WAE Company Platform** (companies.weareengineer.com): built the company signup and payment flow and the Listmonk email integration for the hiring portal.
- **WAE Ecosystem Showcase** (weareengineer.com): built landing page sections (scroll-driven hero video, physics-animated footer, app grid, history, FAQ), the growth-partner page and SEO metadata.
</details>

---

### 🌐 Social Connect:

<div align="center">
  <a href="mailto:ayushkumawat9549@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://linkedin.com/in/ayush-kumawat05">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/Ayush9549">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://x.com/AyushKu55022956">
    <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" />
  </a>
</div>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Ayush9549&label=Profile%20Views&color=0e75b6&style=flat-square" alt="Profile Views" />
</div>
