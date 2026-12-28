# FooDIE Mart Analytics — Grocery & Daily Essentials Tracker

Foodi Mart reverse-engineered API scraper, parquet storage engine, and price history dashboard.

---

<!-- launch -->
## 🎬 Launch film

<p align="center">
  <a href="https://ranehal.github.io/FooDIE-mart-Analytics/launch.mp4"><img src=".github/media/launch.gif" width="100%" alt="FooDIE-Mart Analytics launch film, silent preview. Select it to open the full film with sound."></a>
</p>

<p align="center">
  <b><a href="https://ranehal.github.io/FooDIE-mart-Analytics/">Open the live dashboard</a></b> ·
  <a href="https://ranehal.github.io/FooDIE-mart-Analytics/launch.mp4">Watch the full film with sound</a> (1080p, 20 s) ·
  <a href=".github/media/SPEC.md">Read the film spec</a>
</p>

A supermarket aisle in 3D with today's real prices, then one ticket that is swapped again and again.

## 🌐 The dashboard

<table>
  <tr>
    <td width="76%"><a href="https://ranehal.github.io/FooDIE-mart-Analytics/"><img src=".github/media/launch-desktop.jpg" alt="FooDIE-Mart Analytics on a desktop screen"></a></td>
    <td width="24%"><a href="https://ranehal.github.io/FooDIE-mart-Analytics/"><img src=".github/media/launch-phone.jpg" alt="FooDIE-Mart Analytics on a phone"></a></td>
  </tr>
</table>

Supermarket red with yellow price tickets. It adapts to desktop, tablet and phone.

In the data behind the film (23 July 2026 to 26 December 2026): **7,357** products, **6,053** with a price that moved, **2,983** at a real low. A price counts as a low only if it has been at least 3% and ৳1 higher before.

---

## 🛠️ Features & Architecture

- **Automated Price Tracking**: Scrapes live catalog prices and logs historical deltas.
- **Fast Interactive UI**: Clean, responsive frontend with search, filters, and movers panels.
- **Automated GitHub Pipeline**: Continuous scraping and daily snapshot deployments via GitHub Actions & Kaggle orchestrator.

## ⚡ Local Run Instructions

```bash
# Run the scraper entry point
python scraper.py

# Serve dashboard locally
python -m http.server 8000
```
