# Tidebound — Duel of the Nine Lanterns

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/jakwifiid78-png/tidebound-lanterns-dec18/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/jakwifiid78-png/tidebound-lanterns-dec18/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Entry for [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) on make.fun.

Every dusk the Lantern Keeper relights nine lanterns over the reef, and every dusk a
Tidecaller challenges him for them. **Tidebound** is an original lane-duel card game:
spend **Tide** (growing 1 → 10) to summon creatures into three lanes — West Reef,
Ninth Lantern, East Reef — strike through empty lanes at the Keeper's lanterns, and
bring his light to zero before yours goes dark.

## The game

- **22 original cards** across five suits (Ember ♨, Wave ≋, Leaf ❧, Stone ◆, Void ☾):
  Tide Pups and Cinder Foxes, Coral Knights and Obsidian Sentinels, a Moon Leviathan,
  an Ash Dragon — plus spells like Tidal Bolt, Maelstrom, Frostbind and Stone Aegis.
  Every card shows its Tide cost, attack ⚔, health ♥, rarity and rules text.
- **Keywords:** **Swift** creatures strike the turn they arrive; **Guard** creatures
  must be struck before anything else. Arrival effects mend, draw and shield.
- **A thinking Keeper:** the AI values trades, clears Guards, holds hopeless suicides,
  bolts lethal, heals when low and Maelstroms a crowded board. Three difficulties —
  Calm (26 lanterns), Storm (30), Tempest (34, ruthless deck).
- **Complete duel loop:** title screen with difficulty select, both heroes' hands,
  decks, shields and lantern totals, a Chronicle log, win and loss screens with
  full duel statistics, and instant rematch.
- **Mouse and keyboard:** click cards and lanes, or 1–7 select, Q/W/E play into a
  lane, Space ends the turn, H help, M mute, Esc cancels.
- **No assets, no network, no libraries:** all art is CSS gradients and glyphs,
  drifting lanterns and stars included; all sound is synthesized with WebAudio
  (lantern-chime music, hits, heals, victory and defeat motifs).
- Fatigue punishes an empty deck, a full hand burns the draw, and shields soak
  damage before lanterns do — every rule is enforced by the engine and was
  balance-probed with AI-vs-AI self-play (`?auto=1`).

## Run

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` through any static file server. The hand-in program:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

copies `game/` and `screenshots/` to the output directory and writes `dossier.json`
with the vendored make.fun library. Screenshots are real renders of the game staged
with `?shot=title|play|win|loss` (see `shots.json`).
