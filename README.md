# Statsheets (Open Source Fork)

An Undertale-inspired retro character manager for tabletop games, OC tracking, and worldbuilding. Built with vanilla HTML/CSS/JS — no frameworks, no build step.

This is a generic, community-editable fork of the original private statsheets project. It ships as an empty template with **no bundled characters** — all character data lives in Firestore and is added through the app's normal UI. Fork it, point it at your own Firebase project (or use the shared one already wired up), and start adding your own characters.

---

## Features

### Characters
- Create, edit, and delete characters
- Custom avatar image upload
- Custom accent color with 16 presets
- Bio text field
- Animated background patterns per character, each fully configurable (checkerboard, matrix rain, bouncing diamonds, pulse rings, static noise, falling pixels, scan wave, crosshatch, heartbeat/ECG, and more)
- The pattern engine (`PATTERN_DEFS` + `drawPattern()` in `script.js`) is built to be extended — add your own named-character pattern by following the existing dispatch structure

### Stats & Sub-stats
- Core stats: HP, ATK, DEF, MAG, SPD (with animated segment bars)
- Sub-stats: Crit Rate, Crit DMG, Heal Power, Status Resistance, Dexterity, Resilience, True DMG, Lifesteal, Cooldown Reduction
- Power Level reference chart

### Inventory System
- Add items with names, descriptions, icons (80+ emoji options), and custom images
- Item stat modifiers (add, multiply, divide) applied to any stat or sub-stat
- Equip/unequip items — stats update live with animated diffs

### Trait System
- Roll a hand of 3 traits per roll — pick one to keep
- 6 rarity tiers: Common, Rare, Epic, Legendary, Mythic, Hexxed
- 80+ unique generic traits across all rarities, each with passive and active effects
- Pity system — every roll builds pity; at 100 pity you get a guaranteed Legendary+ roll
- Trait Codex — tracks every trait you've discovered
- Cultivation — scaling traits that grow stronger over time

### Treasury
- Per-character gold balance displayed next to their name
- Add or remove gold with optional notes
- Full transaction history (last 200 entries) with timestamps and running balance

### Real-Time Sync
- All character data is stored in Firebase Firestore
- Changes sync live across all open tabs and devices — no refresh needed

### Sound Effects
- Interactive audio across the site: clicks, hovers, equips, saves, deletes, character switches, trait rolls, rarity reveals, dice rolls, and more

### Utilities Page
- Dice Roller — animated 3D cube, cinematic roll, highlights max/min results
- Crit Calculator — roll crit chance with configurable crit damage multiplier
- Stat Checker — standalone simulator to test stat formulas
- Character Compatibility Checker

### Encyclopedia, Playlists, and Spin a Baddie
- Encyclopedia and Playlists pages are fully Firestore-driven — no hardcoded content
- "Spin a Baddie" is a self-contained gacha/collecting minigame with a generic roster of joke/meme creatures

### Settings
- Canvas animation FPS cap (15 / 30 / 60 / unlimited / off)
- Toggle rarity chip animations on/off for performance

---

## Contributing your own characters

This fork intentionally ships with zero characters. Add yours through the app itself — open `index.html`, create a character, and it's saved straight to Firestore. If you want a bespoke animated page theme (like the pattern engine supports), follow the existing structure in `script.js`:

1. A matcher: `const _NAME_RE = /^yourname$/i;` + `function _isYourName(c) { ... }`
2. A `_drawYourNamePattern(canvas, ctx, W, H, t)` background animation function
3. A `PATTERN_DEFS` entry for your pattern key
4. A dispatch branch in `drawPattern()`
5. Wiring into the `ptype` detection chains (character view render + resize handler) and the `--char-color` chain

Search `script.js` for `PATTERN_DEFS` and `drawPattern` to find the relevant sections.

## Tech
- Vanilla HTML, CSS, JavaScript — no build step, no dependencies
- Firebase Firestore for real-time cloud sync
- Cloudinary for image uploads
- Press Start 2P font (Google Fonts)

## License
MIT — see [LICENSE](LICENSE).
