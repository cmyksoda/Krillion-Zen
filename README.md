# Krillion - Zen Edition

Krillion, without the timer. This is a modpack for the daily trivia game, Krillion, that is meant to be run locally or semi-locally for a more laid-back experience with friends.

## Dependencies
- Docker & Docker Compose
- Node.js
- `wget` and `curl`

## Quick start

```bash
chmod +x setup.sh
./setup.sh
docker compose up -d
```

Then open http://localhost:3030

`setup.sh` will:

1. `npm install`
2. `wget` a static mirror of krillion.io into `krillion-mirror/`
3. Strip Vercel `?dpl=` query strings from downloaded filenames
4. Curl canvas backgrounds and tier icons that wget misses
5. Run `apply_mods.js` (menu, timer, copy, missing JS chunks, inject `local-auth.js`)
6. `touch users.db` so Docker does not mount a directory over the SQLite file

If krillion.io pushes an update that breaks your mirror, rerun `./setup.sh` (to pick up a new official deploy), then rebuild:

```bash
docker compose up -d --build
```

## What this changes

- No 25-second timer.
- Menu is simplified, removing paid options and items tied to the real site. Unlimited, archive, packs, friends, merch, FAQ are hidden.
- Local usernames instead of Google. Simple, case-insensitive login.
- `/leaderboard` with scores from Today's Dive and All-Time Best scores from all users of your mirror. Both tabs are gated until the viewer has played today's dive.

## Hosting Advisory

Keep the running instance on localhost/LAN/tailscale. Do ***not*** put it on a public URL. Krillion's site is copyrighted and is not free to redistribute.

## Credits

- **Krillion**, the daily trivia game at [krillion.io](https://krillion.io) that this mod is built around; the game, its artwork, and its site belong to its creator
- **Express** by TJ Holowaychuk and the Express contributors, the local web server
- **node-sqlite3** by Mapbox and the Ghost Foundation, for the local user database

## License

Krillion Zen Edition is free software under the [GNU Affero General Public License, version 3 or later](LICENSE). That covers the code in this repository only: Krillion itself isn't covered, and its site is copyrighted and not free to redistribute (see the Hosting Advisory above).

---

*This project was made with AI assistance. For more information, see [my AI usage statement](https://github.com/cmyksoda/cmyksoda/blob/main/AI_USAGE.md).*
