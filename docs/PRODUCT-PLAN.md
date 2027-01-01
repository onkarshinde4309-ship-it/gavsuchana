# GavSuchana — Product Plan

First village: **Undale, Karad taluka, Satara district.**
Rule: plan first, then execute. One village first; if it works, the next village. No big spending before real use.

## Goal of v1

A workable Marathi web app opened from a link (no Play Store first), with real saved data instead of sample notices.

**Success test:** a 14-day pilot in Undale — 100 users, daily real notices, 5 shops willing to pay a small amount.

## Built in v1

- 5 tabs: Home · Notices · Emergency (centre, bigger, red) · Offers · Profile, with Search/Notification glass circles and A+ big letters
- Real saved data: notices, categories, search, notice expiry, poster name and role on every post
- Login: name + mobile number + PIN, no OTP, with lockout after repeated wrong PIN attempts; super admin can reset a forgotten PIN
- Roles controlled by the developer/super admin: Sarpanch/Gram Panchayat, Electrician, Water Supply, Village Head, Shopkeeper, Normal User — nobody posts outside their category
- Developer Panel: create custom roles, choose their categories and whether they publish directly or need approval, allocate/remove roles, approve posts, reset PINs, view reports and premium requests
- Publishing rule: trusted roles publish directly; normal-user posts (lost-and-found, blood-need, birthday wishes, condolences) and shop offers publish after approval
- Emergency: tap-to-call numbers, emergency notices to everyone at the same time — never delayed for free users
- Birthday wishes and condolences: full-width poster cards, comments only, admin moderation; condolence posts always free, family permission, no ads/offers beside it
- Shop posts: poster, offer, home-delivery info, queries section with shopkeeper replies
- Photo upload, WhatsApp Share on every notice, notice expiry, pin important notices, report button for false information
- Premium shown with prices (₹25/month user, ₹50/month shop, ₹25 birthday), payment collected manually by UPI first
- Notifications in v1: in-app notification list + WhatsApp sharing of important notices

## Not in v1

Android/Play Store app, phone OTP, payment gateway, ads, multiple villages, chat between users, online ordering/payment for shops.

## Design

- Deep Purple primary, Muted Purple secondary, Lavender surfaces, Clean White background, Pink accent for offers/premium; Emergency stays clear red
- Strong glassmorphism: translucent floating bottom bar and cards, soft blur, thin borders — with readable text
- Marathi-first labels, keeping everyday English words villagers already use (Home, Emergency, Offers, Profile, Search, Notification, Premium, Comment, Queries, Light, School)
- Poppins with Devanagari support, big readable type, A+ option for elderly users
- It must not look AI-made: one font family, consistent spacing and icons, real local labels, no random emojis as icons

## Trust and safety rules

- Every post shows who posted it and their role; verified roles marked Verified
- Super admin can remove any post, comment, query or role anytime
- Blood-need and emergency posts: fast admin check; contact number shown only with the poster's permission
- No fake urgency, no delayed emergency information for premium

## Phase 2 (only after the pilot works)

Phone OTP login, push notifications, UPI payment gateway, Android app, second village.
