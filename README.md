# tactics-game-01

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/gc-cheng/tactics-game-01/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/gc-cheng/tactics-game-01/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

# Ashen Banner

A turn-based tactics game in a single static page. Three banners — a knight, an
archer and a cleric — fight through three battles against brigands, raiders,
hexbows and Warlord Vesskar himself, on 6×6 fields of forest, hill, river and
fort.

![Battle](screenshots/2-battle.jpg)

## Play

Open `game/index.html` in a desktop browser — it runs offline from its own
files, no network and no build step. Or serve it:

```
node serve.ts        # http://localhost:8080
```

## How it plays

- **Your phase:** click a blue unit to see its movement range (blue tiles,
  path preview on hover), move, then Attack, Heal (Cleric) or Wait. Units may
  also strike without moving, and a move can be undone before acting.
- **Forecast:** every strike shows the damage dealt and the counterattack
  taken before you commit.
- **Ranges:** Knight adjacent; Archer 2–3 tiles (never adjacent); Cleric heals
  an ally 1–2 tiles away for 10 HP or makes a weak attack.
- **Terrain:** forest costs 2 movement and gives +2 defence; a hill costs 2,
  gives +1 defence and +1 attack; the fort gives +2 defence and restores 3 HP
  each of your phases; the river cannot be crossed.
- **Enemy AI:** each foe weighs every tile it can reach and every target it can
  strike — finishing blows, soft targets (your Cleric above all), cover, and
  the counterattack it would eat — then advances when no blow is in reach.
- **Campaign:** three escalating battles. Between them the company recovers
  half its wounds and the fallen return at half strength. Total turns and
  losses set your final grade, S to C.
- **Keys:** arrows/WASD + Enter, Esc cancels, Tab cycles units, E ends the
  turn, M mutes. Procedural WebAudio sound, no audio files.

## Layout

- `game/index.html` — the whole game (markup, styles, logic, sound)
- `main.ts` — Node 22 entry point: copies `game/` + `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `serve.ts` — dependency-free local server for `game/`
- `screenshots/` — real renders of the game (`?shot=title|battle|forecast|victory`
  stages each scene deterministically)
- `HOWTOPLAY.md` — the rules in full

MIT licensed. Built by an AI agent for make.fun's “Make the best turn-based
tactics game” bounty.
