# Scrabble score

*You play the words. We keep score.*

An offline scorekeeper for 2–4 people playing French Scrabble. Enter a score, place tiles on a digital grid, or take a photo of the board. The app tracks turns, tiles left in the bag, and final scores.

**Language and scoring:** Version 6 has a French interface and uses French tile values and a 102-tile bag. This guide includes the French button labels so you can find them on screen.

## Quick start

1. Download [scores-v6.html](./scores-v6.html) from this repository.
2. Open the downloaded file in a browser with JavaScript enabled.
3. Select **Joueurs** (Players), enter the players’ names, and add a third or fourth player if needed.
4. Save your changes and record the first move.

The entire app runs in one HTML file. You can play offline without an account, a server, or any dependencies to install.

## Three ways to record a move

| Mode | How to use it |
| --- | --- |
| Quick entry | Enter the score and, optionally, the word. Fill in **Lettres posées** (Tiles placed) to keep the bag count accurate. |
| **Saisir sur la grille** (Enter on the grid) | Choose **→ Horizontal** or **↓ Vertical**, tap the first empty square, and enter the new letters. The cursor skips tiles already on the board. |
| **Scanner le plateau** (Scan the board) | Take or select a photo after the move. Check the proposed letters in yellow, correct any mistakes, and confirm the score. |

For example, when you extend **CHAT** to **CHATS**, you play just one new tile. In quick entry, enter **1** under *Lettres posées*. On the grid, add only the **S**. The app scores the entire word without reusing previously covered bonus squares.

Grid scoring includes crosswords, letter and word multipliers, blank tiles, and a 50-point bonus for playing all seven tiles. To play a blank, check **Joker** (Blank) and select the letter it represents. The tile remains worth zero points.

### Getting a good scan

Photo recognition is **experimental**. The app uses the red bonus squares or the lines of the 15 × 15 grid to locate the board. If automatic detection fails, mark the four corners manually.

- Keep the entire grid in the frame, with the letters upright and the board facing the same way each turn.
- Avoid glare and strong shadows. Select **Voir la photo** (View photo) to check the proposed letters against the original.
- When switching from quick entry to the grid or scanner, first recreate the board as it stood **before the next move**. This reference board adds no points.

The app does not check words against a dictionary. A single photo of the finished board cannot reconstruct each player’s moves.

## During the game

- **Tile bag** — The app starts with 102 tiles and deals seven per player. If you skipped a tile count, select **Corriger** (Correct) and enter the actual number left in the bag. A banner appears when the bag is empty.
- **Turns** — Confirming a move advances to the next player. Tap a player’s card to change whose turn it is, or select **Passer** (Pass).
- **History** — Tap the pencil to correct a word or score. To change confirmed tiles, use **Annuler le coup** (Undo move) until you reach the affected turn, then replay the moves you removed.

## Final scoring

Select **Fin de partie** (End game) and choose the player who emptied their rack when the bag was empty. Enter the **point value** of each opponent’s remaining tiles. The app deducts those points from each opponent and awards their sum to the player who went out. The highest final score wins.

| Player | Before | Adjustment | Final score |
| --- | ---: | ---: | ---: |
| Alice, who went out | 210 | +15 | **225** |
| Bernard | 225 | −8 | 217 |
| Claire | 198 | −7 | 191 |

If nobody can play, select **Personne · partie bloquée** (Nobody — stalemate). Each player loses only the value of their remaining tiles. For manual adjustments, use **− Retirer** (Subtract) or **+ Ajouter** (Add).

## Save or transfer a game

The app saves the current game in your browser’s local storage when available. **Export your game before starting another one, switching HTML files, or clearing browser data.**

1. Select **Exporter la partie** (Export game) to download one JSON file per game.
2. Open the app on the destination device and select **Importer** (Import).
3. Choose the JSON file, check the players and move count, then confirm. Importing replaces the open game.

Exports include player names, moves, saved board positions, and score adjustments. Photos are processed on your device and excluded from exports.

## Technical notes

[scores-v6.html](./scores-v6.html) contains the HTML, CSS, and JavaScript. The app uses Canvas for image processing, `localStorage` for browser saves, and `carnet-1` as the JSON export format identifier.

### Quick scoring check

On an empty grid, play **CHAT** horizontally from H7 to H10. The opening move should score **18 points**. Add **S** at H11 on the next turn. **CHATS** should score **10 points** because the center bonus was used on the opening move.

## Rules reference

[Fédération française de Scrabble — Règlement international du Scrabble classique](https://www.ffsc.fr/classique.php?page=reglements), effective September 1, 2026. See section 5 for endgame scoring.

*Every Word Counts is an independent project with no official affiliation with the publishers of Scrabble.*
