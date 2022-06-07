<sub>[Home](./)</sub>

Rewards refers to points associated with a player's selected action. Rewards are used in Reinforcement Learning to indicate to the machine which actions are more favorable. As an initial model, I used the points awarded players during normal game play as the foundation for rewards. The formula for Rewards associated with a single action is:

`State-Action Rewards = Player's points + other team player's points - opponent player's points`

I wanted to capture not only the points a player is awarded after playing a single card, but also other points awarded after the player has played and before their next turn. In Mille Bornes, players are often confronted with the option to either help their own team (e.g. playing Distance or Remedy cards) versus hindering an opponent (e.g. playing a Hazard). Choosing one often means foregoing the benefit of the other.

For example, take two scenarios for a single round of play:

**Scenario 1: Helping One's Own Team**

| Player | Action Taken | Point Value |
| --- | --- | --- | 
| Bob | Play Distance 25 card | 25 |
| Larry | Play Distance 50 card | 50 |

In this scenario, Bob decided to pay a Distance card to advance his team forward 25 points. Larry, however, was also able to play a distance card and advanced his team 50 points. Bob's Reward = 25 - 50 = -25 points.

**Scenario 2: Hindering an Opponent**

| Player | Action Taken | Point Value |
| --- | --- | --- | 
| Bob | Play Hazard: Out of Gas on Larry | 0 |
| Larry | Discards a Distance 50 card | 0 |

In this scenario, Bob did not earn any points for his team but he did hinder Larry from playing any Distance cards. Bob's Reward = 0 - 0 = 0.

This strategy question becomes more complicated when considering other aspects of game state. For example, in Scenario 1, if Larry only needed 50 more points to reach 1,000 points, then Larry completed the trip and would receive additional bonus points. In such a case, Bob may choose to play a hazard on Larry instead with the hope that Bob can play additional Distance cards on subsequent turns before Larry can repair the hazard.

There are likely many ways one could model Rewards for Mille Bornes. As I begin working with this environment, I may add additional methods of computing rewards from actions to try to identify the best way to train a Reinforcement Learning machine model.

# Point Values
Points are awarded in Mille Bornes as follows (see below the table for details).

| Action | Points |
| --- | --- |
| Distance cards | Up to 1,000 points |
| Safety cards | 100 points for each played<br />300 additional points if all 4 are played |
| Coup Fourre | 300 points for each |
| Trip Completed | 400 points |
| Delayed Action | 300 points |
| Safe Trip | 300 points |
| Extension | 200 points |
| Shut-Out | 500 points |

## Distance Cards ("Milestones") Played 
The card value for each Distance card played for a team are counted as points. The total possible points from this action are:
- 4 player game: 1,000
- 2, 3, or 6 player game:
  - 700 if an Extension is not called
  - 1,000 if Extension has been called

## Safety Cards Played
- 100 points are awarded for each safety card played
- An additional 300 points are awarded if the same team plays all four safety cards
- Total possible points from this action: 700

## Safety Played as a Coup Fourre
Coup Fourre means "counter thust" in French and is a fencing term. In game play, when a hazard is played on a team, if the team receiving the hazard holds in their player's hands the Safety card that overcomes the hazard, they may immediately call "Coup Fourre" and play the card.

- 300 points are awarded for each Coup Fourre
- Total possible points from this action: 1,200 (if all 4 safeties are played as a Coup Fourre)

## Trip Completed
- 4 player game - the team which reaches 1,000 Distance card points has a "Trip Completed"
- 2, 3, or 6 player games - the team which reaches 700 Distance card points (or 1,000 if an Extension has been called) has "Trip Completed"
- 400 points are awarded to the "Trip Completed" team

## Delayed Action
If a team completes the needed distance (see [Trip Completed](#Trip-Completed) above) after all cards have been drawn from the deck, the completed trip is a "Delayed Action"
- 300 points awarded for a Trip Completed after all cards have been drawn from the deck

## Safe Trip
If a team completes the needed distance (see [Trip Completed](#Trip-Completed) above) without playing any Distance: 200 cards, the completed trip is a "Safe Trip"
- 300 points awarded for a Trip Completed with no Distance 200 cards played by the team

## Extension
In 2, 3, or 6 player games, the trip is defined as reaching 700 Distance card points. The first team to reach 700, may choose to call for an "Extension". If they call for an Extension, the trip is pushed out to 1,000 Distance card points.
- 200 points are given to the team reaching 1,000 Distance points
  - If the team reaching the 1,000 points is not the same team that called for the Extension, every opponent team receives 200 points

## Shut-Out
If a team completes the needed distance (see [Trip Completed](#Trip-Completed) above) before any opponent team can play any Distance card points, the completed trip is a "Shut-Out"
- 500 points awarded for a Trip Completed with opponent teams having 0 Distance points played

