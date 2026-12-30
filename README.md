# Something's Mod Hub

A mobile-first static storefront for the private game server. It is a single `index.html` with no build step or payment processing; pack requests are handled through Discord.

## Edit the two settings

At the very top of `index.html`, change these two lines:

```js
const GAME_NAME = "Something's Mod Hub";
const DISCORD_INVITE = "https://discord.gg/your-invite";
```

Set `GAME_NAME` to the title shown in the header, browser title, description and social preview metadata. Replace the invite placeholder with the server's real Discord invite URL; the modal's invite display, copy button and Open Discord link use that setting.

## Add or reprice a pack

In `index.html`, find the Money, Modded cars or Skins section. Copy a card's `<article class="card">…</article>` block to add a pack, then edit its tier, heading, description and displayed price. On its `Get it` button, update `data-pack`, `data-price` and `data-detail` to match: those values populate the Discord request modal. To reprice a pack, update the visible price and that button's `data-price`. Save and commit `index.html` on `main`; GitHub Pages publishes the static file.

## Sections

- Money: $5 / 50k, $10 / 120k, $25 / 350k (Best value), $50 / 800k, $100 / 2M.
- Modded cars: Starter 3-Car Pack ($8), Street 8-Car Pack ($20), Elite 15-Car Pack ($45).
- Skins: Single Skin ($3), Skin Bundle 10 ($15), Full Cosmetic Vault ($35).

All packs are for the private server only. Sales are final; support is through Discord.
