This is a quick list on how to add Games / Genres to the database during the development phase.

1. Go to the [database/migrations](https://github.com/jonzenor/ChristianGuilds/tree/development/database/migrations) Directory
2. Click on [populate_game_genres_table](https://github.com/jonzenor/ChristianGuilds/blob/development/database/migrations/2020_08_19_025220_populate_game_genres_table.php) or [populate_games_table.php](https://github.com/jonzenor/ChristianGuilds/blob/development/database/migrations/2020_08_19_030733_populate_games_table.php) file
3. Click on the PENCIL icon on the right (if you are not logged in you will be asked to log in and then have to click on the pencil again)
4. At the bottom of the file copy the $games[] or the $genres[] line as many times as needed. Update the information in the lines as appropriate.
5. When completed, click on the Propose Changes button
6. Review your changes and then press the green "**Create Pull Request**" button in the big yellow box.
7. You do not need to fill out a comment, but you can if you want, then press the green "**Create Pull Request**" button underneath the text box.

The changes now have to go through an approval process (by Jon) and have to pass a code test. You do not need to do anything else here, but you can watch to make sure the code checks complete (usually takes 1-2 minutes) to make sure you didn't jack up any code.

Only change the bottom portion of the file where the list of games/genres are. You only need to copy the one $genres[]/$games[] line, not the entire code section. Ask Jon if you have any questions.

# Thank you so very much for helping fill in this data!