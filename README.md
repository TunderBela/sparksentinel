# SPARK SENTINEL

A retro handheld LCD game that runs in your browser, inspired by the quartz games of the past.

Energy blocks fall down three lanes. Move your Sentinel under them, match their shape and keep your HEAT up.

## Getting started

Download the game's HTML file and open it in a modern browser. There is nothing to install or build.

## Controls

| Action | On screen | Keyboard |
| --- | --- | --- |
| Move left | **◀ LEFT** | `←` or `A` |
| Move right | **RIGHT ▶** | `→` or `D` |
| Switch shape (solid / hollow) | **ACTION** | `Space`, `↑`, `W` or `Z` |
| Start, pause, resume | **START / PAUSE** | `Enter`, `P` or `Esc` |

| Console button | What it does |
| --- | --- |
| **GAME A / GAME B** | Selects the mode on the clock screen. During a game, starts a new game in that mode. |
| **RESET** | Returns to the clock screen. |
| **Red dot** | Hold for 6 seconds to clear all high scores. |

## How to play

A block is caught when it reaches the bottom while your Sentinel is in its lane **and** has the same shape.

| Block | Catch it | If you let it pass |
| --- | --- | --- |
| **Solid** ■ | 10 points | Lose 1 HEAT |
| **Hollow** ◇ | 20 points | No HEAT lost, but your streak resets |
| **Star** ★ | 100 points | Nothing happens |
| **X** (GAME B) | Lose 1 HEAT | This is what you want |

Catching a solid or hollow block with the wrong shape also costs 1 HEAT.

## HEAT and lives

- You have **3 lives** (lightning bolts) and **4 HEAT** squares.
- Losing all 4 HEAT costs one life. The field is then cleared, HEAT refills and the game pauses for a second.
- The game ends when the last life is gone.

## Streaks and multiplier

Consecutive catches build your streak. A mistake or a skipped hollow block resets it.

| Streak | Multiplier |
| --- | --- |
| 0–11 | ×1 |
| 12–23 | ×2 |
| 24–35 | ×3 |
| 36–47 | ×4 |
| 48 and up | ×5 |

Block and star points are multiplied.

Every **15** catches in a row restores 1 HEAT. If HEAT is already full, you get a **+100** bonus instead.

## Stars

A Star is a rare bonus that appears after 15 catches, in both modes.

- It falls twice as fast as other blocks.
- Either shape catches it.
- It does not count towards your streak or level.

## Speed and levels

- Every **20** catches raises the level.
- Blocks start at one step every 550 ms. Each level is 25 ms faster, down to a limit of 250 ms.
- Blocks also arrive closer together as the level rises.

## Game modes

### GAME A

The classic mode: solid blocks, hollow blocks and the occasional Star.

### GAME B

Everything in GAME A, plus two hazards.

**The Disturber** appears after 12 catches, next to one of the lanes, halfway down the field.

1. It **blinks** as a warning. Nothing changes yet.
2. It becomes **active**: any solid or hollow block passing it in that lane flips its shape.
3. It disappears, then returns in a different lane.

**X blocks** appear once you have 200 points. Stay out of their lane when they land. The Disturber has no effect on X blocks or Stars.

## Tips

- Check where the Disturber is before you choose your shape.
- A hollow block is worth double, but skipping it costs you only the streak.
- Never chase a Star if it means missing a solid block.

## High scores

The top 4 scores for each mode are shown on the clock screen. They are saved in your browser's local storage, so they stay on that device and browser.
