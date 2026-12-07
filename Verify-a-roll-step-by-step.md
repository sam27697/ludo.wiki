# Verify a roll step by step

There are three ways to check a game, from easiest to most independent. All three apply the same checks.

## Option 1: the verification page

At the end of a game the app shows a link like:

```
https://provefair.app/v/<game_id>
```

The page lists the fingerprint (`chain_commit`), every player's seed and where it came from, and every roll with its secret (`reveal`) and face. Your browser checks each roll and fills in the *chain* and *die* columns. The summary line at the top says whether every roll passed.

Records are kept for **90 days** after the game ends. Pages show seat colours only: no names, no room codes, no IP addresses. A computer seat is marked *computer*, and its seed is always marked as drawn by the server.

## Option 2: the Python checker (do not trust the page)

A page that checks itself proves little, so the same check ships as a standalone script, using only the Python standard library:

```bash
curl -sO https://provefair.app/v/verify.py
python3 verify.py <game_id>
```

It prints one line per roll, then either `PASS: <n> rolls verified against chain_commit <commit>` (exit code 0) or `FAIL: <what>` (exit code 1). It also accepts a URL of a `.json` record or a local file path. The raw record is at `https://provefair.app/v/<game_id>.json`.

Read the script before you run it. It is short on purpose.

## Option 3: by hand

You need four values from the record (or from the messages your app received during the game):

| Value | Where it comes from |
|---|---|
| `chain_commit` | published when the room was created |
| `game_id` | published when the game started |
| `client_seeds` | published when the game started |
| `reveal` for roll `k`, and the face shown | published with each roll |

### Step 1: check the reveal belongs to the chain

Hash the reveal once. The result must equal the previous reveal, or `chain_commit` for roll 1:

```
SHA-256(reveal[k]) == reveal[k-1]        (reveal[0] is chain_commit)
```

Hash the **bytes** the hex stands for, not the hex text.

### Step 2: recompute the face

```python
import hashlib, hmac

def draw_die(reveal_hex, game_id, client_seeds, k, d=0):
    key = bytes.fromhex(reveal_hex)
    r = 0
    while True:
        msg = f"{game_id}|{client_seeds}|{k}|{d}" + (f"|r{r}" if r else "")
        digest = hmac.new(key, msg.encode("utf-8"), hashlib.sha256).digest()
        for i in range(8):
            u = int.from_bytes(digest[4*i:4*i+4], "big")
            if u < 4294967292:
                return u % 6 + 1
        r += 1
```

The result must equal the face shown for that roll.

### Step 3: check the record as a whole

- `client_seeds` equals the seeds list joined as `seat:seed` with `|`, in ascending seat order.
- Roll numbers run 1, 2, 3, ... with no gap and no repeat.

## Worked example (official test vectors)

From [docs/FAIRNESS.md section 2.4](https://github.com/sam27697/ludo/blob/main/docs/FAIRNESS.md):

```
game_id      = 7f3a9c1e5b2d4068
client_seeds = 0:alice-seed|2:bob-seed
chain_commit = 4b871c475275752379eceb6bcb00f855d4dbc4231e43081924f7ea52135efcbe
s[1]         = 5187a31a21e561dd91798c4641381afab4e229b6b28b9ed040d2ef61d4c8eac0
s[2]         = 2181ae443ee0898c4237cfde714858b2d0c78f58d5c1be605572616fc63b43d1
```

```python
c  = "4b871c475275752379eceb6bcb00f855d4dbc4231e43081924f7ea52135efcbe"
s1 = "5187a31a21e561dd91798c4641381afab4e229b6b28b9ed040d2ef61d4c8eac0"
s2 = "2181ae443ee0898c4237cfde714858b2d0c78f58d5c1be605572616fc63b43d1"
g, cs = "7f3a9c1e5b2d4068", "0:alice-seed|2:bob-seed"

hashlib.sha256(bytes.fromhex(s1)).hexdigest() == c    # True
hashlib.sha256(bytes.fromhex(s2)).hexdigest() == s1   # True
draw_die(s1, g, cs, 1)                                 # 6
draw_die(s2, g, cs, 2)                                 # 1
```

## If a check fails

A failed check on a real game is exactly what this system exists to catch. Save the `.json` record and the output, then report it privately as [[Reporting security issues]] describes.

## What about the extra sixes?

Some rules add a release or a *banked six* on top of the rolls (see [[Game rules]]). Those are published rules applied after the fair draw. They never change a rolled face, and the record lists them separately (`releases`, `declined`, `lapsed`, `grants`). A banked six is not a roll, so it has no reveal.
