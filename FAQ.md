# FAQ

**Is this open source?**
No. It is *source-available*: public so anyone can check the game is fair. You may read it and run it locally for that purpose. Anything else needs written permission. See [[License and permissions]].

**Does "verifiable" mean the dice are perfectly random?**
No, and the app never says so. It proves the server fixed every roll before the game, could not pick outcomes, and could not change a roll after the fact. It cannot prove the server's own secret came from a good random source. Details in [[How fairness works]].

**Can the server see my seed and pick rolls that beat it?**
No. The server publishes its fingerprint (`chain_commit`) when the room is created, before any seed arrives. After that, every roll is locked in.

**I did not set a seed. Are my games still verifiable?**
Yes. The server gave your seat a seed and marked it `origin: "server"`. Every roll is still checkable, but your seat added no randomness of its own. The app and the verification page show which seats did.

**Can I see the next roll in advance?**
Not anyone else's. Your own app gets your face a moment before you tap, so the die shows instantly, but that face was already fixed and you cannot change it. The secret for roll `k` is published only with roll `k`, and it says nothing about roll `k+1`. See [[How fairness works#your-own-face-shows-instantly]].

**Can a computer seat cheat?**
No. Its dice come from the same chain as everyone's, its seed is drawn by the server and marked as such, and it picks moves from the board alone. It never sees the chain, a seed or a future roll. See [[How fairness works#computer-seats]].

**Are games with strangers verifiable too?**
Yes. A game found with *find a game* is an ordinary room, and every roll in it is verifiable in the same way.

**How long can I check a game?**
The record at `https://provefair.app/v/<game_id>` is kept for 90 days after the game ends.

**Why is my name not on the verification page?**
By design. Records hold seat numbers and colours only: no names, room codes or IP addresses.

**Why does the verification page not open the app?**
On purpose. If the app opened its own audit page, it would be marking its own homework. The page is plain web, for anyone, with or without the app.

**Why did I get a 6 that I did not roll?**
That is a *banked six*: another player took the exceptional release after 10 rolls without a 6, and every other player got one. See [[Game rules]]. It is not a roll, so it has no reveal, and the record lists it.

**A check failed. What do I do?**
Save the `.json` record and the checker's output, and report it privately. See [[Reporting security issues]].

**Can I use this code in my own game?**
Not without prior written permission. Open an issue titled **Permission request**. See [[License and permissions]].

**Can I contribute?**
Pull requests are not a way to get permission to reuse the code. For a bug, open an issue. For a security problem, use private reporting.
