# Lester and Lyka e-Bingo game

A BINGO game for parties, played on phones. Players scan a QR code and get their own card. The host draws the numbers and calls them out loud.

- **Player page:** https://git-smfrancisco.github.io/e-bingo-game/
- **Host page:** https://git-smfrancisco.github.io/e-bingo-game/host.html (only the host's Google account can run the game)

## How to play

### Host

1. Open the host page and sign in with Google.
2. Press **New game**, then **QR code**, and let the players scan it.
3. Watch the player list. A ✓ means the player confirmed their card.
4. Press **Start the game**. This locks every card and confirms anyone who hasn't done it yet.
5. Press **Draw a number** and call it out loud. For more excitement, use **Suspense draw** (see below).
6. When someone shouts "BINGO!", check their card against the drawn numbers on your screen. The game does not check for a winner.
7. Press **New game** to play again. This clears the drawn numbers, marks and confirmations.

#### Suspense draw

Press **🥁 Suspense draw** instead of **Draw a number** to reveal the number one tap at a time: the letter, the first digit, then the last digit. Let the players shout their guesses in between. Numbers below 10 start with a zero, so B7 is "0", then "7".

If the number has a nickname, **💡 Give a hint** shows it before the digits.

#### Nicknames and sounds

Numbers can have nicknames, like "Debut!" for I18. Press the gear icon to edit them or to turn the suspense sounds off. The gear only works after you press **New game** and before you press **Start the game**.

### Players

1. Scan the QR code with your phone's camera and enter your name.
2. Press **Keep this card** or **Get a different card**. You can switch cards until the host starts the game.
3. To fix your name, tap the pencil beside it. This also works only until the game starts.
4. When a number on your card is called, tap it to mark it. Tap again to unmark it.
5. Shout "BINGO!" when you complete a line.

You can close the browser and come back to the same card. Use the same phone and browser, and not a private window.

## Good to know

- No two players can have the same card.
- Players who join after the start get one random card and can't change it.
- It can take about 2 minutes for a player who leaves to show as offline. A locked phone also shows as offline, but the player keeps their card.
- Tested with 50 players joining.

## How it's built

Plain HTML, CSS and JavaScript, with nothing to install or build. It uses Firebase for sign-in (Google for the host, anonymous for players) and Firestore for the data.

| File | What it does |
|---|---|
| `index.html` | Player page |
| `host.html` | Host page |
| `firestore.rules` | Security rules: who can read or change what |

The `firebaseConfig` in the pages is not a password. It only says which Firebase project to use. The security rules protect the data.

## Set up your own copy

1. Create a project in the [Firebase console](https://console.firebase.google.com). Turn on Firestore, and turn on **Google** and **Anonymous** under **Authentication > Sign-in method**.
2. Add a web app to the project. Copy its `firebaseConfig` into both `index.html` and `host.html`.
3. Under **Authentication > Settings > Authorized domains**, add `127.0.0.1` for testing and `YOUR-USERNAME.github.io` for the live site.
4. Paste `firestore.rules` into **Firestore Database > Rules** and press **Publish**.
5. Open `host.html` with a local web server, such as the Live Server extension in VS Code, and sign in. It says you are not the host and shows your ID.
6. In `firestore.rules`, replace the ID inside `isHost()` with yours, then publish the rules again.
7. Push the files to a GitHub repository and turn on GitHub Pages under **Settings > Pages**.

Pushing to GitHub does not update the security rules. Whenever `firestore.rules` changes, publish it again in the Firebase console.
