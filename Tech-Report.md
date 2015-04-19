# NBA Statistics Technical Report
## Introduction
### Problem
The National Basketball Association has hundreds of players and hundreds of basketball games each year. It has recorded interesting stats on them for almost the entirety of its existence.  

Until recently, these statistics were unavailable to the general public. In recent years, the NBA created a complicated, undocumented REST API to access different types of statistics they have recorded in their vast databases. They also created a website to display this information, but it is mostly a leaderboard-type website for the casual fan. It is very difficult to do any analysis or useful computation on their website. Furthermore, requests to the API are obfuscated by numerous extraneous parameters that are not clearly relevant to the request.

### Solution

We created our service, NBA Stats, to improve the use case of this data. We pulled data from their more complicated API, taking many different and undocumented query parameters, and we improved the accessibility of the data with a couple improvements. First, we simplified the data model to be per season, not per game. This drastically reduced both the information we needed to store, and the complexity of the information to process. Second, we simplified the API to three common categories: teams, players, and seasons.   We made a page on our website for each of these “pillars”, which displays statistics about each of them for a given season. We believe that this will make the data much more accessible to the average developer as it will save them a lot of time that would be otherwise spent figuring out which query parameters mean what, and when they are optional.

### Use Cases

One possible use case for our solution is for someone who is picking players for a fantasy basketball draft. Often, some statistics are provided to the participants, but in our experience, the initial draft picking usually has statistics for only the previous season, and any trading decisions made during the season are usually supported only by the current season’s statistics and standings. Hence, the overarching problem here is that a single point does not make a line. With our API, it is possible to draw from a much richer pool of information to provide yourself (and if you’re feeling particularly generous, others) with the data required to make a better decision. This could be done a number of ways. One could simply look back to see how an individual player performed in previous seasons, perhaps to determine if they have a history of poor performance, or if they are simply experiencing a brief lull. A more advanced user could grab data from multiple players and analyze how an entire draft team they are considering recruiting would have performed in the past; or they could be looking at shifting their entire roster mid-season and are looking to determine what really makes the best trades for their current roster (or, what are they giving up to their opponents). Still other users could integrate this data with a history of player injuries to further enrich their experience. It is very difficult to add additional relevant data and make a poorer decision as a result.  

Another use case would be as a sports analyst. A tech-savvy analyst could look at our API and see the ability to investigate trends in team behaviors. They could look into how team’s performances are affected by trades involving players with high numbers of assists. They could investigate trends like are modern NBA teams starting to increase their focus on defense, by looking at how things like defensive rebounds, steals and blocks are changing over the past twenty year. They can get a very general idea of the kind of offense a team plays by looking at their breakdown of field goal, three, and free throw attempts and conversions, or they could investigate how different coaching styles change these kinds of statistics.  

Yet another use could be as an introduction to some of the features and principles of basketball. It is simple to get a list of players, and find ones that are comparatively well known, to make the learning more accessible. This could lead into a dialogue of how teams are affected by “star players,” and what kinds of statistics a star has compared to the average professional athlete; followed by a look into the careers of several “stars,” investigating how their performance changes as their career progresses and until they retire. The statistics data itself could be used as a learning to for introducing different concepts and how they affect a team’s performance, like the importance of defensive rebounds and steals as a metric for a team’s defensive capability, and why different numbers of three pointers are taken by different teams. All of this is easily facilitated by our API.

## Design

