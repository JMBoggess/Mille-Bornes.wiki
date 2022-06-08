<sub>[Home](./)</sub>

File: 

This was my first attempt at building a Deep Q Network for this game. I based the code largely on what I found in the Hanes-on Machine Learning book (see [References section on the Home wiki page](./#References)). While I don't believe I was successful in building a machine learning agent, this helped me to learn the basics and gain a better understanding of what each component is doing.

# Player Policies
My approach to training a model was to imagine the model I am trying to train as one of many players in the game. There are two policies:
- policy_dqn - this is the policy my model will use
- policy_program - this is a simple programmatic policy the other players will use
  - This policy also creates a simple benchmark from which the DQN can be evaluated against

# Training
I chose to train the model after each game (episode). This was more for simplicity and I believe is one of the main causes why I do not believe I was successful. My selection of hyperparameters was also somewhat arbitrary as I do not yet fully understand best methods for selecting these values. For example, the number of neurons in each of the hidden layers is 32 which is simply the same number as the example in the book.

# Testing and Results
I tested this code using a 3-player game. Yes, my player names are VeggieTales characters. Bob and Jr used the programmatic policy to serve as a control while Larry was selected to represent the DQN. I had them play 500 games training the DQN after each game (episode). After running the games, I cleared the output from the "#testing" cell to condense space in the notebook.

I chose to consider the following variables for each game:
- Winning team's final points
- Winning team index number (e.g. 0 = Team 1 (Bob))
- Total rewards for each player

Based on these, it appears Larry didn't learn how to beat Bob and Jr. Graphing game rewards shows a seemingly random pattern.

## Next Steps
While I don't believe I have created a machine learning agent, I have been successful at learning the basics about each component (environment, agent, state, action, rewards) and their interaction. I intend to take the following next steps:
- Taking a step back and doing some more learning about Deep Neural Networks in general
- Exploring some various Deep Q Learning variants like Fixed Q-Value Targets and Double DQN (as presented in Geron's book)
- Pulling apart this example to try to gain a better understanding as to what is going on


