# Architecture overview

Decisions and reasons: [docs/STACK.md](https://github.com/sam27697/ludo/blob/main/docs/STACK.md). Messages: [docs/PROTOCOL.md](https://github.com/sam27697/ludo/blob/main/docs/PROTOCOL.md).

## The shape

```
 Android app (Flutter)                Game server (Dart)
 +--------------------+   WebSocket   +--------------------------+
 | draws the board    |   over TLS,   | rooms, seats, turn timer |
 | sends intentions   | <-----------> | draws every die face     |
 | shows results      |     JSON      | decides every move       |
 +---------+----------+               +-----+--------------+-----+
           |                                |              |
           +------- ludo_engine ------------+          fair_dice
                 (same rules code on both sides)    (verifiable dice)
```

**The server is authoritative.** The app never rolls a die, never decides whether a move is legal, never advances a turn and never reports a result. It sends what the player wants to do and renders what comes back. It may grey out illegal tokens early, using the same engine, but it always accepts the server's answer.

## Packages

All code is Dart, in one pub workspace with one lockfile, so the app and the server always build the same engine version.

| Package | Role |
|---|---|
| [packages/ludo_engine](https://github.com/sam27697/ludo/blob/main/packages/ludo_engine) | The rules. Pure Dart: no clock, no network, no files, no randomness. Given the same list of moves it produces byte-identical state anywhere. |
| [packages/fair_dice](https://github.com/sam27697/ludo/blob/main/packages/fair_dice) | Hash chain, reveal check and HMAC die draw, plus test vectors. Pure Dart. Game-agnostic, so future games reuse it unchanged. |
| [packages/ludo_server](https://github.com/sam27697/ludo/blob/main/packages/ludo_server) | The authoritative server: rooms, seats, timer, dice, verification records and pages. |
| [packages/ludo_client](https://github.com/sam27697/ludo/blob/main/packages/ludo_client) | The Flutter app. Board drawn on a canvas. English and Arabic with mirrored right-to-left layout. |

## Why the engine draws no dice

The engine takes the die face as part of the roll it is given and only checks it is 1 to 6. The server draws faces from the verifiable scheme in [[How fairness works]]. An engine that could draw its own face could also produce one nobody can verify.

This also makes every game replayable from its list of moves alone.

## Rooms and seats

- A room has a short code (6 characters, no look-alike letters such as `0`, `O`, `1`, `I`) and a link `/r/<CODE>` that opens the app. Knowing the code is how a friend joins.
- A host may make a room **open**. A player who taps *find a game* (`find_game`) is seated in the oldest open room with a free seat, or waits in line until one appears. A private room never takes strangers.
- **Computer seats** are seats the server plays. A player can start a game against them at once (`play_computer`), or the host of an open room that has waited a minute can fill its free seats with them (`fill_computer`). A room with a computer seat is never matched with strangers. See [[How fairness works#computer-seats]].
- Each seat has a long secret seat token, kept only by that player's app. It is the only way to reclaim the seat after a disconnect.
- A player who loses signal rejoins the same seat and finds the game where they left it. While they are away, the turn timer plays for them.

Lifecycle: `LOBBY -> PLAYING -> FINISHED`, then the room is cleared from memory. Only the verification record of a finished game is kept, for 90 days.

## What is stored

Game state lives in memory and is cleared when the room closes. For fairness, the server keeps one verification record per finished game: the fingerprint, the seeds, the rolls and their reveals, the outcome and the finish time. Seat numbers only, no names, no room codes, no IP addresses. See [docs/VERIFY.md](https://github.com/sam27697/ludo/blob/main/docs/VERIFY.md).

Playing never needs an account. Signing in with Google is optional, and the server never stores the email address.

## Checking the code yourself

```bash
bin/ludo-verify.sh
```

One command; the exit code is the verdict. It prints which checks ran and which are not built yet, so a green run never claims more than it earned. Running it locally to check fairness is allowed by the [[License and permissions]].
