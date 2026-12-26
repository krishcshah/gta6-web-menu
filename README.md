# GTA VI Web Menu Plus

A phone-controlled mod menu for **GTA VI story mode** on a jailbroken **PS5**. It runs on the console as one ELF payload and serves a web page on `http://<PS5 IP>:8744` — no PC in the loop. It speaks to **ps5debug-NG** on the console, shows the card list from the [GTA VI Live Mods](https://github.com/0xOthmanGTA/GTA6-Live-Mods) engine, and adds a redesigned multiplayer-free phone UI plus an **XOM-safe 01.003.001** profile.

> **This is an enhanced edition of [`firmanjml/gta6-web-menu`](https://github.com/firmanjml/gta6-web-menu). Almost all of the engine, offsets, spawners and definitions come from that project and the people it builds on — see [Credits](#credits--lineage).** What is new here is listed right below.

---

## Executive summary

- **What it is:** one PS5 ELF payload (`gta6-web-menu.elf`) that serves a web UI on port **8744** and drives GTA VI story mode through **ps5debug-NG** (port 744).
- **New phone UI (GTA VI native-settings look):** purple/pink "Miami sunset" backdrop with palm silhouettes, `L1 … R1` category tabs, white-pill selected row, pink accent, details panel, status line — plus a one-tap **Leonida Blue** console-menu theme, row icons, section headings (`GENERAL / CATEGORIES / SYSTEM`, `GRAPHICS / WORLD / PERFORMANCE`) and a footer credit strip.
- **20 languages** (English, 简体中文, 繁體中文, Español, हिन्दी, العربية, Português, Русский, 日本語, Deutsch, Français, 한국어, Italiano, Türkçe, Tiếng Việt, Polski, Bahasa Indonesia, ไทย, Українська, فارسی) with a 🌐 language picker, full RTL layout for العربية / فارسی, and a new `/i18n.js` asset embedded in the payload.
- **New 01.003.001 (PPSA38500 / PPSA01547 v01.003.001) profile — XOM-safe, data-only:** 5 cards — Disable motion blur, LOD scale, Weather, Frame time target (30/40/60 FPS), **Frame lock (refresh pacing)** — using verified RW `.data/.bss` globals from ViceTuner / Leonida Enhanced Edition. No `.text` writes, no code caves; safe on retail FW 14.42.
- **Tests green:** fixed the XOM-safe test so one-shot memory entries (Weather options) without `off` bytes are accepted, matching the engine's documented contract. All JS + Linux tests pass in CI.
- **CI:** GitHub Actions builds the PS5 ELF on every push and the test suite runs on the Linux build.

| | |
|---|---|
| Game (full profile) | GTA VI PS5 **PPSA38500 / PPSA01547 v01.002.001** |
| Game (beta data-only profile) | GTA VI PS5 **PPSA38500 / PPSA01547 v01.003.001** (XOM-safe cards only) |
| Console | Jailbroken PS5 (tested on FW 14.42), ELF loader (9021) or Payload Manager, **ps5debug-NG** loaded |
| Phone | Any current browser on the same network |

---

## Screenshots

Rendered previews of the new phone UI (mock menu state, 500×932):

| Vice Sunset — World (icons + sections) | Leonida Blue theme — Main | Language picker (20 languages) |
|---|---|---|
| ![World menu, sunset theme](docs/screenshots/world-sunset.png) | ![Main menu, blue theme](docs/screenshots/main-blue.png) | ![Language picker](docs/screenshots/language.png) |

| Main menu — sunset | World — 日本語 | Main menu — العربية (RTL) |
|---|---|---|
| ![Main menu](docs/screenshots/main-sunset.png) | ![Japanese World menu](docs/screenshots/world-ja.png) | ![Arabic RTL main menu](docs/screenshots/main-ar.png) |

---

## Install & use

1. Load **ps5debug-NG** on the console (required by both profiles).
2. Send **`gta6-web-menu.elf`** (from the [latest release](../../releases/latest)) to your ELF loader on port **9021**, or upload it in **Payload Manager** (`http://<PS5 IP>:8084`) and add it to Auto Load.
3. Open **`http://<PS5 IP>:8744`** on your phone. The page connects to ps5debug by itself; if the game was not running yet, open **Connection** and press **Connect**.
4. The page automatically picks the profile for the running game build:
   - `01.002.001` → the full Live Mods card set (Vehicle spawner, Player, Weapons, World, Money, Connection, Log).
   - `01.003.001` → the **beta XOM-safe data-only** profile: **World → Graphics** (Disable motion blur, LOD scale), **World** (Weather), **World → Performance** (Frame time target, Frame lock).

Connecting only reads. Nothing is written to the game until you pick an option. Changes live in game memory and reset when the game restarts.

**Controls:** tap a row to open a submenu, toggle an option, or run it; the details panel describes the highlighted row. Keyboard: Up/Down move, Enter selects, Backspace/Esc goes back. Header buttons: **🌐** language picker, **◐ / ☀** theme switch (saved on the phone).

**Tips:**
- `01.003.001` is a *data-only* profile (retail FW 14.42 maps the game's `.text` as execute-only/XOM, so code-cave cheats and native hooks cannot be written safely). The native-hook features stay gated off on that build.
- On 01.003.001 use **Frame time target** (30 / 40 / 60 FPS) with **Frame lock**: e.g. pick **40 FPS** and **3 refreshes** for 40 fps on a 120 Hz output, or leave Frame lock on **Auto** and let the game recalculate the flip rate after a write.
- **Weather (XOM-safe)** is a one-shot raw write to `g_force_weather`; the game applies it and resets the slot to `-1`.

---

## What this edition adds (vs upstream `v0.4.0`)

### 1. Phone UI redesign — GTA VI native-settings look
- `web/style.css` — full rewrite: purple/pink Miami sunset backdrop with glowing sun, layered palm silhouettes and hill (inline SVG in `web/index.html`), translucent glass panel, `L1/R1` tab strip with white active pill, white selected row with pink left accent, `ON/OFF` chips, pink-accent **Details** panel, gradient spawn button, RTL rules, and a second **Leonida Blue** theme (`html[data-theme="blue"]`).
- `web/index.html` — decorative SVG scene, category tab bar (`#tabs` / `#tab-track`), theme + language buttons, brand footer strip, details kicker.
- `web/app.js` — tab strip logic (jump to a category, stay highlighted inside cards/spawners), row icons (`ICONS` / `iconFor`), section headings in lists (`SECTION_OF`), theme toggle (localStorage), language picker + `t()` / `tf()` / `tval()` / `ttitle()` translation helpers, RTL direction switching.
- `web/sw.js` — service worker shell list and cache bumped (`vi-web-menu-v5`).

### 2. 20-language UI (`web/i18n.js`, served at `/i18n.js`)
- One compact data file: `LANGS` (code + native name) and `L` (one array per language, same order as the English key list `K`; 122 strings). Missing entries fall back to English.
- Translate the whole UI chrome (menus, tabs, sections, chips, buttons, statuses, errors/results with `{n}` / `{s}` placeholders) and the 01.003.001 card names & options (motion blur, LOD, weather types, FPS targets, frame-lock refreshes).
- **RTL** for `ar`, `fa` (`dir="rtl"` set by `applyLang()`).
- Embedded as a new asset: `src/assets.S` (`i18n_js`) + `src/app.c` route `/i18n.js` — no new dependencies.
- **Add a language:** append `{ code, name }` to `LANGS` and one 122-entry array to `L` in `web/i18n.js`. The validator used while adding them checks every array length and placeholder against `K`.

### 3. 01.003.001 XOM-safe profile (`defs/gta6_ppsa38500_0103.json`)
- Multi-profile support, ASLR base lookup (`CMD_PROC_MAPS`), RELRO vtable verification and an XOM write gate — groundwork from the earlier 01.003.001 commits.
- **Cards** (all pure RW `.data/.bss` writes, read-back verified, inside `A34C000..E6E1DA8`):
  - **Disable motion blur** — `C546A5C` (`g_motion_blur`)
  - **LOD scale** — `D6B2348` (`g_lod_scale`, float: 0.75× / 1.0× / 1.5× / 2.0×)
  - **Weather (XOM-safe)** — `D6B2770` (`g_force_weather`, one-shot raw write)
  - **Frame time target (Experimental)** — `AB01FDC`, `AB01FE0`, `E2DA8A0` (30 / 40 / 60 FPS)
  - **Frame lock (refresh pacing)** — `E6D8228` (`g_requested_framelock`: Auto `FF`, 1–4 refreshes) — *new in this edition*
- Sources for the offsets: **HSgod/ViceTuner** `src/core/build_profile.c` (Profile 1, verified against the decrypted 01.003.001 eboot) and **lowbit/leonida-enhanced-edition** data headers (`FRAMELOCK`, `FRAME_US`, weather globals).

### 4. Test fix — full suite green
- `test/profiles.test.js`: the XOM-safe test required `off` bytes on every memory entry; one-shot entries (`oneshot: true`, raw writes the game consumes itself) legitimately have nothing to undo (`mods.h` / `mods.c`). The test now mirrors that contract. All 62+ tests pass in CI (Linux build + simulated console).

### 5. CI PS5 ELF build
- `.github/workflows/ci.yml` builds `dist/gta6-web-menu.elf` on `ubuntu-latest` using `ps5-payload-sdk` master (includes FW 14.42 support) and uploads it as an artifact on every push.

---

## Full 01.002.001 card documentation

The 01.002.001 profile (Vehicle spawner, Player, Weapons, World, Money, native hooks, known issues, console test procedure) is unchanged from upstream — see the original README for every option's detail:
**https://github.com/firmanjml/gta6-web-menu#readme**

---

## Build, test, contribute

```sh
# Linux build + full test suite (simulated console)
make test

# PS5 ELF payload (needs ps5-payload-sdk)
make ps5 PS5_PAYLOAD_SDK=/path/to/ps5-payload-sdk
```

Repository layout:

```text
web/        phone UI: index.html, style.css, app.js, i18n.js, sw.js, manifest, icons
defs/       01.002.001 profile + spawner/ped/weapon catalogs, 01.003.001 beta profile
src/        payload: HTTP server, mods engine, ps5debug RPC, native hooks, stubs
test/       Node tests against the Linux build + simulated console
tools/      stub builder, helpers
docs/       screenshots
.github/    CI: PS5 ELF build + test workflow
```

Please run `make test` before opening a PR. Translations: add the language to `web/i18n.js` and check all arrays have 122 entries with the same `{n}` / `{s}` placeholders.

---

## Credits & lineage

**Most of this project is other people's work.** Please credit them and support the originals:

- **[firmanjml/gta6-web-menu](https://github.com/firmanjml/gta6-web-menu)** — the upstream project this edition is based on: the PS5 payload, HTTP server, phone page foundation, multi-profile engine, the 01.003.001 scaffolding and all 01.002.001 cards. This edition would not exist without it.
- **0x6162** — [GTA VI Live Mods](https://github.com/0xOthmanGTA/GTA6-Live-Mods) ([@0x6162](https://x.com/0x6162), [0xOthmanGTA](https://github.com/0xOthmanGTA)): the mod engine, ps5debug client, JSON parser and base card definitions.
- **XeMo** — [basic-menu-src](https://github.com/insertwhatever/basic-menu-src) / [OnlyMoisties/basic-menu-src](https://github.com/OnlyMoisties/basic-menu-src) and the [GTA VI native DB](https://github.com/OnlyMoisties/gta6-native-db): vehicle spawner sequence/offsets/model list, ped names, native info.
- **ZiZc3** — [VI-Patch](https://github.com/ZiZc3/VI-Patch): the script-thread hook approach Live Mods follows.
- **HSgod** — [ViceTuner](https://github.com/HSgod/ViceTuner): public 01.003.001 layout ranges and verified RW data globals (`g_requested_framelock`, `g_target_frametime_us`, `g_min_frame_sec`, `g_target_frame_sec`, weather globals, motion blur / LOD).
- **lowbit** — [leonida-enhanced-edition](https://github.com/lowbit/leonida-enhanced-edition): open-source 01.003.001 data headers documenting `FRAMELOCK`, `FRAME_US`, weather and the 01.003.001 clock/weather globals used to cross-check the 01.003.001 card offsets.
- **John Törnblom and contributors** — [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk), used to build the payload.
- **The ps4debug / ps5debug / ps5debug-NG authors** — debugger payload and protocol documentation (ps5debug-NG is a separate payload and is not included here).

**Added in this edition (GTA VI Web Menu Plus):** the GTA VI-style phone UI redesign, Leonida-blue theme, row icons and section headings, the 20-language i18n layer with RTL support and the `/i18n.js` asset, the 01.003.001 Frame lock card, the one-shot test fix, the CI PS5 ELF build, screenshots and this README.

## License

Same terms as upstream and the projects it builds on: **give credit, keep it open source in a public repository, do not sell it.** See [LICENSE](LICENSE).

This is an unofficial fan project, not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Sony Interactive Entertainment. It contains no game code or assets. For use with a copy of the game you own, in offline story mode only.
