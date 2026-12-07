# Game rules

The exact, numbered rules are in [docs/RULES.md](https://github.com/sam27697/ludo/blob/main/docs/RULES.md). Ludo has many regional variants, so every rule there is pinned and tested. This page is a plain summary. If this page and RULES.md differ, RULES.md wins.

## Board and setup

- 2, 3 or 4 players, 4 tokens each. Colours by seat: red, green, yellow, blue.
- Two players sit opposite each other.
- The main track has 52 squares. Each colour has a private home column of 5 cells, then home.
- **Safe squares:** the four start squares and the square eight ahead of each (the starred squares). A token on a safe square cannot be captured.
- Turns go in seat order. The host moves first.

## A turn

- Roll the die. Every face comes from the verifiable dice in [[How fairness works]].
- **Roll first, then move.** A 6 means you roll again straight away, before moving. You collect every roll you are owed, then spend the faces one at a time, in any order, on any tokens they can legally move.
- **Three 6s in a row** void the rest of the turn. The third 6 is not played and unspent faces are dropped. Moves already made stand.
- A token leaves the yard only with a 6, onto its start square.
- Moving home needs an exact roll. There is no bounce back.
- If no face can move any token, the turn passes. No penalty.

## Captures and stacks

- Landing on a square with **exactly one** opponent token sends it back to its yard and earns you **one extra roll**.
- No capture on a safe square: both tokens simply share it.
- Two or more tokens of one colour on a square are **safe from capture**, but they do not block anyone. Others may pass them or land with them.
- Tokens you pass over are never captured.

## Bringing a token home

- A token that reaches home earns one extra roll, unless that move finishes your last token.

## Rulesets

The server plays one named ruleset, and each game's verification record says which one in its `ruleset` field (absent means `2026-10`).

| Ruleset | Adds |
|---|---|
| `2026-10` | everything above this section, and the first player home wins |
| `2026-11` | the yard release and playing out the places |
| `2026-12` | the shared release (below) on top of `2026-11` |

## Stuck in the yard: the exceptional release (`2026-12`)

- If you roll **10 times in a row without a 6** while all four of your tokens are in the yard, you are offered one release.
- **Take it:** one token comes out onto your start square. Your turn then ends, and every other player still in the game gets one *banked six* at the start of their next turn.
- **Decline it:** nothing comes out and nobody gets anything. Your next non-6 offers it again.
- If your start square is blocked, the offer lapses.
- The release and banked sixes are published rules applied on top of the fair rolls. They never change a rolled face, and the verification record lists them.

## Timer

- 45 seconds per step (roll or move). When time runs out, the server acts for you: it rolls, or plays the first legal move.
- A player who was away for a whole turn of their own plays later turns on 10 seconds per step, until they reconnect.

## End of the game

Under `2026-10` the first player with all four tokens home wins and the game ends. Under `2026-11` and `2026-12` the places are played out:

- The first player with all four tokens home takes **1st place**, and the game continues for 2nd, 3rd and 4th.
- A player who leaves the game or is removed takes no place, and their tokens leave the board.
- When one player is left, they take the last place and the game ends.
