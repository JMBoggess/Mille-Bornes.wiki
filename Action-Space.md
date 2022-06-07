<sub>[Home](./)</sub>

Action refers to the game action a player is able to take on their turn. For example, the cards in the player's hand that can be played for their team or against another team. This page contains all possible actions throughout the game. However, not every Action is valid for all States. The Environment manages the logic for providing the valid actions given game State.

# Action Matrix Structure
The Action Matrix can be thought of as a lookup table translating a list index number to information about what the action means. The Action Matrix is represented as a list of 97 actions each with 3 columns of information (i.e. shape(97, 3) ). The columns are:
- Discard/Team
  - -1 = Discard, represents discarding a specific card held in the player's hand
  - 0-2 = the index of the team the action will be taken for/against (e.g. 0 for Distance 25 would indicate the action is to play 25 distance points on team 1 (index 0))
- Action Type - the card type or type of action to take
  - Distance, Hazard, Remedy, Safety - the type of card being played
  - Coup Fourre - action is playing a safety in response to a hazard
  - Extension - determine if play will enter Extension rules (for 2, 3, or 6 players)
- Action Value - the card value or specific action to take

# Action Matrix

| Index | Discard/Team | Action Type | Action Value |
| --- | --- | --- | --- |
| 0 | -1 (Discard) | Distance | 25 |
| 1 | -1 (Discard) | Distance | 50 | 
| 2 | -1 (Discard) | Distance | 75 |
| 3 | -1 (Discard) | Distance | 100 |
| 4 | -1 (Discard) | Distance | 200 |
| 5 | -1 (Discard) | Remedy | Gasoline |
| 6 | -1 (Discard) | Remedy | Spare Tire |
| 7 | -1 (Discard) | Remedy | Repairs |
| 8 | -1 (Discard) | Remedy | End of Limit |
| 9 | -1 (Discard) | Remedy | Roll |
| 10 | -1 (Discard) | Safety | Extra Tank |
| 11 | -1 (Discard) | Safety | Puncture-Proof |
| 12 | -1 (Discard) | Safety | Driving Ace |
| 13 | -1 (Discard) | Safety | Right-of-Way |
| 14 | -1 (Discard) | Hazard | Out of Gas |
| 15 | -1 (Discard) | Hazard | Flat Tire |
| 16 | -1 (Discard) | Hazard | Accident |
| 17 | -1 (Discard) | Hazard | Speed Limit |
| 18 | -1 (Discard) | Hazard | Stop |
| 19 | 0 (Team 1) | Distance | 25 |
| 20 | 0 (Team 1) | Distance | 50 | 
| 21 | 0 (Team 1) | Distance | 75 |
| 22 | 0 (Team 1) | Distance | 100 |
| 23 | 0 (Team 1) | Distance | 200 |
| 24 | 0 (Team 1) | Remedy | Gasoline |
| 25 | 0 (Team 1) | Remedy | Spare Tire |
| 26 | 0 (Team 1) | Remedy | Repairs |
| 27 | 0 (Team 1) | Remedy | End of Limit |
| 28 | 0 (Team 1) | Remedy | Roll |
| 29 | 0 (Team 1) | Safety | Extra Tank |
| 30 | 0 (Team 1) | Safety | Puncture-Proof |
| 31 | 0 (Team 1) | Safety | Driving Ace |
| 32 | 0 (Team 1) | Safety | Right-of-Way |
| 33 | 0 (Team 1) | Hazard | Out of Gas |
| 34 | 0 (Team 1) | Hazard | Flat Tire |
| 35 | 0 (Team 1) | Hazard | Accident |
| 36 | 0 (Team 1) | Hazard | Speed Limit |
| 37 | 0 (Team 1) | Hazard | Stop |
| 38 | 1 (Team 2) | Distance | 25 |
| 39 | 1 (Team 2) | Distance | 50 | 
| 40 | 1 (Team 2) | Distance | 75 |
| 41 | 1 (Team 2) | Distance | 100 |
| 42 | 1 (Team 2) | Distance | 200 |
| 43 | 1 (Team 2) | Remedy | Gasoline |
| 44 | 1 (Team 2) | Remedy | Spare Tire |
| 45 | 1 (Team 2) | Remedy | Repairs |
| 46 | 1 (Team 2) | Remedy | End of Limit |
| 47 | 1 (Team 2) | Remedy | Roll |
| 48 | 1 (Team 2) | Safety | Extra Tank |
| 49 | 1 (Team 2) | Safety | Puncture-Proof |
| 50 | 1 (Team 2) | Safety | Driving Ace |
| 51 | 1 (Team 2) | Safety | Right-of-Way |
| 52 | 1 (Team 2) | Hazard | Out of Gas |
| 53 | 1 (Team 2) | Hazard | Flat Tire |
| 54 | 1 (Team 2) | Hazard | Accident |
| 55 | 1 (Team 2) | Hazard | Speed Limit |
| 56 | 1 (Team 2) | Hazard | Stop |
| 57 | 2 (Team 3) | Distance | 25 |
| 58 | 2 (Team 3) | Distance | 50 | 
| 59 | 2 (Team 3) | Distance | 75 |
| 60 | 2 (Team 3) | Distance | 100 |
| 61 | 2 (Team 3) | Distance | 200 |
| 62 | 2 (Team 3) | Remedy | Gasoline |
| 63 | 2 (Team 3) | Remedy | Spare Tire |
| 64 | 2 (Team 3) | Remedy | Repairs |
| 65 | 2 (Team 3) | Remedy | End of Limit |
| 66 | 2 (Team 3) | Remedy | Roll |
| 67 | 2 (Team 3) | Safety | Extra Tank |
| 68 | 2 (Team 3) | Safety | Puncture-Proof |
| 69 | 2 (Team 3) | Safety | Driving Ace |
| 70 | 2 (Team 3) | Safety | Right-of-Way |
| 71 | 2 (Team 3) | Hazard | Out of Gas |
| 72 | 2 (Team 3) | Hazard | Flat Tire |
| 73 | 2 (Team 3) | Hazard | Accident |
| 74 | 2 (Team 3) | Hazard | Speed Limit |
| 75 | 2 (Team 3) | Hazard | Stop |
| 76 | 0 (Team 1) | Coup Fourre | Extra Tank |
| 77 | 0 (Team 1) | Coup Fourre | Puncture-Proof |
| 78 | 0 (Team 1) | Coup Fourre | Driving Ace |
| 79 | 0 (Team 1) | Coup Fourre | Right-of-Way |
| 80 | 0 (Team 1) | Coup Fourre | Do not play |
| 81 | 1 (Team 2) | Coup Fourre | Extra Tank |
| 82 | 1 (Team 2) | Coup Fourre | Puncture-Proof |
| 83 | 1 (Team 2) | Coup Fourre | Driving Ace |
| 84 | 1 (Team 2) | Coup Fourre | Right-of-Way |
| 85 | 1 (Team 2) | Coup Fourre | Do not play |
| 86 | 2 (Team 3) | Coup Fourre | Extra Tank |
| 87 | 2 (Team 3) | Coup Fourre | Puncture-Proof |
| 88 | 2 (Team 3) | Coup Fourre | Driving Ace |
| 89 | 2 (Team 3) | Coup Fourre | Right-of-Way |
| 90 | 2 (Team 3) | Coup Fourre | Do not play |
| 91 | 0 (Team 1) | Extension | Yes |
| 92 | 0 (Team 1) | Extension | No |
| 93 | 1 (Team 2) | Extension | Yes |
| 94 | 1 (Team 2) | Extension | No |
| 95 | 2 (Team 3) | Extension | Yes |
| 96 | 2 (Team 3) | Extension | No |
