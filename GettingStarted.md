# Getting Started

First unpack `Hisho86` into any folder you want to. Run `hisho86.exe`. You should see following:

[SettingsCreateScreenshot]

Open newly created file `config/local.hjson` using your favorite text editor. Settings are divided into few sections.
Focus on `Important settings` section, fill paths you indeed to use. Each settings is described with comments to explain
what it does.

Below is sample configuration:

[SampleConfigurationScreenshot]

If you wish to you can check `Fine Tuning` section to set everything up to your liking. Those settings are little more
advanced and most users won't find anything useful there.

Don't worry too much about making a mistake - `hisho86` will check your configuration before starting and tell you if
something looks fishy.

With configuration complete run `hisho86.exe` again. You should see main menu:

[MainMenuScreenshot]

Just press enter to select `Sync all` option. You will start to see progress bars showing you what is currently happening.
Depending on amount of games you selected this might take a lot of time. Just leave it going.

If you has unsorted games in `unsortedGames` path you might be asked questions to help program determine which game
you have in the folder. You will be asked either simple yes/no questions:

[YesNoOrganizeScrenshot]

or presented with list of games to select from:

[ListOrganizeScreenshot] 

Just press `y` or `n` for yes/no questions, or use arrows and enter to select proper answer when presented with the list.

After games are organized program will test whenever websites it uses changed. Sometimes you might be shown something like this:

[DifferenceInSourcesScreenshot]

If the site changed from what we know they should have you will see red lines starting with minus sign and green lines starting
with plus sign. Red lines show what is missing, green lines show what is added. In the example above the box cover image
changed, so that's minor change - you can safely select `Yes` to continue. If the changes were really drastic and 
game titles, genres etc. were all missing it's better to select `No` and notice us about this problem.

Afterwards some more progress bars will appear. Again, speed depends on your connection and amount of games.
At some point it will finish:

[FinishedScreenshot]

Now open your launchbox and enjoy!

If you add new games to your game folder(s) just run the script again and all games will be added to launchbox, while 
keeping all changes you made in launchbox! The only exception is game deletion. 

## Deleting game
If you delete game in launchbox it won't be deleted from your hard disk. If you want to delete a game use launchbox 
to open game directory and remove whole directory. During next use of `hisho86.exe` the game will be removed from launchbox.