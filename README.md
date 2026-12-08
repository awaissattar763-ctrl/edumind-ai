# EduMind AI — School Management System

Concept demo of a complete school management ERP for **EduMind International School, Model Town, Lahore**.

- **Live demo (Vercel):** https://edumind-ai-beige.vercel.app/
- **Live demo (GitHub Pages):** https://awaissattar763-ctrl.github.io/edumind-ai/
- **Stack:** single self-contained HTML file, client-side JavaScript only — no backend, no build step.
- **Data:** December 2026 demo data in Pakistani Rupees (Rs.), 24 students (Grades 6–10), 10 teachers.

## Role-based portals (demo Gmail + password login)

Use one of these demo Gmail addresses with the shared demo password provided by the demo owner:

- Admin: `admin.edumind@gmail.com`
- Principal: `principal.edumind@gmail.com`
- Staff: `staff.edumind@gmail.com`
- Parent: `parent.edumind@gmail.com`

| Role | Who | What it shows |
|---|---|---|
| **Admin** | Mr. Naveed Akhtar — System Administrator | Full system control — users & roles, settings, academic year, fee structure, everything |
| **Principal** | Dr. Ayesha Rahman — Principal | Whole-school KPIs, class-wise attendance, teacher performance, fee collection, alerts, approvals |
| **Staff Hub** | Teacher — Mr. Rashid (Maths) · Accountant — Ms. Fatima Noor · Guard — Mr. Aslam Khan · Receptionist — Ms. Hina Tariq | Teaching staff (classes, attendance, marks, homework) and non-teaching staff (fee collection, receipts, dues; visitors, gate log, pickups, bus status; front desk, library) |
| **Parent** | Mr. Tariq Khan | Child selector (Ahmed + Maryam Khan), attendance, fees, report card, notices, message teacher |

Report cards download as real PDFs, generated in the browser — no server needed.

All numbers are computed from one shared dataset, so attendance, fees, alerts and report cards always agree. `noindex` is set — this is a concept demo, not a live school system.
