You create a highscore table for your game through the constructor of this class

```JS
var hstable = new HighScoreTable(10, scoring.score_high);
```

The first parameter is the maximum number of entries to store in the table. The class takes care to rotate the last entry out, if a new one is added.

The second parameter defines the sort order of the table. This is done through the `scoring` enum:
```JS
enum scoring {
	score_high	= 1,
	score_low	= 2,
	time_high	= 3,
	time_low	= 4,
}
```

|Scoring|Use, when...|
|---|---|
|`score_high`|...you create a normal arcade-style highscore game. Highest score is on top.|
|`score_low`|...you create a game, where points are bad (like in the `"Hearts"` card game). Lowest score is on top.|
|||
|`time_high`|...you create kind of a survival game. Highest time is on top.|
|`time_low`|...you create some kind of racing game. Fastest time is on top.|

# Functions
There are several functions provided that shall make maintaining a highscore table easy:

## reset()
```JS
/// @function		reset()
/// @description	Remove all entries and start over with a new array
```

## size()
The number of entries in the table.
```JS
/// @function		size()
/// @description	Gets the number of entries in the table (not the array size)
```

## get_highscore_rank(_value)
This function checks, if the specified value has earned a rank in the highscore table. Based on the `scoring` you provided, this function knows, whether to interpret the `_value` as a time or a score value and how to order it.<br/>
If the `_value` fits in the table, the rank is returned. If the `_value` is not good enough for a highscore, `-1` is returned.

**TIPP:** Use this function to check, if the player reached a high score, before you add it to the table.<br/>
This way you can present a message like<br/>
`Congratulations! You reached Rank #3 in the all-time-highscores! Enter your name in the box below:` or something similar.

```JS
/// @function		get_highscore_rank(_value)
/// @description	Returns the place in the highscore table for a specific
///			score value. Which field is compared depends on the "scoring"
///			of the table (score high/low, time high/low).
///			If the supplied value is not good enough for a place in the
///			highscore table, -1 is returned.
/// @param {real}	_value	The value to compare in the table
/// @returns {int}	The place in the highscore table or -1, if no highscore.
```

## register_highscore(_name, _score, _time, _id = undefined)
```JS
/// @function		register_highscore(_name, _score, _time, _id = undefined)
/// @description	Add a new entry to the highscore table.
///			The added entry is returned or undefined, if the 
///			score or time was not good enough for the table.
/// @param {string} _name	The name of the player
/// @param {int} _score		The points reached.
/// @param {int} _time		The running time of the game. Expected to be in milliseconds.
/// @param {any} _id		Optional value if you have some unique player ids in your game.
/// @returns {HighScoreEntry} The entry generated or undefined, if this was not a highscore.
```

# List functions
If you want to render the table for yourself, because you use [Scribble](https://github.com/JujuAdams/Scribble) or any other rendering library, this group of functions lets you retrieve the table on a _per-column_ basis; this means, you can retrieve the list of names (one per line), or the list of scores (one per line), ordered as they would be displayed on screen.

## get_rank_list(from_rank = -1, to_rank = -1, prefix_character = "#")
```JS
/// @function		get_rank_list(from_rank = -1, to_rank = -1, prefix_character = "#")
/// @description	Get a list of ranks, one per line. This is useful
///			for rendering the table. This is your "rank" column.
///			NOTE: "rank" parameters are 1-based, NOT 0-based!
///			rank 1 returns the leader of the table!
/// @param {int=-1}	from_rank. Leave at -1 to receive everything.
/// @param {int=-1}	to_rank. Leave at -1 to receive everything.
/// @param {string="#"}	prefix_character. The character to print as prefix to the rank number.
```

## get_name_list(from_rank = -1, to_rank = -1)
```JS
/// @function		get_name_list(from_rank = -1, to_rank = -1)
/// @description	Get a list of names, one per line. This is useful
///			for rendering the table. This is your "name" column.
///			NOTE: "rank" parameters are 1-based, NOT 0-based!
///			rank 1 returns the leader of the table!
/// @param {int=-1}	from_rank. Leave at -1 to receive everything.
/// @param {int=-1}	to_rank. Leave at -1 to receive everything.
```

## get_score_list(from_rank = -1, to_rank = -1)
```JS
/// @function		get_score_list(from_rank = -1, to_rank = -1)
/// @description	Get a list of scores, one per line. This is useful
///			for rendering the table. This is your "score" column.
///			NOTE: "rank" parameters are 1-based, NOT 0-based!
///			rank 1 returns the leader of the table!
/// @param {int=-1}	from_rank. Leave at -1 to receive everything.
/// @param {int=-1}	to_rank. Leave at -1 to receive everything.
```

## get_time_list(from_rank = -1, to_rank = -1)
```JS
/// @function		get_time_list(from_rank = -1, to_rank = -1)
/// @description	Get a list of times, one per line. This is useful
///			for rendering the table. This is your "time" column.
///			NOTE: "rank" parameters are 1-based, NOT 0-based!
///			rank 1 returns the leader of the table!
/// @param {int=-1}	from_rank. Leave at -1 to receive everything.
/// @param {int=-1}	to_rank. Leave at -1 to receive everything.
```

## get_created_list(from_rank = -1, to_rank = -1)
```JS
/// @function		get_created_list(from_rank = -1, to_rank = -1)
/// @description	Get a list of creation dates, one per line. This is useful
///			for rendering the table. This is your "created" column.
///			NOTE: "rank" parameters are 1-based, NOT 0-based!
///			rank 1 returns the leader of the table!
/// @param {int=-1}	from_rank. Leave at -1 to receive everything.
/// @param {int=-1}	to_rank. Leave at -1 to receive everything.
```

