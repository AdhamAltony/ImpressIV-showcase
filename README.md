# ImpressIV — 3D venue ad-space booking

> **Showcase repo.** ImpressIV is my own product; the code stays private while I build it. This repo documents the architecture and the engineering work. Walk the live viewer at [3d.impressiv.sa](https://3d.impressiv.sa).

This one is mine. I saw venue ad space being sold from PDF floor plans and phone calls, and decided the fix was to put the actual building in the browser. I designed and built the entire product: 3D pipeline, booking journey, checkout, and admin. Status: **building now**.

## What it is

An interactive 3D storefront where event advertisers explore a venue — modeled from the real building in Blender — and book physical ad spaces (banners, screens, floor graphics) exactly where they will hang. The long-term vision is an operating system for running entire exhibitions: contractors, approvals, operations, and billing.

| | |
|---|---|
| Ad spots in Hall 1 | 87 |
| Booking journey | Hall → Spot → Quote |
| 3D pipeline | Blender → GLB |
| Status | Building now |

## The problem

Venue ad space is sold today from PDF floor plans and phone calls. Advertisers can't judge sightlines or context, organizers oversell or undersell inventory, and every booking is manual back-and-forth.

## The solution

Model the venue photoreally, anchor every sellable surface as data, and let buyers walk the space in the browser — selecting spots with live availability, pricing, and a quote-based checkout. The same spot data powers an admin dashboard for the organizer.

## Screenshots

![Aerial 3D view of exhibition halls with the spot picker](viewer-aerial.jpg)
![Inside a hall selecting ceiling screens with live cart panel](hall-screens.jpg)
![Checkout — confirm selection and submit a campaign quote](checkout.jpg)
![Admin dashboard — exhibitions, quote requests, ad spot management](admin.jpg)

## Engineering work I'm proud of

- The Blender-to-web asset pipeline: cleaned, optimized GLB halls with Draco compression and calibrated lighting.
- 170+ physical ad surfaces anchored as selectable, stateful spots with availability and pricing.
- The multi-step booking journey (hall → area → format → displays → quote) with cart drafts and quote-request checkout on Prisma/PostgreSQL.
- Internal light-designer tooling for calibrating scene lighting per hall.

## Hard parts

- Keeping photoreal GLB scenes fast enough for the browser: compression, instancing, render-quality modes.
- Designing a booking flow that feels simple while the underlying inventory is spatial and stateful.
- Building admin tooling early enough to operate real venues without hand-editing data.

## Stack

Next.js · React Three Fiber + three.js · Blender GLB pipeline · Prisma · PostgreSQL · Tailwind CSS v4 · Docker

---

**Adham Ahmed Altony** — founder & product engineer. More case studies at [adhamaltony.me](https://adhamaltony.me) · [LinkedIn](https://www.linkedin.com/in/adham-altony)
