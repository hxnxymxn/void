# void

Static single-page scrolljack experience. No framework, no build step.

## Structure

```
void/
  index.html       # everything — scroll engine, canvas animations, glitch cycle
  assets/          # image pool: A.png, B.png, 0.png, 01–15.png
  vercel.json      # cleanUrls + no trailing slash
```

## Deploy

```bash
vercel --prod
```

Point your wildcard subdomain at the Vercel project in the dashboard.
No build command. Output directory: `./` (root).

## Adding images

Drop new files into `assets/` and add the stem to the `CYCLE` array in `index.html`.
Zero-padded convention: `01.png`–`09.png`, `10.png`+, `A.png`, `B.png`.
