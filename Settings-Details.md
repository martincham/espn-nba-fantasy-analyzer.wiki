| Setting         | Description                                                                                 |    Type    |
| --------------- | ------------------------------------------------------------------------------------------- |---------------------|
| SWID            | ESPN credential **Keep Private.** See link below.  In quotes.                    | In quotes |
| epsn_s2         | ESPN credential **Keep Private.** See link below. In quotes.                   |  In quotes |
| leagueID        | Identifies your fantasy league                                                              | Number |
| seasonID       |  Year. ex: 24-25 = 2025      | Number | 
| teamNumber      | Necessary for remaining value calculation. Find on ESPN League->Members               | Number|
| googleSheet     | Exact name of the Google Sheet you want to send data to                                                 |
| categories      | The list of stats your league uses. Defaults to normal 9 cats. |
| ignoredStats    | Stats to leave out (punt) from player rating, eg: if your team is not optimizing for REB or TO       |
| rosterPositions | Set to your non-Bench positions. Defaults to default settings.                                                                     |
| ignorePlayers   | Set to number of add/drops a week. Affects remaining value calculation.                                                            |
| maxPlayers      | Number of roster positions, will be deprecated soon.                                                            |

SWID and espn_s2 required for private leagues, ([finding SWID and espn_s2](https://github.com/cwendt94/espn-api/discussions/150)), league_id is required for all leagues. Your team number is required to calculate remaining value.

"categories" does not yet support percentage based stats like FG%. Stats like TO and GP can behave weirdly too, so they should be in "ignoredStats".