<sub>[Home](./)</sub>

- [Global methods](#global-methods) ("Helper Methods")
  - [card_matrix_build](#card_matrix_build) - Return [Card Matrix](Card-Matrix) list
  - [action_matrix_build](#action_matrix_build) - Return full action matrix relating to the [Action Space](Action-Space)
  - [safety_counter](#safety_counter) - Return the card value of the Safety that counters a specific hazard
  - [action_space](#action_space) - Return all available actions for the given game [State](State-Space)
- Class: [Card](#card)
  - Attributes: Card Type, Card Value
- Class: [Deck](#deck)
  - Attribute: [cards](#cards) - cards not yet played
  - Attribute: [cards_discard](#cards_discard) - played cards that have been discarded
  - Method: [build](#build) - build the deck of cards (called by Game.__init__)
  - Method: [draw](#draw) - return a card from the deck
- Class: [Game](#game)
  - Method: [state](#state)

# Global Methods

## card_matrix_build

`card_matrix_build()`

Return unique cards in deck: [Card Matrix](Card-Matrix)

**Return**
- Return type: list
  - 2 Dimensions: 19 rows, 2 columns
  - [ [ Card type, Card value ] ]

Example return:<br />
`[['Distance', 25], ['Distance', 50],...]`

## action_matrix_build
`action_matrix_build(card_matrix)`

Return full matrix of possible game Actions (see [Action Space](Action-Space))

**Arguments**<br />
card_matrix (list) - list of unique cards (see [card_matrix_build](#card_matrix_build))

**Return**
- Return type: list
  - 2 Dimensions: 97 rows, 3 columns
  - [ [Discard/Team, Action Type, Action Value] ]

Example<br />
`[[-1, 'Distance', 25], [-1, 'Distance', 50],... [2, 'Extension', 'No'] ]`

## safety_counter
`safety_counter(hazard_value)`

Return the Safety card value (e.g. "Extra Tank") for a given Hazard card value (e.g. "Out of Gas")

**Arguments**<br />
hazard_value (str) - Card value of hazard

**Return**
- Return type: str

## action_space
`action_space(state, card_matrix, action_matrix)`

Return available action indices for a given game play state

**Arguments**<br />
state (list) - Current game play state (see [Game.State()](#state); [State Space](State-Space))

card_matrix (list) - Unique cards (see [create_card_matrix](#create_card_matrix))

action_matrix (list) - All possible actions (see [create_action_matrix](#create_action_matrix))

# Card
Represents a game card

## Attributes
card_type (str) - type of card: Distance, Hazard, Remedy, Safety

card_value (str|int) - card value
- int - Distance cards (25, 50, 75, 100, 200)
- str - All other types of cards (e.g. Speed Limit, Roll, etc.)

# Deck
Represents the cards in the game deck. 

## cards
- Attribute type: list
  - List of Card objects: [Card]

Represents the cards in the deck that have not been played. This is the "face-down" deck of cards from which players draw cards.

## cards_discard
- Attribute type: list
  - List of Card objects: [Card]

Represents cards players have discarded during game play. This is the "face-up" discard pile.

## build
`build(card_matrix, players_count)`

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

## draw
`draw()`

Return the last Card in the cards attribute (i.e. the "top" card from the draw pile)

**Return**
- Return type: Card



# Game


## state


### 
