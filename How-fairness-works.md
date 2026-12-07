# How fairness works

Full specification: [docs/FAIRNESS.md](https://github.com/sam27697/ludo/blob/main/docs/FAIRNESS.md). Wire format: [docs/PROTOCOL.md section 11](https://github.com/sam27697/ludo/blob/main/docs/PROTOCOL.md).

## What is proven, and what is not

**Anyone can prove, without trusting the server:**

- The server fixed every roll of the game **before** the game began, and could not change any of them afterwards.
- The server could not choose the outcomes it wanted, because the players' own seeds are mixed into every roll and the server committed before it saw them.
- No player could predict or influence a roll, because the secret for each roll is published only after that roll is shown.
- Roll number *k* of a game produced exactly the face shown, and you can recompute it by hand.

**Not proven, and not claimed:**

- That the server's own secret came from a good random source. A server with a broken generator would still pass every check. Only an independent randomness beacon or an audited build could close that gap, and neither is in place today.

That is why the app says *every roll is verifiable*, never *absolutely random*.

## The three parts

### 1. The hash chain (the server's commitment)

```
N        = 4096
s[N]     = 32 random bytes from the server         (the server secret)
s[k-1]   = SHA-256(s[k])                           for k = N down to 1
chain_commit = s[0], written as lowercase hex
```

The server builds the chain backwards and publishes only the end, `s[0]`, when the room is created. Because SHA-256 cannot be reversed, `s[0]` reveals nothing about `s[1]`, but `s[1]` can be checked against `s[0]` instantly.

Roll number `k` (counted from 1 in each game) uses `s[k]`. The server publishes `s[k]` in the same message as the roll result, never before.

A new game always gets a new chain. If a game ever needed more than 4096 rolls, the server would start a second chain and say so with `chain_index`. Real games use far fewer.

### 2. Player seeds (the players' randomness)

- While the room is still in the lobby, after the fingerprint is published, each player may send one seed: 1 to 64 characters of `A-Z a-z 0-9 _ -`.
- A player who sends none gets a seed drawn by the server, marked `origin: "server"`. The app and the verification page show that this player added no randomness of their own.
- When the game starts, the seeds are frozen into one string, seats in ascending order, `seat:seed`, joined by `|`. Example: `0:alice-seed|2:bob-seed`.

The order is the whole argument, and it can be checked from the messages your app received:

```
chain_commit published  ->  player seeds arrive  ->  play
(room created)              (lobby)                  (rolls)
```

### 3. One die face

For roll `k`, die index `d` (Ludo always uses `d = 0`):

```
msg    = "<game_id>|<client_seeds>|<k>|<d>"
digest = HMAC-SHA256(key = s[k], message = UTF-8 bytes of msg)
```

Read `digest` as eight big-endian 32-bit numbers. Take the first number `u` with `u < 4294967292`. The face is `(u mod 6) + 1`.

`4294967292` is the largest multiple of 6 that fits in 32 bits, so every face is exactly equally likely. If all eight numbers are rejected (about 4 chances in 4 billion each), the server repeats the HMAC with `msg + "|r1"`, then `"|r2"`, and so on.

`game_id` is a 16-character hex id the server publishes when the game starts. It is not the room code, because room codes are reused after 24 hours.

## Why both parts are needed

- The chain alone is not enough: the server builds the whole chain before publishing it, so it could try many chains until it found one it liked.
- Player seeds alone are not enough: the rolls could not be revealed one at a time during play.
- Together: the server is locked in before the seeds arrive, and the seeds arrive before play.

## Computer seats

A computer seat is played by the server, so it gets the same scrutiny as any seat, and more:

- Its seed is always drawn by the server (`origin: "server"`), and the page marks it as a computer.
- Its dice come from the same chain, the same `k` counter and the same HMAC as everyone else's. There is no separate dice path for computers.
- It chooses a move by ranking the legal moves on the board as it stands. It never reads the chain, a seed, or a roll that has not happened yet.
- It waits a short, random pause before acting, like a person would, and it only acts while at least one human is connected.

## Your own face shows instantly

To make the die feel instant, at the start of **your** roll the server sends **your own app only** the face you are about to roll, without its secret. Nobody else's device gets it, and computer seats get nothing. This does not weaken the scheme: the face was already fixed by the chain and your roll number, so knowing it a moment early lets you change nothing. The secret `s[k]` is still published only with the roll, to everyone.

## How it is tested

The test vectors in [packages/fair_dice/test/vectors.json](https://github.com/sam27697/ludo/blob/main/packages/fair_dice/test/vectors.json) were produced by two independent implementations, one in Dart and one in Python, written from the specification and agreeing byte for byte. Any implementation that does not reproduce them is wrong. Uniformity was measured over 2.4 million draws in 20 trials and matched what a fair die gives.

## Where the code lives

| Part | Location |
|---|---|
| Chain, reveal check and HMAC draw | [packages/fair_dice](https://github.com/sam27697/ludo/blob/main/packages/fair_dice) (pure Dart, no I/O) |
| Verification record and page | [docs/VERIFY.md](https://github.com/sam27697/ludo/blob/main/docs/VERIFY.md), `packages/ludo_server/lib/src/verify_*.dart` |
| Browser and Python checkers | served at `https://provefair.app/v/verify.js` and `/v/verify.py` |

Next: [[Verify a roll step by step]]
