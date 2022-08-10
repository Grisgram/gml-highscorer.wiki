`raptor` is capable of saving any data struct recursively to the savegame.

A common practise is to create a "savegame" in your main menu room that holds all the settings of the game (like sound volume, resolution, locale settings, etc). To prevent your players from tinkering with the file, this settings file is normally encryptet, so you have a better chance to receive reliable values when you load your settings.

To persist your HighScoreTable through `raptor`, you have two options:

## Option 1: GLOBALDATA
This option is best for arcade games or other small games (like game-jam submissions) that can not save their progress to be continued later.<br/>
This option is _not_ recommended for games, that can save their progress to a file, where the player may continue at a later point in time. Please consider Option 2 for such games.

`raptor` creates a global struct, which is accessible through the `GLOBALDATA` macro. Whatever you put in this struct, will be part of the savegame.

_Why is this option not good for games that save their progress?_<br/>
Because, as written above, `GLOBALDATA` is _always_ written to the savegame! So if your create 5 savegames from 5 different progressions through the storyline, each savegame would keep its own HighScoreTable!<br/>
You don't want that. You want a HighScoreTable to be unique. Only one shall exist.

**Saving your HighScoreTable in GLOBALDATA**
```JS
var hsTable = new HighScoreTable(10, scoring.score_high);
GLOBALDATA.highscores = hsTable.data;
```

The HighScoreTable holds a `data` member, which contains the entries and everything needed to be rendered. As `data` is a struct (and therefore a reference type), you can assign it any time to `GLOBALDATA`.

**Restoring your HighScoreTable from GLOBALDATA**
```JS
```JS
// After your game has been loaded
var hsTable = new HighScoreTable(10, scoring.score_high);
hsTable.data = GLOBALDATA.highscores;
```

