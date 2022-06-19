<sub>[Home](./)</sub>

# Deep Q Network - Second Attempt
For my next attempt, I wanted to try to:
- Learn how to save and load a trained model
- Implement a replay buffer to use in training
- Implement a target and base model to try to stabilize learning

## Saving and Loading a Trained Model
One of the common things I have seen is it can often take a lot of time and iterations (games or episodes) for reinforcement learning. I wanted to be able to do some training, save the model, and then re-start training at a later time. Since I am using only my personal laptop, I did not want to have my laptop running for hours and hours training the model all at once. Instead, I wanted to be able to let my computer train for awhile, stop and then come back to training at a later day/time.

[Save and Load Keras Models](https://www.tensorflow.org/guide/keras/save_and_serialize)

The above is the first documentation I found on TensorFlow for saving and loading models. I believe I only need to save and load the weights as I am not compiling or fitting the model in the code. However, not knowing much about this, I thought it would be best to save the whole model as is their recommendation for most cases.

[Save and Load Models](https://www.tensorflow.org/tutorials/keras/save_and_load)

I later found the above link and saw there is a section on "checkpoints". Checkpoints may be closer to the idea of what I was trying to accomplish. I may look into using this for future attempts.

## Replay Buffer
In my first attempt, I used all the experiences (steps) from a single game (episode) and trained after each game. For this attempt, I wanted to create a buffer (or collection) of experiences spanning all the games played in a tournament (multiple games/episodes). I still implemented training after each game/episode but training instead uses a sample of experiences.

The idea of using a random selection of experiences is to try to vary the experiences used during training. I am not certain how necessary this is for my implementation, however, I mainly wanted to explore the idea in code.

## Target and Base Models
From what I understand, one of the difficulties of reinforcement learning is the stability of the model. I suspect this is a large part of my problem as it feels like I am still using a lot of randomness in the training process. To try to develop some stability (and try some new techniques) I implemented a target model. The target model is used to calculate target Q values (from the next states). The base model is still updated after every game (episode) but the target model is only updated every 50 games.

# Results

I started out running the training program across 500 episodes (games) at a time. I then increased this to 1,000 games. Even after training for 25,000 games in total, it does not appear that my model is improving. The average number of games won is as follows.

| Policy | % of Games Won |
| --- | --- |
| Random | 4% |
| Programmatic | 87% |
| DQN | 8% |
| Ties | 1% |

Programmatic policy refers to a policy I wrote using simple programming conditional logic. For example, if the player can play a Distance point card, they should select from that first. As can be seen, this simple conditional logic easily outperforms a random selection and the DQN.

The DQN did perform better than random. To ensure this wasn't due to the use of epsilon when selecting between a random action (explore) and using the deep network (exploit), I wrote some additional code to play 500 additional games with the DQN player always using the model (exploit). Here as well, the DQN player won 42 (8%) of the 500 games.

# Next Steps
I realize that I do not know a lot about deep networks. I intentionally started with reinforcement learning knowing it was well beyond my level. I have learned a great deal. I will first take a step back and work through some more foundational machine learning techniques as well as exploring deep learning independent of reinforcement learning. With this project, I may also re-examine how I have modeled the state and the rewards to see if I can find any potential changes that may assist the deep network in learning the game.