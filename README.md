# Atmosphere — Real-Time Weather Website

A responsive, zero-build real-time weather and air quality web application powered by [Open-Meteo](https://open-meteo.com/), structured for Google AdSense and GitHub Pages hosting.

## Pages Included

- `index.html` — Live weather forecast, US AQI / PM2.5, interactive 24-hour chart, 7-day outlook, and AdSense banner slot
- `guides.html` — Weather, UV Index, AQI, dew point, and barometric pressure guides
- `about.html` — Site overview and meteorological data sources
- `privacy-policy.html` — Privacy Policy covering geolocation, cookies, and Google AdSense
- `contact.html` — Contact form and repository link
- `ads.txt`, `robots.txt`, `sitemap.xml` — Crawler and AdSense verification files

## Activating Google AdSense

1. **Connect a Custom Domain (Recommended)**: Buy a domain from a registrar (e.g., Cloudflare, Namecheap, Porkbun), add a `CNAME` file to this repo with your domain name, and point your DNS `A` / `CNAME` records to GitHub Pages.
2. **Add Your Publisher ID**:
   - In `ads.txt`, replace `pub-0000000000000000` with your AdSense Publisher ID.
   - In `index.html`, uncomment the AdSense `<script>` tag in `<head>` and the `<ins class="adsbygoogle">` block, replacing `ca-pub-XXXXXXXXXXXXXXXX` and `data-ad-slot` with your unit IDs.
3. **Update `sitemap.xml` & `robots.txt`**: Replace `https://chrispokharel.github.io/real-time-weather-website/` with your custom domain URL once connected.
