# CONCEPTUAL DESIGN

###  PROBLEM DEFINITION
"Design an automatic shoe polishing machine which is safe, stable and affordable and of low cost and should be easily user interface. Further it should squeeze the polish and brush the shoe and should work with both external battery and electricity and should be fully automated”

###  USE CASE DIAGRAM 

![Screenshot (199)](https://user-images.githubusercontent.com/42506611/60002830-0d55f800-9687-11e9-9b54-bd1f1fbec656.png)



 ###  INPUTS AND OUTPUTS OF BLACK BOX MODEL
|SERIAL NUMBER|INPUTS|OUTPUTS|
|-------------|------|-------|
|1.|Power supply|Heat and actuate machine|
|2.|Shoes|Squeezing and polishing the shoes|
|3.|Programming by arduino|Automation|

 ### BLACK BOX
![Screenshot (201)](https://user-images.githubusercontent.com/42506611/60005290-d46c5200-968b-11e9-8c1e-18e755d9b19b.png)


 ### FUNCTIONS OF SYSTEM
1.	Automatic shoe polishing machine should squeeze polish when it is placed.
2.	It should brush the shoe after squeezing the polish.
3.	It should work with both external battery and electricity.
4.	It should be fully automated.


### ACTIONS PERFORMED BY USER ASSOCIATED WITH EACH USE CASE:


### 1.Squeezing the polish

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Switch on and keep the shoe|Starts within 'x' seconds|
|2.||Detects the shoe with IR sensor|
|3.||Squeezes polish|
|4.||After shoe removed it stops|


### 2.Brushing the shoe

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Keeping the shoe|Sensing those shoe with IR sensor|
|2.||Brushing the shoes with circular brush|
|3.||After shoe is removed it automatically stops|


## GLASS BOX REPRESENTATION IN TERMS OF FUNCTIONS AND USER ACTIONS

![Screenshot (203)](https://user-images.githubusercontent.com/42506611/60009521-a3901b00-9693-11e9-9e50-bb65da260b1c.png)


## MORPHOLOGICAL CHART FOR ACHIEVING THE FUNCTIONS
|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
|Squeezing the polish|Gripper with servo motor|12 Volt DC water pump|Fluid dispenser|An pick and place mechanism to rub the polish|
|Brushing of shoe|Circular brush fixed with DC motor|Four DC motor clamped with four shoe brushes|Using High rpm DC with two circular brush on it|An DC motor and stepper motor to guide the brush everywhere|

## FEASIBLE SOLUTIONS

### Design Idea-1
![document 3_2](https://user-images.githubusercontent.com/42506611/46155450-f1a6f800-c294-11e8-8f40-4dcbeaa33898.jpg)

* The gripper with servo motor helps to squeeze the polish.
* An circular brush fixed with high rpm DC motor to brush the shoe

### Design Idea-2
![cylindrical robot_3](https://user-images.githubusercontent.com/42506611/46239787-1e552f80-c3bb-11e8-8030-3263a46bb9ec.jpg)

* A 12 volt DC motor dispenser to squeeze the polish.
* A four DC motor clamped with circular brush to squeeze the shoe.


### Design Idea-3
![cylindrical robot_2](https://user-images.githubusercontent.com/42506611/46239785-185f4e80-c3bb-11e8-81dd-c201cbf283bc.jpg)

* 


### Design Idea-4
![delta_2](https://user-images.githubusercontent.com/42506611/46239788-22814d00-c3bb-11e8-91ee-41e042b2ad71.jpg)

* DELTA ROBOTIC ARM is used for picking the boxes.
* NEEDLE GRIPPER for gripping the boxes.
* COLOUR SENSOR used for colour sensing.
* CRT DISPLAY to display which voltage is suitable.
* ULTRAVIOLET SENSOR for object sensing.





