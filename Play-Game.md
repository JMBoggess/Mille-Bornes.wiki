<sub>[Home](./)</sub>

File: [play_game.py](https://github.com/JMBoggess/Mille-Bornes/blob/main/play_game.ipynb)

The purpose of this file was to test the game environment. I also knew I would want to at some point be able to play against any machine learning agents I am able to create.

# File structure

## Policies
At some point, I want to be able to play against any machine learning agents I am able to create. With that in mind, I created this section to begin defining the policies for any non-human player.

### Programmatic Policy
Method: policy_program

Before working on machine learning, I wanted a simple programmatic algorithm more sophisticated than random selection. This one uses simple conditional logic to select an option. My hope is to develop a machine learning agent that can perform better than this simple programmatic policy.

## Game Play
To play the game, there are two variables to set

players
- Names of the players, you can make up names for any non-human players
- Mille Bornes can be played by 2, 3, 4, or 6 players

policies
- The policy to use for each player
- The list index should match the desired player
- Policy options are (case sensitive)
  - human - Select if you wish to select what actions to take in the game
  - program - Use the programmatic policy for a non-human player

Setting all player policies to anything other than human will result in the computer playing a complete game with no intervention. Once the game is over, final points for each team is displayed.

# Findings
I talked my children into playing the game with me to test the code. After the first game, my son asked frequently to play more games. My hope is to someday create a machine learning agent he would be able to play against as well.

This code was beneficial in testing out various game scenarios and ensuring my environment accurately reflected the Mille Bornes rules. I believe I have worked out all scenarios and issues and feel the environment is robust.
