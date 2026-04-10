# Meter Reading PWA / PWA передачи показаний счётчика

**Live:** https://eens.zmgorka.ru

A Progressive Web App for submitting electricity meter readings for members of a gardening cooperative (SNT). Fetches account balance and debt from the energy provider API, lets residents enter meter readings, and submits them — all from a mobile-friendly installable web app with offline support.

---

Прогрессивное веб-приложение (PWA) для передачи показаний электросчётчиков чле��ами СНТ «Змеиная горка». Показывает баланс и задолженность, принимает показания и отправляет их в личный кабинет ЭЭНС.

## Features / Возможности

- **PWA** — installable on iOS and Android home screen, works offline after first load
- **Auto balance fetch** — reads current debt and billing period from the EENS API
- **Meter reading submission** — sends readings directly to `lk.eens.ru`
- **Contract setup** — one-time entry of personal account number, saved locally
- **QR code payment** — generates a payment QR code based on current debt
- **Mobile-first design** — responsive, touch-friendly UI
- **Zero backend** — pure client-side app, deploy as static files

## Tech Stack

- **Pure HTML/CSS/JavaScript** — no build step, no frameworks
- **Service Worker** — offline caching strategy
- **Web App Manifest** — PWA metadata for home screen installation
- **EENS API** — `https://www.eens.ru/api/` and `https://lk.eens.ru/`

## Deploy

Just serve the static files — any web server works:

```bash
# Nginx
cp -r . /var/www/html/eens-pwa

# Python (local dev)
python -m http.server 8080

# Node.js
npx serve .
```

Open in a mobile browser → **Add to Home Screen** for PWA install.

## File Structure

```
index.html      — single-page app (UI + JS logic)
manifest.json   — PWA manifest (name, icons, theme)
sw.js           — service worker (offline cache)
icon-192.png    — app icon 192×192
icon-512.png    — app icon 512×512
```
