# Mesh — generátor gradientov & wallpaperov

Client-side generátor mesh gradientov a wallpaperov. Náhodné harmonické palety, zrno, export PNG v plnom rozlíšení. **Každý gradient je zdieľateľný link.**

🔗 Live: [mesh.markuska.cz](https://mesh.markuska.cz)

## Funkcie

- **Body** — klik = pridať, ťahanie = presunúť, dvojklik = odobrať (2–8 bodov). Per-bod color picker a **zámok** farby.
- **Náhodný gradient** (tlačidlo ⟳ alebo medzerník) — harmonické palety cez HSL schémy. Zamknuté farby ostávajú.
- **Kurátorované palety** — Sunset, Aurora, Pastel, Mono, Citrus, Mint.
- **Zrno** (poster/film feel) a **rozptyl** (mäkkosť prelínania farieb).
- **Export PNG** v plnom rozlíšení — presety (Desktop, 4K, telefón, štvorec, wide) + vlastné rozmery.
- **Link = gradient** — celý stav je zakódovaný v URL. Skopíruj link, otvorenie obnoví presne ten istý výtvor.

## Tech

Jeden statický `index.html` — [Alpine.js](https://alpinejs.dev) + [Tailwind](https://tailwindcss.com) (play build, oba lokálne vo `vendor/` v pevnej verzii) + Canvas 2D. **Žiadny backend, žiadny build, žiadna DB** — všetko beží v prehliadači, nič sa neposiela na server.

## Lokálne spustenie

```bash
open index.html        # macOS — stačí otvoriť v prehliadači
```

Žiadne závislosti, žiadny build krok.

## Deploy

Statická stránka nasadená na [mesh.markuska.cz](https://mesh.markuska.cz). Stačí nahrať `index.html` a `vendor/` na ľubovoľný statický hosting.

## Roadmap (v2)

- Pravé bézier-patch mesh gradienty (teraz je to per-pixel inverse-distance weighting).
- Extrakcia palety z nahranej fotky.

## Licencia

MIT
