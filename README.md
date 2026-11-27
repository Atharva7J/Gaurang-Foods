# Gaurang Foods

A web platform for Gaurang Foods, a tiffin mess. It replaces the manual WhatsApp order flow with an online ordering site and an owner dashboard.

## The problem

Every day the owner:
1. Receives tiffin orders as WhatsApp replies
2. Counts orders and calculates ingredient quantities
3. Writes each customer's name on a paper chit
4. Packs and delivers the tiffins

This takes hours and is error-prone.

## The solution

**Customer side**
- View the menu and prices
- Order tomorrow's tiffin in one tap
- Pause or skip dates
- Light, Dark, and Devotional themes
- Reviews, greetings, and loyalty rewards

**Owner / admin side**
- Dashboard with today's, weekly, and all-time orders and revenue
- Automatic ingredient calculator (chapatis, rice, dal, sabji, salad)
- Printable A4 chit sheets: 30 names per page, cut and stick on parcels
- Daily profit report (print or PDF)
- Loyal customer list and subscription plans

## Tiffin types

| Type | Contents |
|---|---|
| Full Rice Plate | 4 chapatis, rice, dal, 1 sabji |
| Mini Rice Plate | 2-3 chapatis, rice |
| Sabji Bhaji | 4 chapatis, bhaji |

## Tech stack

- Frontend: Next.js, Tailwind CSS, shadcn/ui
- Database and auth: Supabase (PostgreSQL)
- Charts: Recharts
- PDF export: jsPDF or react-pdf
- Payments: Razorpay (UPI QR and pre-payment)
- Hosting: Cloudflare Pages

## Getting started

```bash
git clone https://github.com/Atharva7J/Gaurang-Foods.git
cd Gaurang-Foods
npm install
cp .env.example .env.local   # then fill in your keys
npm run dev
```

Open http://localhost:3000.

## Environment variables

See `.env.example`. Never commit `.env.local`.

## Project status

Early development. MVP in progress. See `docs/PRD.md` for the full plan.

## License

Private. All rights reserved.
