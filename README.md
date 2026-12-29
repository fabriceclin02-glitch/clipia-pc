# Clipia PC

Showcase / vitrine site for Clipia PC, published at https://pc.clipiax10-ultra.com

This is a showcase site only — no real sourcing and no Stripe yet. It is not a selling store.

## Update mechanism

This repository is the single permanent source for https://pc.clipiax10-ultra.com.

- Every product addition = update `index.html` in this repository and commit to `main`.
- GitHub Pages republishes automatically within 1-2 minutes.
- The on-site "Mettre à jour" button forces a fresh load of the page.

## Files

- `index.html` — the Clipia PC site (H1-H10 range; categories: bureautique, programmation, gamer, ultra gamer, IA embarquée).
- `CNAME` — contains exactly `pc.clipiax10-ultra.com`, the custom domain for GitHub Pages.

## Publishing

GitHub Pages source: branch `main`, root folder `/`, custom domain `pc.clipiax10-ultra.com`.
DNS: `pc` CNAME to `fabriceclin02-glitch.github.io` (TTL 3600) on clipiax10-ultra.com via deSEC.
