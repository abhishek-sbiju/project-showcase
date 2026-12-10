# Versor

A web agency building websites and QR menus for restaurants and cafés: **7 paying clients, 13 live builds**. Owners change a price or hide a dish in a Google Sheet, and the QR menu, website and printable menu all update.

## Public code

**[github.com/abhishek-sbiju/versor-menu-core](https://github.com/abhishek-sbiju/versor-menu-core)** is the shared Google Sheet → typed menu parser, with 54 tests and a worked example. It replaces 10 per-client copies that had drifted apart, and venues move to it at their next update. Its README covers the design decisions: CSV over Google's typed JSON endpoint (which silently nulled a real price), folding variant rows into one dish, and a typed fallback so a menu is never blank.

## Live work

- [versor.in](https://versor.in)
- [ak7royalemirates.com](https://ak7royalemirates.com)
- [Madras Square](https://madras-square.vercel.app)
- [CCC menu](https://ccc-menu.vercel.app)
- [firoindia.com](https://firoindia.com)

## What stays private

Client repositories, by agreement with each client, and lead and prospect data.

[All projects](../../README.md)
