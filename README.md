# Cu număr 🎤💰

A clicker game inspired by Romanian manele culture, in a single HTML file with no dependencies.

## Play

**Live:** https://metalawe.github.io/cu-numar/

Or run it locally: open `index.html` in any modern browser (or serve the folder with e.g. `npx serve`).

## Features

### Core loop
- Click the microphone (or press Space) to earn lei; click fast to build **HYPE**.
- 40 shop items: per-click boosts and passive income, from a wired mic to a concert on the Moon. A **Recomandat** badge marks the best value; press **B** to buy it.
- **Item upgrades**: each item has 3 unique upgrades (at 10, 25 and 50 owned) that double its output.
- Random **golden shawarma** 🌯 you can click: money rain or x3 / x7 multipliers.
- Random party events, good and bad.
- On phones, a bottom bar keeps the mic within reach while you scroll the shop.

### Barosan, your sidekick 🧔
- He sits in the bottom-right corner and grows through 8 ranks with your total earnings, from apprentice bodyguard upwards.
- Each rank gives **+5% income**, and his face and mood change as he climbs.
- He reacts to what happens: golden shawarma, events, wins, losses, prestige.
- **He naps** every couple of minutes: while he sleeps his bonus is off, until you tap him awake.

### Prestige
- Launch an album for **platinum discs** (+10% permanent each).
- **Prestige shop**: spend discs on permanent upgrades (click/income boosts, starting cash, discounts, auto-clicker, offline income, ...).
- **Revoluția Salamului** (8 💿): rhythm mode. Click on the beat for perfect hits and combos, plus +50% passive income.
- **Păcănele de la colț** (5 💿): a slot machine under the mic. Bet 10%, 25%, 50% or everything; three of a kind pays x3 to x150, a pair pays x1.5.
- **Cursa cu BMW-ul** (6 💿): a 3-lane racing minigame. Dodge traffic for 30 seconds to win x1.8 your bet, and grab 💰 envelopes for +5% each, even if you crash. Steer with ← → / A D, or tap.
- Minigame winnings don't count toward ranks or platinum discs.

### Sound
- Synthesized sound effects with a mute toggle.
- An 8-bit manele soundtrack of **8 original tracks**, each with its own tempo, mode (hijaz, harmonic minor) and darbuka rhythm (ciftetelli, maqsum, baladi, malfuf, horă). Tracks rotate automatically and can be skipped in the settings. Hype speeds the music up.

### Progress
- 77 achievements, ranks, and stats in the settings.
- Automatic saving to `localStorage`.
- **CSV save file**: export your progress and import it on another device or browser.

## Languages 🇷🇴 / 🇬🇧

The game is in **Romanian** by default and has a full **English** version: switch with the **EN / RO** button in the top bar or in Settings (progress is kept and the choice is remembered), or open **https://metalawe.github.io/cu-numar/?lang=en**. Song titles, the lei currency and names like Barosan stay Romanian.

## Demo mode 🛠️

For presentations, open **https://metalawe.github.io/cu-numar/?demo** (or Settings → Mod demo → Pornește).

- Uses a **separate save**: your real progress is never touched, and it is back when you leave demo mode.
- A collapsible panel in the bottom-left corner lets you add lei and platinum discs, unlock all the minigames, rank Barosan up or put him to sleep, trigger golden shawarma and good or bad events, max out hype, skip an hour of income, change the music track and unlock every achievement.
- The panel can also reset the demo save or leave demo mode.

## Tech

Plain HTML, CSS and JavaScript in one file. All sound and music is generated live with the Web Audio API (no audio files), and the racing minigame is drawn on a `<canvas>`.
