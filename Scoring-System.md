# What is this?
This game consists of correctly answering a set of questions and in the shortest possible time. 

In order to assess the performance of the players, there has been created a method to score their participation fairly and appropriately.

# How does it work?
When a question is shown, a counter starts to run until it reaches 0. In this time, the player is able to press an answer.

* If no answer is pressed or the answer pressed is incorrect, the score that the player will get for that question will be 0 points.
* If the answer pressed is correct, the player will get 500 points in addition to a bonus for the time taken to answer. This bonus added is calculated as follows: `1000 - (miliseconds taken to answer / total question timeout seconds)`

Then, the entire formula to define the achieved points for a correct answer will be the next

`500 + 1000 - (miliseconds taken to answer / total question timeout seconds)`

where the minimum possible score is 500 points and the maximum is 1500 points.

As the questions go by, each player's score for each question is added to its individual record.

# Who wins?

When all the questions are over, the final classification will be arranged based on the total points achieved by each player. 

Therefore, the one with the most points will be the winner of the game.