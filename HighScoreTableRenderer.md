You can place this object in a room and in the `Room Start` event (or the `Create` event of any controller object), you just need to invoke `set_table(_table)` on the `HighScoreTableRenderer` to make it render the highscores to the screen.

### Surfaces
As rendering an entire table with an unknown number of rows and multiple formatted columns is _expensive_ in CPU terms, the renderer objects do not draw the table to the screen directly.<br/>
Instead, they draw the table to a private `Surface` only once (in the `set_table` function) and later on, in the `Draw` event they just draw that pre-rendered surface to the screen, saving tons of CPU time.

**To force an update of the surface, you can invoke the `update()` function of the `HighScoreTableRenderer`. This will re-create the surface with the latest data!**

## Variable Definitions
The `HighScoreTableRenderer` holds a large amount of _Variable Definitions_ to make it as flexible as it possibly can be. The advantage of this is, that you won't be forced to subclass a renderer just because something visual shall change. Chances are good, that you can achieve the desired result just by setting some of the variables.

These are settings of the `HighScoreTableRenderer` of the demo room in the repository:
![image](https://user-images.githubusercontent.com/19487451/194895983-7eb0b5c8-f7fe-4ae5-8ad4-b6fa4e5077e6.png)

Most of them are self-explanatory, just let me pick some specials to explain in detail:

* `rank_default_font` - If you do _not_ specify any Rank 1,2,3 font, the `rank_default_font` will be used. So this is the only font you _must_ set.
* `rank_default_color` - see `rank_default_font`, they behave identical.
* `from_rank`, `to_rank` - Allows you to only render parts of the table. You can use this to support _paging_ for large tables.
* `draw_on_gui` - If you disable this, the object will render in the `Draw` event instead of `DrawGUI`.
* `draw_debug_frame` - in case you receive unexpected results when rendering, you can turn this on to have a transparent green underlay drawn, which has the exact size of the pre-rendered surface. This way you can easily find problems, like overlaps with other elements or maybe even a bug in the `HighScoreTableRenderer`. Please open an issue, if that's the case! 
* `render_background_darken` - Specify a value from 0...1 for the amount of darkening of the background of the table.
