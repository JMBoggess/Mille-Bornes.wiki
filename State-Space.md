<sub>[Home](./)</sub>

State refers to the current state of the game at the time the player is given possible actions to take. I determined this space by playing games with my family and noting what information I needed in order to select a next action. There are additional variables that could and may be added as I use this as the starting point for Reinforcement Learning.

# State Structure
- All values are integers
- This structure serves as the input for machine learning

| Indices | Description | Possible values |
| --- | --- | --- |
| 0 | Number of players | 2, 3, 4, 6 |
| 1 | Game play status | 0: Normal game play<br />1: Coup Fourre Check (evaluation after a Hazard card has been played)2: Extension Check (determine if player wishes to call for an Extension)<br />3: Bonus Turn (extra turn after playing a Safety)|
| 2 | Extension team | -1: not in extension play<br />0-2: Index of team who called for an Extension |
| 3 | Current player team number index | 0-2 |
| 4 | Number of cards left in deck (i.e. face-down, unplayed cards) | 0-106 |
| 5-15 | Action (index) history taken by other players prior to current player's turn; Most recent action first | -1: n/a<br />#: action index |
| 16 | Team 1 (index 0) Speed Status | 0: No speed limit<br />1: Speed Limit |
| 17 | Team 1 (index 0) Battle Status | 0: Out of Gas<br />1: Flat Tire<br />2: Accident<br />3: Stop<br />4: Go |
| 18 | Team 1 (index 0) Distance Points | 0 - 1000 |
| 19 | Team 1 (index 0) Number of 200 Distance cards played | 0-2 |
| 20 | Team 1 (index 0) Extra Tank played | 0: No<br />1: Yes |
| 21 | Team 1 (index 0) Puncture Proof played | 0: No<br />1: Yes |
| 22 | Team 1 (index 0) Driving Ace played | 0: No<br />1: Yes |
| 23 | Team 1 (index 0) Right-of-Way played | 0: No<br />1: Yes |
| 24-31 | Team 2 (index 1) - same variables as Team 1 above | Same as above |
| 32-39 | Team 3 (index 2) - same variables as Team 1 above | Same as above and -1 for n/a |
| 40-46 | Cards (index value) in current player's hand | -1 for n/a |

# Related Code Methods and Attributes
- Method: Game.state()
- Attribute: Game.action_history