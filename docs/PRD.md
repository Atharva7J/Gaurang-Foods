# Product Requirements: Gaurang Foods Platform

## 1. Goal
Replace manual WhatsApp tiffin ordering and chit writing with a web app that takes orders, calculates quantities, and prints packing labels.

## 2. Users
- **Customers** (ages 25-70): order tiffins, view menu, manage profile
- **Owner (Gaurang)**: runs daily operations, views analytics
- **Developer (Atharva)**: maintains the platform

## 3. MVP scope (must have for launch)
- [ ] Menu page with 3 tiffin types and prices
- [ ] Order for tomorrow, one-tap "same as last time"
- [ ] Skip or pause dates
- [ ] Phone OTP login
- [ ] Owner dashboard: today's orders and revenue
- [ ] Ingredient calculator
- [ ] A4 chit sheet PDF (30 labels per page)
- [ ] Light and Dark themes

## 4. Out of scope (later phases)
- Devotional theme
- Gamification (streaks, badges, leaderboard)
- Reviews and greetings
- AI chatbot for owner summaries
- Subscription billing
- Razorpay payments (start with UPI QR)
- Route optimizer and churn alerts

## 5. Business rules
- Orders must be placed before a fixed cutoff time (TODO: set time, e.g., 9 PM)
- Subscription pricing: Rs 2000/month (1 tiffin/day), Rs 4400/month (2 tiffins/day)
- Ingredient rules: 1 full plate = 4 chapatis; calculate totals per day

## 6. Success metrics
- Owner stops writing chits by hand within 2 weeks of launch
- Daily order count matches WhatsApp count
- Chit sheet prints correctly on A4 at Xerox

## 7. Open questions
- Exact order cutoff time
- Delivery area list
- Payment method at launch (cash, UPI QR)
