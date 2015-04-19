## RESTful API

Due to our programming backgrounds and simplicity on the client side, we chose to do the bulk of the computation on the server. As such, our API to access the data is relatively straightforward. Since our three pillars of content are Seasons, Players, and Teams, we created a REST endpoint for each of these. Each endpoint takes in the desired season, player, or team, and generates a json object containing the statistics for that season, player, or team.

![API Endpoints](http://i60.tinypic.com/120mmgx.png)

### Seasons Endpoint

The seasons endpoint generates a json object listing all of the seasons with stat lines in our database. The endpoint has no required parameters as it returns a collection of all of the available seasons. These seasons should be used as the basis for making requests on a per-season basis, in any of team, player or season requests.

### Season Endpoint

The season endpoint generates a json object of team statistics for all teams in the input season. The endpoint takes a season year (where a season’s year is the year that the season started in; that is, the 1999-2000 season would have a season year of 1999), and searches the database for statistics entries corresponding to the input year. As our statistics for players and teams are stored in the same table, we then remove player statistics lines for the input season, so that the result is several stat lines for each individual team that existed during the input season.

As previously mentioned, requests for season information for seasons before 1974 have undefined behavior, as the earliest season that we are able to retrieve statistics for is 1974.

### Players Endpoint

The players endpoint generates a collection of json objects of all of the players with available stat lines in our database and their corresponding statistics. This endpoint does not have any required inputs as it returns every player with available statistics. Each player will have an ID that can be used  should be used as the basis for requests to the player and the player-by-season endpoint.

### Player Endpoint

The player endpoint generates a json object of the player with the corresponding ID. This endpoint is primarily for convenience (eg, to minimize network traffic), as the players endpoint above will return all player objects in the database.

### Player By Season Endpoint

The player endpoint generates a json object of player statistics for the input season that the player has statistics for in their NBA career. The endpoint takes a player ID and retrieves all stat lines for the corresponding player. The single season stat line for the player is returned as a json object.

### Teams Endpoint

The teams endpoint generates a json object containing the collection of all of the teams in our database with available statistics. This endpoint does not have any required inputs similar to the players endpoint as it returns all of the available teams. This endpoint should be used as the basis for future requests to the team and team-by-season endpoints.

### Team Endpoint

The team endpoint generates a json object the of team with the given ID. As with the player endpoint, this endpoint is provided primarily for convenience, as the teams endpoint provides this information for all teams. Some teams have changed location throughout their existence, for example the Oklahoma City Thunder changed location and name from the Seattle SuperSonics in 2008. For teams such as this, the stats for the team’s existence (to the extent that the NBA has stats recorded) will be available regardless of name changes. However, be aware that their names will always be represented by the name as  they are currently known.

### Team By Season Endpoint

The team endpoint generates a json object the of team statistics for all players on the team, and the teams total statistics for each season the team has been in existence. A single season stat line for a team is retrieved by including the team ID and a season ID. The team’s single season stat line is returned in a json object. As noted above, be wary of team name changes when making requests for older data.

### Potential Discrepancies

As noted before, multiple stat lines can exist for a single player in the same season. Users may notice that a player that has played on more than one team during a single season has stats on each of those teams that do not match; furthermore, each of those individual lines do not match the individual player’s seasonal performance. This is because the player’s individual contribution to each team that they play for during the regular season is represented separately in our backend by different stat lines. Then when we construct the player’s individual page, we aggregate their statistics across all teams that they played on during the regular season and present the aggregated statistics instead of any of their individual performances on any team they were on.