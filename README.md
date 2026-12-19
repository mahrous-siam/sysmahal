# سيستم محل — إدارة محل منظفات

Live: https://sysmahal.netlify.app

## What it is
Single-file web app (index.html) in Arabic RTL for a cleaning-products shop:
- Products with their own unit: كيلو / جرام / قطعة
- Wholesale cost (جملة) and selling price per unit, margin %
- Fractional stock in the same unit (0.75 kg, 250 g)
- Selling by weight keypad: kilo or gram mode, totals convert to the unit price
- Sales invoice with quantity, unit and weight per line; browser print
- Manager / staff logins; staff sees no cost, no margin, no reports, cannot edit items
- Reports: today's sales, profit, invoice count, low stock

## Data
Stored in the phone's browser (localStorage, key `sysmahal.v1`). Per device; no server yet.
Next step for multi-device sync: Supabase like the Naqsha and restaurant apps.

## Deploy
Static file. Netlify site `sysmahal` (team marwanyasser-eg), deploy by uploading index.html.
