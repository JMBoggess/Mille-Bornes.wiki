<sub>[Home](./)</sub>

- [Global methods](#global-methods) ("Helper Methods")
  - [card_matrix_build](#card_matrix_build) - Return [Card Matrix](Card-Matrix) list
  - [action_matrix_build](#action_matrix_buildcard_matrix) - Return full action matrix relating to the [Action Space](Action-Space)
  - [safety_counter](#safety_counterhazard_value) - Return the card value of the Safety that counters a specific hazard
  - [action_space](#action_spacestate-card_matrix-action_matrix) - Return all available actions for the given game [State](State-Space)
- Class: [Card](#card)
  - Attributes: Card.type, Card.value
- Class: [Deck](#deck)
  - Attribute: [cards](#deckcards) - cards not yet played
  - Attribute: [cards_discard](#deckcards_discard) - played cards that have been discarded
  - Method: [build](#deckbuildcard_matrix-players_count) - build the deck of cards (called by Game.__init__)
  - Method: [draw](#deckdraw) - return a card from the deck
- Class: [Team](#team)
  - General attributes
    - [name](#teamname) - team name
  - Card list attributes
    - [safety_area](#teamsafety_area) - safety cards played (including coup fourre)
    - [speed_pile](#teamspeed_pile) - speed limit and end-of-limit hazard cards played
    - [battle_pile](#teambattle_pile) - hazards, remedies, and go cards
    - [distance_pile](#teamdistance_pile) - distance cards played
  - State related attributes
    - [safety_played](#teamsafety_played) - card value of any safeties played
    - [speed_status](#teamspeed_status) - team's speed status (No speed limit; Speed limit)
    - [battle_status](#teambattle_status) - team's battle status (hazards, go, etc.)
    - [distance_points](#teamdistance_points) - total distance traveled by the team
    - [distance_200](#teamdistance_200) - number of 200 Distance cards played
- Class: [Player](#player)
  - Attributes
    - [name](#playername) - Name of player
    - [team](#playerteam) - Team of player
    - [hand](#playerhand) - Cards in player's hand
  - Methods
    - [draw](#playerdrawdeck) - Draw a Card from the Deck
    - [find_card](#playerfind_cardcard_type-card_value) - Find a Card in player's Hand
    - [reward_last_action](#playerreward_last_actionaction_history) - Reward points from player's last action
- Class: [Game](#game)
  - Class Attributes
    - [card_matrix](#gamecard_matrix)
    - [action_matrix](#gameaction_matrix)
  - Attributes
    - [teams](#gameteams)
    - [players](#gameplayers)
    - [player_current](#gameplayer_current)
    - [play_status](#gameplay_status)
    - [coup_fourre_player](#gamecoup_fourre_player)
    - [coup_fourre_team](#gamecoup_fourre_team)
    - [coup_fourre_hazard](#gamecoup_fourre_hazard)
    - [deck](#gamedeck)
    - [player_actions](#gameplayer_actions)
    - [player_state](#gameplayer_state)
    - [action_history](#gameaction_history)
    - [extension_team](#gameextension_team)
  - Methods
    - [__init__](#game__init__player_names) - Initializes a new Game object
    - [start_turn](#gamestart_turn) - Begin the next player's turn
    - [play_action](#gameplay_actionaction_index) - Play a selected action for the current player
    - [final_team_points](#gamefinal_team_points) - Return final game points for each team
    - [state](#gamestate) - Return game state for the current player

# Global Methods

## `card_matrix_build()`
Return unique cards in deck: [Card Matrix](Card-Matrix)

**Return**
- Return type: list
  - 2 Dimensions: 19 rows, 2 columns
  - [ [ Card type, Card value ] ]

Example return:<br />
`[['Distance', 25], ['Distance', 50],...]`

## `action_matrix_build(card_matrix)`
Return full matrix of possible game Actions (see [Action Space](Action-Space))

**Arguments**<br />
card_matrix (list) - list of unique cards (see [card_matrix_build](#card_matrix_build))

**Return**
- Return type: list
  - 2 Dimensions: 97 rows, 3 columns
  - [ [Discard/Team, Action Type, Action Value] ]

Example<br />
`[[-1, 'Distance', 25], [-1, 'Distance', 50],... [2, 'Extension', 'No'] ]`

## `safety_counter(hazard_value)`
Return the Safety card value (e.g. "Extra Tank") for a given Hazard card value (e.g. "Out of Gas")

**Arguments**<br />
hazard_value (str) - Card value of hazard

**Return**
- Return type: str

## `action_space(state, card_matrix, action_matrix)`

Return available action indices for a given game play state

**Arguments**<br />
state (list) - Current game play state (see [Game.State()](#gamestate); [State Space](State-Space))

card_matrix (list) - Unique cards (see [create_card_matrix](#create_card_matrix))

action_matrix (list) - All possible actions (see [create_action_matrix](#create_action_matrixcard_matrix))

# Card
Represents a game card

## Attributes
`Card.type` (str) - type of card: Distance, Hazard, Remedy, Safety

`Card.value` (str|int) - card value
- int - Distance cards (25, 50, 75, 100, 200)
- str - All other types of cards (e.g. Speed Limit, Roll, etc.)

# Deck
Represents the cards in the game deck. 

## `Deck.cards`
- Attribute type: list
  - List of Card objects: [Card]

Represents the cards in the deck that have not been played. This is the "face-down" deck of cards from which players draw cards.

## `Deck.cards_discard`
- Attribute type: list
  - List of Card objects: [Card]

Represents cards players have discarded during game play. This is the "face-up" discard pile.

## `Deck.build(card_matrix, players_count)`
Initializes a Deck object with game cards. Cards are randomized (random.shuffle) after building the deck.
- Expected Card Counts:
  - 106 - full deck for 4 or 6 players
  - 101 - full deck for 2 or 3 players
    - One each Hazard card is removed from play
  - Start of game, after dealing 6 cards (done in Game.__init__ method):
    - 2 players - 89
    - 3 players - 83
    - 4 players - 82
    - 6 players - 70

**Attributes**
card_matrix (list) - Unique cards (see [create_card_matrix](#create_card_matrix))

players_count (int) - number of players; determines number of Hazard cards to include

## `Deck.draw()`
Return the last Card in the cards attribute (i.e. the "top" card from the draw pile)

**Return**
- Return type: Card

# Team
Represents a team of players. In 2-3 player game, each player is on a separate team.

Attribute notes:
- Card piles are updated according to Mille Bornes rules
  - For example, if a Coup Fourre is played, the Hazard card played is removed from the speed pile or battle pile
  - Card piles are maintained exactly as they would be in an actual "physical" card game
- State related attributes (safety_played, speed_status, etc.) always indicate the correct state of the game
  - For example, Battle Status at the beginning of the game is "Stop" as player's must play a Roll before playing any Distance cards
  - "Stop" in the Battle Status, therefore, is not synonymous with the Hazard Stop card

## `Team.name`
- Attribute type: str

Name of team (includes team number and player names in parentheses)

## `Team.safety_area`
- Attribute type: list
  - List of Card objects: [Card]

Safety cards played (including any coup fourre)

## `Team.speed_pile`
- Attribute type: list
  - List of Card objects: [Card]

Speed cards played: Speed Limit and End of Limit cards

## `Team.battle_pile`
- Attribute type: list
  - List of Card objects: [Card]

Hazards, remedies, and go cards

## `Team.distance_pile`
- Attribute type: list
  - List of Card objects: [Card]

Distance cards played

## `Team.safety_played`
- Attribute type: list
  - List of card value labels: [str]

Card value of any safeties played. (e.g. ['Right-of-Way'])

## `Team.speed_status`
- Attribute type: int

Team's speed status

| speed_status| Description |
| --- | --- |
| 0 | No speed limit |
| 1 | Speed Limit |

## `Team.battle_status`
- Attribute type: int

Team's battle status

| battle_status | Description |
| --- | --- |
| 0 | Out of Gas |
| 1 | Flat Tire |
| 2 | Accident |
| 3 | Stop |
| 4 | Go |

## `Team.distance_points`
- Attribute type: int

Total distance traveled by the team

## `Team.distance_200`
- Attribute type: int

Number of 200 Distance cards played (each team can play a maximum of 2)

# Player
Represents a game player

## `Player.name`
- Attribute type: str

Name of the Player (provided in Game.__init__)

## `Player.team`
- Attribute type: Team object

Team the player is on. I found it was more common to need to know the Team a player is on rather than what Players were on a Team. As a result, I chose this structure instead of having a list of Players associated with a Team object.

## `Player.hand`
- Attribute type: list
  - List of Card objects: [Card]

Cards in the player's hand. This can never exceed 7 (6 cards in hand + 1 drawn card on turn) and decreases to 0 once all cards in the deck have been drawn.

## `Player.draw(deck)`
Draw a card from the deck.

**Arguments**<br />
deck (Deck) - Deck object from which cards are drawn (see [Deck.cards](#deckcards)

**Return**
- Return type: Card or None (if no cards left in deck)

## `Player.find_card(card_type, card_value)`
Return a Card from the player's hand matching the type and value.

**Arguments**<br />
card_type (str) - type of card (Distance, Hazard, Remedy, Safety)

card_value (str|int) - value of card (int for Distance, str for all other types of cards)

**Return**
- Return type: Card
  - Card is removed from Player.hand

## `Player.reward_last_action(action_history)`
Reward points from player's last action. Reward points = points for player's actions + points for team members actions - points for opponent players actions (see [Rewards](Rewards))

**Arguments**<br />
action_history (list) - Game history (see [Game.action_history](#gameaction_history)

# Game
The primary class representing a game. Technically, this represents a single "hand" or "round" in which cards are shuffled, dealt, and game play continues until a team reaches 700/1000 points or the deck is exhausted. Mille Bornes is played over multiple rounds with the first team reaching or exceeding 5,000 points marking true game end. Theoretically, a separate Game class could be instantiated repeatedly for a full Mille Bornes game.

## `Game.card_matrix`
- Attribute type: list

Attribute representing the matrix of unique cards (see [create_card_matrix](#create_card_matrix))

## `Game.action_matrix`
- Attribute type: list

Represents all actions that can be taken in the game (see [create_action_matrix](#create_action_matrixcard_matrix))

## `Game.teams`
- Attribute type: list
  - List of Team objects: [Team]

Collection of Teams for the game

## `Game.players`
- Attribute type: list
  - List of Player objects: [Player]

Collection of Players for the game

## `Game.player_current`
- Attribute type: Player

Current game Player. This is essentially a pointer to a Player object also found in the Game.players attribute and is updated at the start of each player's turn ("Step")

## `Game.play_status`
- Attribute type: int

The current status of the game

| play_status | Description |
| --- | --- |
| 0 | Normal game play (play advances to each player and offers options from the player's hand) |
| 1 | Coup Fourre Check (hazard has been played, provide team players opportunity to call Coup Fourre) |
| 2 | Extension Check (Current player reached 700, next action to determine if they wish to call for an Extension) |
| 3 | Safety Bonus Turn (Current player played a Safety, next action to provide an additional bonus turn) |
| 4 | Game Over ("done") |

## `Game.coup_fourre_player`
- Attribute type: Player

If [Game.play_status](#gameplay_status) == 1 (Coup Fourre Check), Player who played the Hazard card

## `Game.coup_fourre_team`
- Attribute type: Team

If [Game.play_status](#gameplay_status) == 1 (Coup Fourre Check), Team who had Hazard played against (provide Team Players with opportunity to call Coup Fourre)

## `Game.coup_fourre_hazard`
- Attribute type: str

If [Game.play_status](#gameplay_status) == 1 (Coup Fourre Check), Card value of the Hazard card played (e.g. Out of Gas, Spare Tire, etc.)

## `Game.deck`
- Attribute type: Deck

Instance of the [Deck](#deck) class for the game (represents the Deck of cards)

## `Game.player_actions`
- Attribute type: list
  - List of int: [int]

Possible actions the current player can take. Values are indices of the Action Matrix (see [Action Space](Action-Space))

## `Game.player_state`
- Attribute type: list
  - List of int: [int]

Current game State for the current player (see [State Space](State-Space)).

## `Game.action_history`
- Attribute type: list
  - Multi-dimensional: n actions - Rows; 4 columns

Record of actions taken by all players in the game.

List has the format: [ [Player, [int], int, int] ] - the 4 elements (columns) are: 
- Player - the Player who took the action
- State - the state of the game when the player selected the action
- Action Index - the action that was taken (as an index of the Action Matrix)
- Points - point value from the action (Distance card, Safety, Coup Fourre, playing all 4 safeties, etc.)

## `Game.extension_team`
- Attribute type: Team

If Extension has been called, the Team who called for the Extension (applies to 2, 3, or 6 player games)

## `Game.__init__(player_names)`
Initalizes a Game object and take the following actions:
- Creates Team and Player objects from the passed list of player names
  - Game order is assumed from the same order of names in the list passed in
  - Teams are created as follows:
    - 2 or 3 players - each player is on a separate team
    - 4 players - 2 teams (Players 1 and 3; Players 2 and 4)
    - 6 players - 3 teams (Players 1 and 4; Players 2 and 5; Players 3 and 6)
- Deal initial cards
  - 6 cards to each player
  - Dealt in normal fashion (1 card to each player in a loop)
- Call [Game.start_turn()](#gamestart_turn) to setup the first player's turn

**Arguments**<br />
player_names (list) - A string list of player names: [str]

## `Game.start_turn()`
Set's up Game attributes for the next player. There is no need to call this method during game play as it is referenced internally as needed to setup the Game for the next player.

## `Game.play_action(action_index)`
Completes the indicated action for the current player and then calls [Game.start_turn()](#gamestart_turn) to advance to the next player.

This is the primary method to be called during game play. In Reinforcement Learning, this is the "Step" method.

**Arguments**<br />
action_index (int) - the index of the Action to take (see [Action Space](Action-Space))

## `Game.final_team_points()`
Return the final points for each team.

**Return**
- Return type: list
  - List of int: [int]
  - Index order is same as [Game.teams](#gameteams) (e.g. 0 = Team 1's points, 1 = Team 2's points, etc.)

## `Game.state()`
Return the game State for the current player. 

**Return**
- Return type: list
  - See [State Space](State-Space) for details of the returned list



