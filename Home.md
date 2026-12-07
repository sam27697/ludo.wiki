# Ludo

Online Ludo for Android, in English and Arabic, for 2 to 4 players. Play friends in a private room joined by a short code or a link, get matched into an open room with other players, or play the computer.

This repository is public for one reason: so that anyone can check that **every dice roll is verifiable**. The server commits to all the rolls of a game before it starts, the players add their own randomness, and each roll can be recomputed by hand after it happens.

## Start here

| If you want to | Read |
|---|---|
| Understand why the dice cannot be rigged | [[How fairness works]] |
| Check the rolls of a game you played | [[Verify a roll step by step]] |
| See how the app and the server fit together | [[Architecture overview]] |
| Know the exact rules the server applies | [[Game rules]] |
| Find a quick answer | [[FAQ]] |
| Know what you may do with this code | [[License and permissions]] |
| Report a security problem | [[Reporting security issues]] |

## The short version

- The server is in charge. It draws the dice, decides which moves are legal, runs the turn timer and holds the game state. The app sends what the player wants to do and shows what comes back.
- Before anyone joins, the server publishes a fingerprint (`chain_commit`) that fixes every future roll of the game.
- Each player may add a seed of their own before the game starts. The seeds are mixed into every roll, so the server cannot pick outcomes it likes.
- Each roll arrives together with the secret that produced it. Anyone can check it against the fingerprint.
- After the game, a page at `https://provefair.app/v/<game_id>` shows every roll and checks it in your browser. A Python script does the same check without trusting the page.

## Source documents

The wiki explains. The documents in the repository decide. Where they differ, the repository wins.

- [README.md](https://github.com/sam27697/ludo/blob/main/README.md)
- [docs/FAIRNESS.md](https://github.com/sam27697/ludo/blob/main/docs/FAIRNESS.md): the dice scheme and its test vectors
- [docs/VERIFY.md](https://github.com/sam27697/ludo/blob/main/docs/VERIFY.md): the verification record and page
- [docs/PROTOCOL.md](https://github.com/sam27697/ludo/blob/main/docs/PROTOCOL.md): every message between app and server
- [docs/RULES.md](https://github.com/sam27697/ludo/blob/main/docs/RULES.md): the rules, frozen and numbered
- [docs/STACK.md](https://github.com/sam27697/ludo/blob/main/docs/STACK.md): why the stack is what it is
