##
problem definition

** For the chosen need statement, write the problem definition **

Design a missile launcher such that it should hit the target which is automated and the launching tank should travel in all land terrain where the length of the missile launching should be less than 30cm,breadth 19cm,height 25cm where the weight of launcher should not exceed 1500gm. Minimum range of the missile should be 7 feet, 5 missiles[ping pong balls] should be launched simultaneously and minimum of 10 ping pong balls it should carry. Working duration of missile launching tank should be a minimum of 3 hours once when fully charged and it should be a rechargeable battery where the overall cost of the missile launcher should not exceed Rs.4000/-.

##
use case diagram

 **Write Use case diagram to represent the above system.**
![Use case diagram](![screenshot 58](https://user-images.githubusercontent.com/42517941/46242185-2c1eab00-c3e3-11e8-8dda-2c05b6186008.png))



##
Functional Structure
###
|User Case|Sub Functions|
|---------|-------------|
|User Initiation| -> Receives power from the battery|
|               | -> Connects to the device|
|               | -> Reads instruction from the user|
|Movement of missile launcher tank| -> Receives instruction to move front,back,right,left|
|                            | -> Sends instructions to actuators|
|                            | -> Movement of the launching tanker|
|Launching of ping pong balls| -> Loading of ping pong balls|
|                            | -> Launching arm aims towards the target|
|                            | -> Launching of projectile|
|Reloading of ping pong balls| -> reloads the missile after hitting the target|
|                            | -> Waits for instruction from the user|

 ##
Inputs,outputs of the system and black box representation
###
|Inputs|Outputs|
|------|------|
| Electrical energy|Mechanical energy|
|Ping pong ball as missile|Ping pong ball,Sound|
|Instructions|Movement of the launcher tank and arm|

![BLACK BOX](![screenshot 50](https://user-images.githubusercontent.com/42517941/46162614-70f0f780-c2a6-11e8-88ae-5d8b88531302.png))

##
glass box representation

 **Write the glass box representation of the above system**
![Glass box](![screenshot 59](https://user-images.githubusercontent.com/42517941/46242232-afd89780-c3e3-11e8-9e33-0a6eb8018440.png))
##
morphological chart

 **Complete the morphological chart by exploring the other alternative means of achieving the subfunctions. (You are allowed to use internet to explore means)**
![MORPHOLOGICAL CHART](![screenshot 41](https://user-images.githubusercontent.com/42517941/46126498-22623f80-c24b-11e8-8c17-540808847234.png))
Task 2.7: **In the above table draw the selection path showing the concepts Draw the four conceptual models below.**

![vivekmissile](https://user-images.githubusercontent.com/42599289/46434006-fa556d80-c76f-11e8-87c1-01615d4e4960.jpg)
**Concept 1**


![trf5jw8h8leacturlxud305b](https://user-images.githubusercontent.com/42599289/46432051-e9eec400-c76a-11e8-9457-1cd343f08b2d.jpg)
**Concept 2**


![yckfv4tc7hw5ttrshd1kfm2b](https://user-images.githubusercontent.com/42599289/46432175-36d29a80-c76b-11e8-8747-726078a4cf05.jpg)
**Concept 3**

![20180923_083036 1](https://user-images.githubusercontent.com/42599289/45923829-3423aa00-bf0e-11e8-864f-6b9073dc69e4.jpg)
## mechanism
<img src="https://user-images.githubusercontent.com/42599289/45924001-5e776680-bf12-11e8-9d4f-fcdf9232c1a5.jpg" width="500" height="500"/> 
<img src="https://user-images.githubusercontent.com/42599289/45924087-528ca400-bf14-11e8-86d0-bf945eebe794.jpg" width="500" height="500"/> 


**Concept 4**
![MISSILE TANKER](![img_20180925_135928](https://user-images.githubusercontent.com/42517941/46058869-60436300-c17a-11e8-86de-a0c3d4c768c2.jpg))

##
Assign the weightage for the standard objective
###
|objectives|weightage|
|----------|-------|
|Safety|6|
|Ease of use|7|
|Portability|8|
|Use of standard parts|6|
|Cost|7|

##  
PUGH CHART
###
|objectives|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|-------------|-------------|-------------|-------------|
|Safety|datum|0|  +| + |
|ease of use|datum|-|--| +|
|Portability| datum |+| - | - |
|use of Standard parts| datum| -- |++  | + |
|cost|datum|+ | -|+|
|+Score|0 | 15 | 18| 19 |
|-Score| 0 | 19 |29  | -8 |
|Total| 0 | -4 |-11  | 11 |
##
The best concept selected is -- Concept 4

##
**Justification**
###
|design idea no.|objective|score given| justification|
|----------------|--------|-----------|--------------|
|1| safety|0 |datum | |
|    |ease of use|0 |datum | |
|   |portability|0 |datum | |
|    |use of standard parts|0 |datum | |
|    |cost|0 |datum | |
|2|safety| 0| As both the missile launcher launches the ping pong ball with same speed. | |
|    |ease of use|-7 | it is difficult to control as the wheels along side may stop| |
|    |portability|8 | it can be easily moved | |
|   |use of standard parts| -12|the maintance is such a way that the parts cannot be replaced. | |
|   |cost|7 | the parts are easily available at less cost  | |
|3| safety| 6| this is better than the second one, as there is noting that can stop the ping pong balls from getting launched | |
|    |ease of use|-14 | it is more difficult to maintain the control system is too complicated. | |
|   |portability| -8| it can be moved but a bit difficult as there is no wheels.| |
|    |use of standard parts|12 | all the parts can be replaced easily. | |
|    |cost|-7 | the things required are much so it may cost more than the budget | |
|4|safety|0 |As both the missile launcher launches the ping pong ball with same speed. | |
|    |ease of use|7 |it is easy to use and control | |
|    |portability|-8 | | |
|   |use of standard parts|6 | | |
|   |cost|7 | | |
