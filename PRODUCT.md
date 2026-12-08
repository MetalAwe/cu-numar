# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Currently a single `index.html` with inline CSS and vanilla JavaScript, no dependencies and no build step. Confirmed: splitting into multiple files, or adding a framework or build step, is allowed when it helps. Hosted as a static site on GitHub Pages from the `main` branch root (https://metalawe.github.io/manele-tycoon/), so any build must still output static files there.

## Users

Two audiences, weighted equally (confirmed):

- **Course evaluation.** Manele Tycoon is a project for the Advanced Web Development course. The teacher grades it, and classmates try it.
- **Players who share it.** Romanians who know manele culture, playing a joke idle/clicker game in short sessions on phones and laptops, and sending the link to friends.

## Product Purpose

An idle/clicker game themed on Romanian manele culture: you start as a block-party singer and grow into a manele empire. Success, as confirmed:

- **People keep playing:** they come back, prestige, and chase achievements over longer sessions.
- **People laugh and share it:** the manele humor lands and the link gets passed along.

Showing web development skill is part of the course context, but the user did not name it as a success criterion of its own.

## Positioning

A clicker game built entirely around affectionate manele humor, with in-jokes a generic clicker cannot copy: weddings, nași and envelopes, golden shawarma, the Revoluția Salamului rhythm mode, a hijaz-scale 8-bit soundtrack.

## Operating Context

- Played in the browser at the GitHub Pages URL, on desktop and mobile.
- Short repeated sessions. Progress is saved automatically in `localStorage`, with optional offline income.
- Input: mouse or touch on the microphone, Space on the keyboard, and on-beat clicking once the rhythm mode is unlocked.
- Sound is synthesized in the browser (Web Audio): effects and an optional 8-bit soundtrack, both of which the player can mute.

## Capabilities and Constraints

Current capabilities, as implemented in `index.html`:

- **Earning:**
  - Click the microphone to earn lei. Clicking fast builds hype, which multiplies clicks.
  - 40 shop upgrades: per-click and per-second income, buyable x1 / x10 / Max. Later items are revealed gradually.
  - A clickable golden shawarma 🌯 bonus.
  - 16 random good and bad party events with timed effects.
- **Prestige:**
  - Launch an album to earn platinum discs (💿), which give +10% per disc permanently.
  - Spend discs in a prestige shop of permanent upgrades.
  - A one-time "Revoluția Salamului" upgrade switches clicking to rhythm-based play with combos.
- **Progress:** 44 achievements, ranks, statistics, settings, and a reset option.

Terminology used in the game: lei, hype, discuri de platină, album, Revoluția Salamului, shaorma de aur, rang.

Open decisions (not confirmed by the user):

- Whether the UI stays Romanian-only or gains an English version. Today all text is Romanian.
- Whether existing saved games must keep loading after future changes. They have so far, under the `localStorage` key `manele_tycoon_v1`.

## Brand Commitments

- Name: **Manele Tycoon**.
- Voice: playful, affectionate humor about manele and Romanian party culture, written in colloquial Romanian. It's a joke, never mockery. The footer states it is made with affection for manele culture.
- Real-person rule: the game riffs on the culture and its in-jokes (for example "salam") but does not name or impersonate real artists.

## Evidence on Hand

- The live game at https://metalawe.github.io/manele-tycoon/ and its repository, github.com/MetalAwe/manele-tycoon.
- No player numbers, testimonials, reviews or press exist. Future work must not invent any.

## Product Principles

1. **Humor first.** Every new feature should carry a recognizable manele or party in-joke, not a generic clicker mechanic with a new name.
2. **Always a next goal.** Upgrades, ranks, prestige and achievements should keep giving the player something close to reach, because the goal is for players to come back.
3. **Instant and shareable.** The game opens straight into play from a link, on any phone or laptop, with no sign-up or install.
4. **Respectful joke.** Affectionate toward the culture and its fans, never punching down, and never impersonating real people.

## Accessibility & Inclusion

No formal standard has been set. The current build respects `prefers-reduced-motion`, uses real buttons for keyboard access, and lets the player mute sound and music separately. Future work should not regress these.