![UML Diagram](http://i57.tinypic.com/30u6cyo.jpg)

## Flask Models

Since the NBA keeps track of the same stats for both players and teams, we chose to store the stats as their own entity, and build everything else as an abstraction around these statistics. Each “stat line” has a number of basketball statistics, as well as the player id, team id, and season. We also have a separate Player, Team, and Season models so that we can join each of these with the stats table to produce the stats for a given player/team for a given season. Since the stat lines contain both a player and team id, we had to distinguish between a team’s stat line and a player’s stat line. To do so, we chose to make the playerid null in the team’s stat line. This makes sense because there is no specific player to associate the stat line to. But, it also made sense to not remove the team id for a player’s stat line, since this would prevent us from getting the roster for a team and doing any aggregate calculations on a team’s players.

One thing to be aware of when viewing a player’s statistics in a season is that players can change teams throughout the season. Our model is able to handle this in a convenient way. A player that changes teams during the season will simply have two stat lines in our database: one line for the team they were originally on at the start of the season, that includes their season statistics up until the trade took place; and a second line for the team that they were traded to, including their season statistics through the remainder of the season.

### Seasons

The Season model just contains the season_id, which is just the year of the start of the season. The main reason for having these seasons all in one table is to be able to quickly identify what seasons we have data for in the database. 

### Teams

The Team model contains the information on a given team, independent of the season. This consists of the team_id, which is a number generated by the nba for each team, the team name, and the three letter abbreviation for the team.

### Players

The player model holds the information for each player, independent of the team they played on or the season they played in. This information is the player id, which is a number generated by the nba for each player, and their name.

### Stats

The stats model is the key component of the NBA stats website and API. It contains a large number of statistics of the per-game average of the performance of an NBA player or team over the course of the season. 
All of the stats are:

* Wins (wins)
* Losses (losses)
* Win percentage (pct)
* Minutes played (min)
* Field goals made (fgm)
* Field goals attempted (fga)
* Three-point field goals made (fg3m)
* Three-point field goals attempted (fg3a)
* Three-point field goal percentage (fg3pct)
* Free throws made (ftm)
* Free throws attempted (fta)
* Free throw percentage (ftpct)
* Offensive rebounds (oreb)
* Defensive rebounds (dreb)
* Total rebounds (reb)
* Assists (ass)
* Turnovers (tov)
* Steals (stl)
* Blocks (blk)
* Blocks attempted (blka)
* Fouls (pf)
* Defensive fouls (pfd)
* Points (pts)
* Plus-minus (plusminus)

Most of the stats for a team are the sum of the stats for all of the players that played in that game. Thus, a couple of the fields, like minutes played, are mostly meaningless for a team, since the number of minutes played, barring overtime periods, is the same every game. Conversely, some of the stats for the player are just a function of the team’s, such as wins and losses. As such, it is important for the user to know what the stats are and how they contribute to a player's performance to understand some of the decisions we've made regarding the accumulation and presentation of the statistics.

### Stat errors

The NBA only began collecting these statistics in 1974. As a result, they (and by extension, we) only have statistics dating back to that year. Furthermore, when they initially began collecting these statistics, they collected only a subset of the numbers they are collecting today. For example, the NBA only has aggregated statistics on a team basis players and teams back until the 1996 season. Before then, there are individual player statistics, but as mentioned, they are a much smaller set of statistics than the modern set. As such, queries for older dates will generate data with many values that are not filled in, likely taking the form of “null”, “None” or zero values. The user should be prepared to handle these values for such older request dates.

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

## Flask Application

The Flask application has routes for players, seasons, and teams. The server also has routes for the about page, and the javascript we use to create the sortable tables in our statistics pages.

Our server dynamically generates the necessary pages for our splash, teams, seasons, and players. The team, season, player, and splash page all have templates in our templates directory. All of the template pages extend the base.html file that defines the header each page displays.

The team page endpoint dynamically determines how many decades the team's statistics span and builds an accordion pane for each respective decade. Each decade's accordion pane is then filled with the correct season and player statistics.

The player page endpoint returns a dynamic HTML page with the correct statistics for a given player in the database. The player template creates an accordion pane for each season returned by the database query for the given player ID. 

The season page endpoint returns a dynamically generated HTML page with the statistics for each team that played during that season. The teams are sortable by each statistical category.

The splash page endpoint returns a generated HTML for three sections (plus links to our about page and unit testing page). The seasons are displayed in reverse chronological order, the teams are sorted and displayed alphabetically, and the players are sorted alphabetically by last name and displayed depending on the active alphabet tab. Some letters are not present because there is currently no player in the NBA with a last name starting with that letter; however the splash page will still display correctly when such players are added.

## Test

We use SQL Alchemy’s automap feature, which reads from our database and automatically generates the models based on the tables and the relationships contained in the table descriptions. As such, there was not much in the way of models to test, so generally our tests try to verify that several test model instances inserted into the database can be retrieved, and in the resulting instances, we verify that several fields are accessible and contain the expected values.

Additionally, we created a separate test database which our tests operate on. This allowed us to copy over a subset of our 'production' database and be able to verify certain aspects work. For example, one issue we had was with getting player by id and season endpoint, as it was failing to get a specific season stat line and was instead just returning all of the seasons available. We feel it was better to simply duplicate a subset of the production data because the number of columns in the statline table made it infeasible to make testing objects for all the different endpoints that we wanted to test.

### Seasons

As the Season model is fairly simplistic (one field), we had one test verifying that we could insert a season into the database, and then recover that same season with the expected accessor using the original season ID.

### Teams

Similarly to Season, the Team model has only three fields. As such, there we test Teams just like Seasons. We add a testing object to the database, verify that we can retrieve the testing object by ID, and verify that the testing object has the fields we would expect given our database.

### Players

We test the player model in two different ways. Similarly to the Team and Season models, we verify that we can get a test Player object by ID from the database, and that the automatically generated models have the expected accessor methods with accurate expected test values. Then we also have a test to verify that we can select multiple players from the database by ID, and verify values in the same way as the other tests.

### StatLines

The StatLine model varies from the other models in that there are restrictions on values of the player_id reference, and the team_id reference. As we mentioned before, a StatLine for a player will have a player_id and a team_id along with a season, to indicate that the StatLine represents the referenced player’s contribution to the referenced team in the referenced season. However, team StatLines do not have players associated with them, and so the player_id is null in those lines. Our current database does not enforce that restriction, so we did not expect that the automatically generated StatLine model would enforce. We do the same kind of test as we did for the other Models, to verify that we can get two different test StatLines (player-specific and team-specific StatLines) from the database and verify that they have the expected statistic fields. Then we also verify that we can fetch a group of StatLines.

### API Endpoints

Our API endpoint tests generally include two types of tests. One tests against objects that we specifically added to the testing database on each test, to verify that our API works with specific and unique objects, where there are no objects that are even similar in the database. The other type of tests run primarily against the production data set copy in the test database to verify that even in the presence of a much larger amount of data (currently, three years worth of statistics for all teams and players), the results it produces are as expected; namely that we don't pull extra seasons when requesting team statistics, or similar cases.

### Helper Functions

We have several helper functions that we added for turning each of our Flask models into json-friendly dictionaries, as well as for aggregating player statistics into a single StatLine for the player pages. The tests for the dictionary functions are all straightforward, just verifying that all the keys that should be in each dictionary are present, and verifying that the values for some fields (such as player_id in team-specific StatLines) are set correctly. For our aggregation function, we verify that it is commutative (which is important because the order in which StatLines are presented may change as more data is added to the database), and that it works when there are both only one and multiple StatLines, which can both occur if a player is new, or if a team is new, or if a team's name and location change.

### Search

Since we have a separate function for each type of search, namely players, teams, and seasons, we wrote several similar tests for each of these. Since we had a test entity for each of these in our test database, searched for the full name of the test entity, and asserted that the results contained that entity and only that entity. Then we tested that searching for a string that is contained in none of the entity names should return zero results. Finally, we tested that searching for a substring of the name of a real entity returns the full entity in the results.

## Hosting 

The current iteration of the site is running on a Rackspace VM, running the apache2 web server and using the mod_wsgi module. The mod_wsgi module provides apache2 with an interface for hosting any Python application that implements WSGI (Web Server Gateway Interface), which is what Flask is built on (as well as the Jinja2 template engine). Some other options that could have been used for this project include Django, CherryPy, Pyramid, or even implementing the WSGI directly and pointing Apache to it. Flask was a better choice than many other options because it is very well documented, there are many examples and tutorials to follow for just about anything desirable, and the template engine comes built in which simplifies setup and configuration issues.
 
Here is the apache2 configuration we set up: 
 
    <VirtualHost *:80>
                ServerName nbadb.ddns.net
                ServerAdmin admin@mywebsite.com
                WSGIScriptAlias / /home/project/cs373-idb/serve.wsgi
                <Directory /home/project/cs373-idb/>
                        Order allow,deny
                        Allow from all
                        Require all granted
                </Directory>
                Alias /static /home/project/cs373-idb/static_html
                <Directory /home/project/cs373-idb/static/>
                        Order allow,deny
                        Allow from all
                        Require all granted
                </Directory>
                ErrorLog ${APACHE_LOG_DIR}/error.log
                LogLevel warn
                CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

The 'Require all granted' argument was added in after we experienced permission problems when trying to access the site. It turns out, in the newest version of apache2, the default argument is 'Require all denied', which denies all permission requests. This is done to prevent cases where a misconfigured site uses 'Allow from all', on the wrong directory, which would grant improper read access to files users are not supposed to see. 

Two fixes to this are to change the default value in apache2 configuration to 'Require all allow', or individually add 'Require all allow' to each directory entry in a site's configuration file. The latter is generally regarded as the safer option. 

The WSGIScriptAlias argument points to the WSGI script that gets run when apache2 gets a request for the site's root directory. The script does necessary initialization and then passes along our flask application's module to apache when is then run. 
 