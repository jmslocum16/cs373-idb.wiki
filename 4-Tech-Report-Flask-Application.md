## Flask Application

The Flask application has routes for players, seasons, and teams. The server also has routes for the about page, and the javascript we use to create the sortable tables in our statistics pages.

Our server dynamically generates the necessary pages for our splash, teams, seasons, and players. The team, season, player, and splash page all have templates in our templates directory. All of the template pages extend the base.html file that defines the header each page displays.

The team page endpoint dynamically determines how many decades the team's statistics span and builds an accordion pane for each respective decade. Each decade's accordion pane is then filled with the correct season and player statistics.

The player page endpoint returns a dynamic HTML page with the correct statistics for a given player in the database. The player template creates an accordion pane for each season returned by the database query for the given player ID. 

The season page endpoint returns a dynamically generated HTML page with the statistics for each team that played during that season. The teams are sortable by each statistical category.

The splash page endpoint returns a generated HTML for three sections (plus links to our about page and unit testing page). The seasons are displayed in reverse chronological order, the teams are sorted and displayed alphabetically, and the players are sorted alphabetically by last name and displayed depending on the active alphabet tab. Some letters are not present because there is currently no player in the NBA with a last name starting with that letter; however the splash page will still display correctly when such players are added.