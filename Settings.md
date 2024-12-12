<markdown-accessiblity-table data-catalyst="" style="box-sizing: border-box; display: block; color: rgb(240, 246, 252); font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Setting | Description
-- | --
SWID | ESPN credential Keep Private
epsn_s2 | ESPN credential Keep Private
leagueID | Identifies your fantasy league
teamNumber | Identifies your team in the league. Necessary for remaining value calculation
googleSheet | name of the GSheet you want to send data to
categories | The list of stats you want to rate players on and have individually rated on category pages
ignoredStats | Stats to leave out of player rating, eg: if your team is not optimizing for REB or TO
rosterPositions | Not yet implemented.
ignorePlayers | Used in remaining valuation. WIP
maxPlayers | Used in remaining valuation. WIP

</markdown-accessiblity-table><p dir="auto" style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); color: rgb(240, 246, 252); font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">SWID and espn_s2 required for private leagues, (<a href="https://github.com/cwendt94/espn-api/discussions/150" data-hovercard-type="discussion" data-hovercard-url="/cwendt94/espn-api/discussions/150/hovercard" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; text-underline-offset: 0.2rem;">finding SWID and espn_s2</a>), league_id is required for all leagues. Your team number is required to calculate remaining value.</p><br class="Apple-interchange-newline">Setting	Description
SWID	ESPN credential Keep Private
epsn_s2	ESPN credential Keep Private
leagueID	Identifies your fantasy league
teamNumber	Identifies your team in the league. Necessary for remaining value calculation
googleSheet	name of the GSheet you want to send data to
categories	The list of stats you want to rate players on and have individually rated on category pages
ignoredStats	Stats to leave out of player rating, eg: if your team is not optimizing for REB or TO
rosterPositions	Not yet implemented.
ignorePlayers	Used in remaining valuation. WIP
maxPlayers	Used in remaining valuation. WIP
SWID and espn_s2 required for private leagues, (https://github.com/cwendt94/espn-api/discussions/150), league_id is required for all leagues. Your team number is required to calculate remaining value.