`raptor` is capable of saving any data struct recursively to the savegame.

A common practise is to create a "savegame" in your main menu room that holds all the settings of the game (like sound volume, resolution, locale settings, etc). To prevent your players from tinkering with the file, this settings file is normally encrypted, so you have a better chance to receive reliable values when you load your settings.

To persist your HighScoreTable through `raptor`, you have three options:

## Option 1: GLOBALDATA
This option is best for arcade games or other small games (like game-jam submissions) that can not save their progress to be continued later.<br/>
This option is _not recommended_ for games, that can save their progress to a file, where the player may continue at a later point in time. Please consider Option 2 or 3 for such games.

`raptor` creates a global struct, which is accessible through the `GLOBALDATA` macro. Whatever you put in this struct, will be part of the savegame.

_Why is this option not good for games that save their progress?_<br/>
Because, as written above, `GLOBALDATA` is _always_ written to the savegame! So if you create 5 savegames from 5 different progressions through the storyline, each savegame would keep its own HighScoreTable!<br/>
You don't want that. You want a HighScoreTable to be unique. Only one shall exist.

**Saving your HighScoreTable in GLOBALDATA**
```JS
var hsTable = new HighScoreTable(10, scoring.score_high);
GLOBALDATA.highscores = hsTable.data;
```

The HighScoreTable holds a `data` member, which contains the entries and everything needed to be rendered. As `data` is a struct (and therefore a reference type), you can assign it any time to `GLOBALDATA`.

**Restoring your HighScoreTable from GLOBALDATA**
```JS
// After your game has been loaded
var hsTable = new HighScoreTable(10, scoring.score_high);
hsTable.assign_data(GLOBALDATA.highscores);
GLOBALDATA.highscores = hsTable.data; // Make sure, you assign the current pointer to GLOBALDATA
```

## Option 2: Game Settings File
As mentioned at the start of this page, it's a common practise, to create a savegame file that holds the games' settings.

This is a perfect place to also add your highscore table to this file. No matter, if your settings are contained in a global struct, in the `data` member of the _MainRoomController_ or anywhere else. As long as your games ensures, that only one settings file exists, it's a perfect place, to add your HighScoreTable to the data of this settings struct.

To do this, you use a similar code as shown above, in option 1. Just invoke the `.assign_data` method with on your `HighScoreTable` with any member in your settings struct.

## Option 3: Dedicated HighScore File
This is the universal option, that works always, but it requires a few extra lines of code.

I recommend, using [SNAP](https://github.com/JujuAdams/SNAP) to serialize/deserialize your HighScoreTable, but you can use, whatever you like, of course.

I can not provide much code here, as there are many different ways to put a struct to a file, just remember, that the same principles apply as in the other options:
* write  the `.data` of your HighscoreTable to a file 
* and when you read the file back, invoke the `.assign_data` method on the `HighscoreTable` class, like shown in the example above.
