| Setting         | Description                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------- |
| SWID            | ESPN credential **Keep Private**                                                            |
| epsn_s2         | ESPN credential **Keep Private**                                                            |
| leagueID        | Identifies your fantasy league                                                              |
| teamNumber      | Identifies your team in the league. Necessary for remaining value calculation               |
| googleSheet     | name of the GSheet you want to send data to                                                 |
| categories      | The list of stats you want to rate players on and have individually rated on category pages |
| ignoredStats    | Stats to leave out of player rating, eg: if your team is not optimizing for REB or TO       |
| rosterPositions | Not yet implemented.                                                                        |
| ignorePlayers   | Used in remaining valuation. WIP                                                            |
| maxPlayers      | Used in remaining valuation. WIP                                                            |

SWID and espn_s2 required for private leagues, ([finding SWID and espn_s2](https://github.com/cwendt94/espn-api/discussions/150)), league_id is required for all leagues. Your team number is required to calculate remaining value.

"categories" does not yet support percentage based stats like FG%. Stats like TO and GP can behave weirdly too, so they should be in "ignoredStats".