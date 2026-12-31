# Five Parsecs adventure generator

A fan-made, single-page mission and event roller for Five Parsecs From Home.

## What it does

- Rolls Patron, Opportunity, Rival and Quest missions
- Rolls travel, campaign and character events
- Works out opponent numbers, Specialists and the Lieutenant
- Opens a crew save from the crew generator to set how many are fighting
- Keeps an editable mission log with outcome notes
- Downloads the log as a PDF, or as JSON you can reopen and update

## How to use it

Open `index.html` in a browser, or use the GitHub Pages link for this repo.

The rulebook's tables are **not** included. Open "Your rulebook tables" and enter rows from your own copy:

    [category]
    low-high | category name

    [enemy:category name]
    low-high | enemy name | +1

The last number is the enemy's Numbers modifier. Without a matching row, the tool shows the d100 result to look up.

Your tables are saved in your browser where possible. Keep your own copy as a `.txt` file, and do not upload it to a public repo.

PDF downloads need an internet connection, to load the jsPDF library. Opening a saved log replaces the one on screen.

## Not covered

Difficulty modes, special Rival or Quest bonuses, enemy stats and weapons. A returning Rival keeps its enemy type, so use your recorded one instead of a new roll.

Unofficial; not affiliated with the game's author or publisher.
