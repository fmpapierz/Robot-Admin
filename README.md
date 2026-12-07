# Robot Race – Admin

The administrator's console for the Chicago Robot Race game.

## What is here

| File | What it is |
|---|---|
| `index.html` | The sign-in page. It turns the administrator's password into a signing key (in the browser, nothing is sent anywhere) and then shows the game with the Admin panel switched on. |
| `game.html` | A copy of the one-file game. It is the same game the players have; the Admin panel only appears when the sign-in page hands it the right key. |
| `admin-key.json` | The administrator's **public** key (`{"pub": "..."}`). Not secret. While it is empty, the sign-in page offers first-time setup instead of sign-in. |

## How it is protected

There is no server behind the game: players talk to each other through public relay servers, where anybody can write. So the administrator's words cannot be protected by hiding them. Instead:

- The password is turned into an Ed25519 signing key (PBKDF2-SHA-256, 2,000,000 rounds).
- Everything the administrator does (kick, ban, mute, freeze, move, drive, flash, messages, leaderboard edits) is **signed** with that key.
- Every copy of the game holds only the public key from `admin-key.json` and checks the signature, the time and a one-time number on every word before obeying it.

Without the password nobody can produce a word that passes the check. The strength of all this is the strength of the password: use a long one.

## First-time setup

1. Open the site. It asks for a new password (12 characters or more) and shows an **admin code**.
2. Put that code into `admin-key.json` in this repository (or send it to Claude to install).
3. Open the site again and sign in with the password.

To change the password, empty `admin-key.json` (`{"pub": ""}`), and do the setup again.

## What the Admin panel does

- Lists the open lobbies; **Watch** one unseen, or **Join** it.
- For each player in the game being watched: Kick, Ban, Mute, Freeze / Unfreeze, Bring here, Go in front, Follow cam, Drive their car, Reset, and flash a giant robot, a rubber duck or a STOP wall in front of them.
- Message to one game or to everyone; Freeze all / Unfreeze all.
- Leaderboard with Edit, Remove and Ban on every line.
- The lists of banned and muted players, with Unban / Unmute.
