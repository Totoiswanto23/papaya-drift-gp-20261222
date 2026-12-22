# papaya-drift-gp-20261222

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Totoiswanto23/papaya-drift-gp-20261222/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Totoiswanto23/papaya-drift-gp-20261222/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Papaya Drift Grand Prix** — an original offline kart racer for desktop browsers.
Eight karts line up on a painted grid under the START·FINISH arch of a tropical
island circuit — palm trees, a lagoon pond, red-and-white kerbs and a cheering
grandstand — and race three laps for the Papaya Cup. You start on pole; Mango,
Kiwi, Coco, Plum, Lemon, Berry and Melon would like a word about that.

- **A complete race:** title screen, start lights and 3-2-1-GO countdown, three
  laps with a live lap counter and lap pips, a final-lap call, a chequered finish
  you can cross first, and a full results table with medals, your time and best lap.
- **Seven AI rivals** that follow racing lines, brake for corners, drift the sharp
  ones, bump into each other, spend their items and rubber-band gently so the pack
  stays a race from lights to flag.
- **Items you pick up:** glowing item boxes deal out turbo peppers (big boost),
  banana peels (drop them behind you), coconut shells (fire straight ahead) and
  starfruit shields (block one hit) — trailing racers draw stronger items, and the
  item roulette spins in your HUD slot before it settles.
- **Drift to go faster:** hold Shift through a corner to charge blue sparks, release
  for a mini-turbo. Coins scattered on the racing line add top speed (max 10);
  grass slows you down, and a wrong-way warning catches you if you spin around.
- **A readable HUD:** big race position (1st–8th), lap counter, race clock and best
  lap, live standings tower, minimap with every kart as a coloured dot, item slot,
  drift charge bar and an analogue speedometer.
- **Synth audio** (engine hum that follows your speed, countdown beeps, item and
  coin chimes, boost whoosh, spin-out slide, finish fanfare) generated in code —
  no audio files, no libraries, no assets, no network requests. Pure canvas 2D.

## How to play

| Input | Action |
|---|---|
| W / ↑ | accelerate |
| S / ↓ | brake & reverse |
| A D / ← → | steer |
| Shift | drift (release for a mini-turbo) |
| Space / E | use item |
| Enter / click | start race / race again |
| P / M / R | pause / mute / restart |

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or serve `game/` with any static file server and open `game/index.html`.
Hand in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
