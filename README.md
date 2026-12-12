# Ledgerline: Business Management Dashboard

A clickable prototype of a small-business management web app: admin login, dashboard, customers, products and services, sales with GST invoices, and reports.

**Live demo:** https://ymahak.github.io/Ledgerline-business-dashboard/
Demo login (pre-filled): `admin@demo.in` / `demo123`

![Dashboard](screenshots/dashboard.png)

## Features

- **Admin login** with a demo account
- **Dashboard:** this month's sales against a monthly target, change against the same days last month, a 6-month revenue chart, sparkline KPI cards, payment-collection donut, top products and top customers
- **Customer management:** add, edit and search customers; see invoices, total billed and amount due for each one
- **Products and services:** pricing, GST rate (0–28%), units and quantity sold
- **Sales and billing:** record a sale with several line items and live GST totals, generate a tax invoice (stamped PAID or UNPAID), mark invoices as paid, copy an invoice as text
- **Reports:** filter by period; total billed, net sales, GST collected, average invoice, sales by customer and by item, and a monthly summary
- Responsive from desktop down to a 360px phone, with light and dark themes and reduced-motion support

| Login | Invoice | Mobile |
|---|---|---|
| ![Login](screenshots/login.png) | ![Invoice](screenshots/invoice.png) | ![Mobile](screenshots/mobile.png) |

## Tech

This prototype is a single, dependency-free `index.html` (HTML, CSS and vanilla JavaScript). Data is sample data and is stored in the browser's `localStorage`, so it resets per device.

The production version is designed as a MERN app:

| Layer | Plan |
|---|---|
| Frontend | React.js (responsive), React Router |
| API | Node.js + Express REST API |
| Database | MongoDB (Mongoose models: User, Customer, Product, Invoice) |
| Auth | bcrypt-hashed passwords, JWT sessions |
| Deployment | Vercel (frontend), Render (API), MongoDB Atlas |

## Run locally

Open `index.html` in any browser. No build step is needed.

## Author

**Mahak Yadav**, full-stack MERN and React Native developer
[GitHub](https://github.com/ymahak) · [LinkedIn](https://linkedin.com/in/mahak-yadav-y)

Built with an AI-assisted workflow (Claude, Cursor). All business names, people and figures in the demo are sample data.
