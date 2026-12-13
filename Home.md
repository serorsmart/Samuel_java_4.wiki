# Dragon Kingdom: Battle of the Realms

For Java Assignment 4, I adapted my Assignment 3 Java console game into a playable browser game. Both versions are included in this repository.

## How to play

Choose a dragon, an elemental power, and a magic ward, then click **Enter the arena**. Pick **Spark**, **Surge**, or **Ancient Fury** each round. Stronger attacks deal more damage when they land, but are less accurate.

The health bars show how much health each dragon has left, and the battle journal records each turn. Click **Play Again** after a duel to start a fresh match. Use the **Music** button to turn the soundtrack on or off.

## How the two versions compare

- **Game flow:** `DragonKingdom.java` runs setup, turns, and replay in the console. In the browser, `game.js` handles player choices, turns, and the **Play Again** button.
- **Combat rules:** The Java dragon, power, and ward classes define stats and combat behavior. The browser version keeps those rules in `rules.js`.
- **Display:** `RealmDisplay.java` prints menus and battle updates in the terminal. The browser uses HTML and CSS to display the arena, health bars, and battle journal.

The original Java source is in `original-java/Samuel_Java_3/`. The browser game is in `warsim-battle/`.

## Improvements after playtesting

I added **Choose your attack** above the move buttons so players know how to take their first turn. I also updated the battle journal to say **missed** when an attack fails and report damage and ward absorption when it lands. I tested victory, defeat, and replay in the browser.