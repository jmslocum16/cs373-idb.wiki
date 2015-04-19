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