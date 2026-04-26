# 🚀 MANIT E-CELL Hackathon Project

A full-stack web application developed for the **MANIT E-CELL Hackathon**. This platform is designed to assist students with campus placement preparation, featuring interactive quizzes, resource sharing, and company-specific preparation materials (TCS, Wipro, Cognizant, etc.).

## ✨ Key Features

* **User Dashboard (`DASH.Html`):** A centralized hub for users to track their progress and access resources.
* **Interactive Quiz Engine:** Test your knowledge with dynamically generated quizzes (`quiz.html`, `quiz.js`).
* **Resource Center:** View and download placement preparation materials and PDFs (`resource.html`, `pdf.html`).
* **User Registration:** Secure signup and login functionality (`registration.js`, `form.html`).
* **Database Integration:** Utilizes Prisma ORM for structured, reliable database management (`schema.prisma`).

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend:** Node.js
* **Database / ORM:** Prisma (`schema.prisma`)
* **Package Management:** npm (`package.json`)

## 📂 Project Structure

```text
├── Backend/                 # Server-side logic and database schemas
│   ├── data.js              # Data handling/mock data
│   ├── quiz.js              # Backend quiz logic and API
│   ├── registration.js      # User authentication/registration logic
│   └── schema.prisma        # Prisma ORM database schema
├── Frontend/                # Client-side interface and assets
│   ├── DASH.Html            # Main user dashboard
│   ├── form.html / form.js  # Frontend registration/login forms
│   ├── quiz.html            # Quiz interface
│   ├── resource.html        # Study materials page
│   ├── pdf.html             # PDF viewer interface
│   └── media/               # Company logos and UI images
├── index.html               # Main landing page
└── package.json             # Node.js dependencies and scripts
