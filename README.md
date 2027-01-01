# GavSuchana

**A Marathi village information app for Undale, Karad, Satara, Maharashtra.**
Verified village notices, water and electricity alerts, emergency numbers, local shop offers and community posts — presented in simple Marathi that every villager can understand.

🔗 **Live app:** https://muse.ai/s/gavsuchana-jr6xw4xbxixsxmzn/YVr8c4UR8wNi5jsT2WZCU-axm9kGbaaJYmZkrZGksBE
👤 **Built by:** [Omkar Shinde](https://omkarshindee-portfolio.vercel.app) — AI/ML student and startup founder

---

## The problem

In a village, important information — gram panchayat notices, water timing, light cuts, lost-and-found, blood need — spreads by word of mouth or scattered WhatsApp forwards. It reaches people late, and nobody knows what is verified and what is rumour.

GavSuchana fixes this with one trusted place for village information, where every post shows **who posted it and their role**.

## Features

- **Verified notices** — gram sabha, school, programmes and village announcements, with search, categories and automatic expiry
- **Water & light alerts** — posted directly by the trusted Water Supply and Electrician roles
- **Emergency** — one-tap calling for emergency numbers, always one tap away
- **Lost & found and blood-need posts** — published after admin approval
- **Birthday wishes and condolences** — a dedicated, respectful community section with comments; condolence posts are always free
- **Shop offers** — local shop posters, offers and home-delivery information, with a queries section where customers ask and shopkeepers reply
- **Photo upload** on notices, shop posters and community posts
- **WhatsApp Share** on every notice, so important information spreads fast
- **Pin important notices** to the top, and a **Report button** for wrong information
- **A+ big letters** for elderly users, and a simple Marathi interface that keeps everyday English words (Home, Emergency, Offers, Profile) so it feels normal

## Trust and roles

Trust is the core of GavSuchana. Omkar, as developer and super admin, assigns every role and decides who can post what:

| Role | Can post |
|---|---|
| Sarpanch / Gram Panchayat | Panchayat notices |
| Electrician | Light / power alerts |
| Water Supply | Water alerts |
| Shopkeeper | Own shop poster and offers |
| Normal user | Requests a post — publishes after approval |

- Trusted roles publish directly; normal-user posts publish only after approval
- Nobody can post outside their assigned category
- Every post shows the poster's name and role; verified roles are marked **Verified**
- A developer-only panel manages custom roles, approvals, PIN resets, reports and premium requests
- Login is simple for villagers: **name + mobile number + PIN** (no OTP in v1), with lockout after repeated wrong PIN attempts
- Emergency information is never delayed for free users

## Pricing

| Plan | Price | What you get |
|---|---|---|
| Free | ₹0 | Notices, water/light alerts, emergency numbers, lost-and-found, blood-need, shop offers |
| Premium | ₹25/month | Important alerts early, no ads |
| Shop | ₹50/month | Shop poster and offers shown on top, home-delivery info |
| Birthday promotion | ₹25 | Village birthday post promotion |

Condolence posts are always free. Payments begin with manual UPI transfers; a payment gateway will be added only after real payment demand is proven.

## How it works

- **Live app (v1):** a hosted full-stack web app with real saved data — users, sessions, roles, posts, comments/queries, reports, emergency contacts and premium requests in a server database. It starts empty, with no sample notices.
- **This repository:** the interactive UI demo (`index.html`, open it in any browser — sample notices, no login) plus the product plan in [`docs/PRODUCT-PLAN.md`](docs/PRODUCT-PLAN.md).
- **Design:** deep purple glassmorphism, floating bottom navigation (Home, Notices, Emergency, Offers, Profile), Poppins with Devanagari support, and large, readable Marathi typography.

## Roadmap

1. **14-day pilot in Undale** — target 100 users, daily real notices, 5 shops
2. Feedback from villagers, shopkeepers and gram panchayat
3. Phase 2 (after the pilot works): phone OTP login, push notifications, UPI payment gateway, Android app, second village

## Author

**Omkar Shinde** — diploma student in AI/ML at Shree Santkrupa Institute of Engineering and Technology, Ghogaon, building products for real local problems.

- Portfolio: https://omkarshindee-portfolio.vercel.app
- GitHub: https://github.com/onkarshinde4309-ship-it
- Instagram: [@onkarshindeex](https://www.instagram.com/onkarshindeex)

---

© Omkar Shinde. All rights reserved.
