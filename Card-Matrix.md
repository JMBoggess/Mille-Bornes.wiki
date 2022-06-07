<sub>[Home](./)</sub>

# Mille Bornes Cards
There are 19 unique types of cards in the Mille Bornes deck. These unique cards are represented as a "Card Matrix" throughout code. There are 106 cards in the deck for 4 or 6 player games and 101 cards in for 2 or 3 player games (one each of the Hazard cards are removed).

In a similar manner as the [Action Matrix/Space](Action-Space), the index of these unique cards is used to represent the card in code and Reinforcement Learning.

## Card Types
| Card Type | Description |
| --- | --- |
| Distance | Represent point values for how far a team has traveled. These can only be played on the player's team |
| Hazard | Prevents a team for using Distance cards. These can only be played on opponent teams |
| Remedy | Fixes a hazard - can only be played on the player's team |
| Safety | Fixes hazards and prevents future hazards - can only be played on the player's team |

### Card Relationship
The Hazard, Remedy, and Safety cards have a direct relationship.

| Hazard | Remedy | Safety |
| --- | --- | --- |
| Out of Gas | Gasoline | Extra Tank |
| Flat Tire | Spare Tire | Puncture-Proof |
| Accident | Repairs | Driving Ace |
| Speed Limit<br />Stop | End of Limit<br />Go | Right-of-Way |

## Card Matrix

| Index | Card Type | Card Value | 
| --- | --- | --- |
| 0 | Distance | 25 |
| 1 | Distance | 50 |
| 2 | Distance | 75 |
| 3 | Distance | 100 |
| 4 | Distance | 200 |
| 5 | Remedy | Gasoline |
| 6 | Remedy | Spare Tire |
| 7 | Remedy | Repairs |
| 8 | Remedy | End of Limit |
| 9 | Remedy | Roll |
| 10 | Safety | Extra Tank |
| 11 | Safety | Puncture-Proof |
| 12 | Safety | Driving Ace |
| 13 | Safety | Right-of-Way |
| 14 | Hazard | Out of Gas |
| 15 | Hazard | Flat Tire |
| 16 | Hazard | Accident |
| 17 | Hazard | Speed Limit |
| 18 | Hazard | Stop |
