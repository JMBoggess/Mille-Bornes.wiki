<sub>[Home](./)</sub>

- [Global methods](#global-methods) ("Helper Methods")
  - [card_matrix_build](#card_matrix_build) - Return [Card Matrix](Card-Matrix) list
  - [action_matrix_build](#action_matrix_build) - Return full action matrix relating to the [Action Space](Action-Space)
  - [safety_counter](#safety_counter) - Return the card value of the Safety that counters a specific hazard
  - [action_space](#action_space) - Return all available actions for the given game [State](State-Space)
- Class: [Card](#card)
  - Attributes: Card Type, Card Value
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

# Game


## state


### 
