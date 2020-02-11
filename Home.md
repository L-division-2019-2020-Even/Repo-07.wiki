Welcome to the Repo-07 wiki!
# 1. Problem definition

****Need statement****: A new shopping mall which opened in Hubballi is interested to have an innovative interactive robotic game in their gaming center. Though claw machine was mentioned by the client as an example, she is not very keen on that machine.

## 1.1 Question and answers
|Questions|Answers|Objective/Constraint/Function|
|---------|------|--|
|**1.** Who do you assume to be using this machine?|We expect a gaming machine which must be entertaining for all age groups|Objective|
|**2.** The Gaming machine should be fixed or portable?|It should be portable.| Objective|
|**3.** What is the maximum space available for the gaming machine|2X2 feet on the floor| Constrains|
|**4.** What should be the size of the bots?|about less than a feet| Constrains|
|**5.** What is your budget?|it must be around 4,000| Constrains|
|**6.** How shall the machine start?| it must start after inserting a token| Function|
|**7.** What all features must a basic version shall include?| It must have an indicator to tell if coin is inserted,and the user must be able to tell when the game begun and when it ended| Functions|
|**8.** what other features are expected|  it should have sensor to detect the coin  and it should have indicator to indicate the completion of game|functions 
|**9.** how many hurdles that your game should have?| it should be with minimum 4 to 5 hurdles| functions |
                                         
## 1.2 Basic survey and requirements
|Observations from survey| Requirements|
|-------------------------|-------------|
|cost|it should  be within 4000|
|materials to be used|materials must be light weight|
|no of operations| gaming machine should work for at least 8 to 10 hours|
|size|base should be 2X2 feet and height must be within 1 feet|
|weight of gaming machine| it should be light weight and easily portable|
## 1.3 Identifying client's objectives
|slno| objectives|
|----|-----------|
|01|gaming machine should be portable|
|02|it must be entertaining for all aging groups|
|03|It must cost less than 4000 rupees|
|04|It must be safe to use |
|05|It must be stable physically baring working and dead load|



## 1.4 Identify constraints
|slno|Constraints|
|----|-----------|
|01|size should be 2x2 and aprox height of a feet|
|02| cost should be less than or equal to 4000 rupees|
## Problem definition version 1.3
 design a gaming machine (arcade)which must be entertaining for all aging groups above 3 years old. the machine should be cost efficient and also energy efficient. 
the machine shall include some mechanical parts (features/operations)also.the machine should be portable.
 the machine shall be 2X2X1 feet dimensions . 
overall it should be costing less than or equal to 4000 rupees.and there shall be maximum 5 hurdles. there should be an indicator to indicate the completion of the game/course.and a timer to measure a time taken to complete course .and a separate display to maintain the new high score.. it should stand working for minimum 3 hours(display or exhibition purpose ).there should be a slot to put a token which they  will buy at the counter. special token with unique distinguishable grove such that no other coin can fit in. the game must start after 3 seconds from coin being accepted .. an indicator to indicate status (coin accepted /declined)
and also slot to return the coin if declined ....  

## 2. Conceptual Design and product Architecture.
## 2.1 Establishing functions
|sl no| Functions|
|-----|----------|
|1|Insert tokens|
|2|Accept Token|
|3|Detect Token|
|4|Store the Token|
|5|Pendulum management|
|6|Trap door|
|7|Rotating Blade|
|8|Elevating bridge|
|9|Elevating/Retracting spikes|
|10|Status indicators|
|11|Indicate game completion|

## 2.2 Function Tree
![](https://github.com/L-division-2019-2020-Even/Repo-07/blob/master/Screenshot%20(8).png)

## 2.3 Clustering Function.
![](https://github.com/L-division-2019-2020-Even/Repo-07/blob/master/Screenshot%20(11).png)

## 2.3.1 Sub system Identified .
 1. Creating the hurdles .
 2. Start the game.
 3. Play 
  4. End the Game.
## 2.4 Morphological Chart
![](https://github.com/L-division-2019-2020-Even/Repo-07/blob/master/Screenshot%20(64).png?raw=true)
## 2.5.1 Concept-1

![](https://github.com/L-division-2019-2020-Even/Repo-07/blob/master/concept-1%20new.jpeg?raw=true)
  
## 2.5.2 Concept-2
![](https://user-images.githubusercontent.com/60104914/73635971-ab348b00-468a-11ea-8e25-38d4fc99d867.png)


## 2.5.3 Concept-3
![image](https://user-images.githubusercontent.com/60104914/73635971-ab348b00-468a-11ea-8e25-38d4fc99d867.png)

## 2.5.4 concept-4
![](https://raw.githubusercontent.com/L-division-2019-2020-Even/Repo-07/master/Screenshot%20(7).png)

## 2.6 Concept Selection

### 2.6.1 Weightage to objective
|Sl.No|Objective|Weightage|
|-----|---------|---------|
|01|it must be entertaining for all aging groups|9
|02|It must be safe to use|8
|03| It must be stable physically baring working and dead load|7
|04| It must cost less than 4000 rupees|6
|05|Gaming machine should be portable|5
|06|easy to fabrication|4|

## 2.6.2 Pugh Chart
|Objective|Concept-1|Concept-2|Concept-3|Concept-4|
|---------|---------|---------|---------|---------|
|entertainment|-|datum|++|+|
|safety|+|datum|++|+|
|stability|+|datum|++|+|
|cost|-|datum|+|--|
|portability|0|0|0|0|
|fabrication|-|datum|++|+|
|+score|15|0|56|28|
|-score|19|0|0|12|
|Total|-4|0|56|16|



2.6.3 Justification


|concepts|objectives|score given|justification|
|--------|----------|-----------|-------------|
|concept 1|          |           |             |
|          |entertainment|-| not that tricky to entertain|
|           |safety|+|no sharp parts to damage|
|           | stability|+|less loose parts and rigid structure|
|           |  cost |-|parts are not easy to make (cost) |
|           | portability|0| all are equally portable|
|           | fabrication|-| not that easy to fabricate |
|concept 2|            |         |           |
|          |entertainment|datum||
|          |safety|datum||
|          |stability|datum||
|          |cost|datum||
|          |portability|0|all are equally portable|
|          |fabrication|datum||
|concept 3|          |||
|         |entertainment|++|Not easy to complete so tricky|
|         |safety|++|parts are not harmful to player|
|         |stability|++| much stable structure of obstacle|
|         |cost|+|Pats are easily available and manufacture easily|
|         |portability|0| all are equally portable|
|         |fabrication|++|Much easier to fabricate and assemble |
| concept 4|    |||
|          |entertainment|+|entertaining compared to rest|
|          |safety|+|all hurdles are safe to operate without harming|
|          |stability|-| some hurdles are not that physically stable to sustain existence independently|
|          |cost|0|same cost as concept-2|
|           |portability|0|All are equally portable|
||fabrication|+|simpler to assemble  |






































































2.6.4  Select Disign


![](https://github.com/L-division-2019-2020-Even/Repo-07/blob/master/IMG_20200211_131509.jpg)










