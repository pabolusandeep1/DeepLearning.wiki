## 1. 
Program a new simple version game for CartPole without considering DQN

### code: 

import gym

env = gym.make('CartPole-v0')

for i_episode in range(20):

    observation = env.reset()

    for t in range(100):

        env.render()

        print(observation)

        action = env.action_space.sample()

        observation, reward, done, info = env.step(action)

        if done:

            print("Episode finished after {} timesteps".format(t+1))

            break

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/7.1.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/7.2.JPG)




## 2. 
Try the same code with another game like MountainCar-v0(how the scores change? You should be able to analysis the score)

### Code:

import gym

env = gym.make('MountainCar-v0')

for i_episode in range(20):

    observation = env.reset()

    for t in range(100):

        env.render()

        print(observation)

        action = env.action_space.sample()

        observation, reward, done, info = env.step(action)

        if done:

            print("Episode finished after {} timesteps".format(t+1))

            break


![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/7.3.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/7.4.JPG)