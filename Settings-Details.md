| Setting         | Description                                                                                 |    Type    |
| --------------- | ------------------------------------------------------------------------------------------- |---------------------|
| SWID            | ESPN credential **Keep Private.** See link below.                     | String |
| epsn_s2         | ESPN credential **Keep Private.** See link below.                  |  String |
| leagueID        | Identifies your fantasy league                                                              | Number |
| seasonID       |  Year. ex: 24-25 = 2025      | Number | 
| teamNumber      | Necessary for remaining value calculation. Find on ESPN League->Members               | Number |
| googleSheet     | Exact name of the Google Sheet you want to send data to                                                 | String |
| categories      | The list of stats your league uses. Defaults to normal 9 cats. | String List
| ignoredStats    | Stats to leave out (punt) from player rating, eg: if your team is not optimizing for REB or TO       | String List |
| rosterPositions | Set to your team positions (not including Bench). Defaults to default settings.                                                                     | String List |
| ignorePlayers   | Set to number of add/drops a week. Affects remaining value calculation.                                                            | Number |
| dailyPlayers      | Number of roster slots, will be deprecated soon.                                                            | Number |

SWID and espn_s2 required for private leagues, ([finding SWID and espn_s2](https://github.com/cwendt94/espn-api/discussions/150)), league_id is required for all leagues. Your team number is required to calculate remaining value.

## Categories

You must use the category-code from League->Settings page. _("FG%", "TO", etc.)_

<img width="194" alt="Screenshot 2024-12-19 at 2 22 53 PM" src="https://github.com/user-attachments/assets/7ccb5012-ef11-4a30-ae85-d964189241fd" />

