# Two-Tier PrestaShop & MySQL Deployment on Railway

A documentation and configuration reference for deploying a decoupled PrestaShop 8.1 storefront and MySQL database on Railway, focused on service isolation, private networking, and reverse-proxy HTTPS remediation.

- **Live Storefront:** https://prestashop-production-2c64d0dd.up.railway.app
- **Context:** Bincom Cybersecurity Internship preliminary assessment

## Architecture Overview
- **Web Tier (`prestashop`):** `prestashop/prestashop:8.1-apache` container exposed over HTTPS via Railway's edge proxy.
- **Database Tier (`MySQL`):** Standalone MySQL service with a persistent volume (`mysql-volume`), isolated from public internet traffic and reached over Railway's private internal network.

## Key Troubleshooting & Hardening Notes
- **OOM Mitigation:** Moved away from a heavier initial template that hit free-tier memory limits during schema generation, standardizing on `prestashop/prestashop:8.1-apache`.
- **SSL Redirect Loop Fix:** Resolved reverse-proxy redirect loops by enabling `PS_ENABLE_SSL=1` and aligning SSL flags in `ps_configuration`.
- **Secrets Hygiene:** Credentials are injected via platform environment variables; see `.env.example` for non-sensitive placeholders.

## Repository Contents
- `.env.example` — Sanitized environment variable template (no real credentials).
