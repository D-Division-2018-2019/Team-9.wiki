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


### 1.Squeezing or Rubbing the polish

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Switch on and keep the shoe|Starts within 'x' seconds|
|2.||Detects the shoe with IR sensor|
|3.||Squeezes or Rubs polish|
|4.||After shoe removed it stops|


### 2.Brushing the shoe

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Keeping the shoe|Sensing those shoe with IR sensor|
|2.||Brushing the shoes with rectangular brush|
|3.||After shoe is removed it automatically stops|


## GLASS BOX REPRESENTATION IN TERMS OF FUNCTIONS AND USER ACTIONS

![Screenshot (218)](https://user-images.githubusercontent.com/42506611/60239323-dec85f00-98ca-11e9-8fae-134c4d271ada.png)


## MORPHOLOGICAL CHART FOR ACHIEVING THE FUNCTIONS
|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
|Squeezing the polish|Polish powder rubbed with a brush |Gripper with servo motor|Fluid dispenser|An pick and place mechanism to rub the polish|
|Brushing of shoe|Five or Four DC motor clamped with four shoe brushes|Circular or rectangular brush fixed with DC motor|Using High rpm DC with  circular or rectangular brush on it|An DC motor and stepper motor to guide the brush everywhere|

## FEASIBLE SOLUTIONS

### Design Idea-1

![Document 4_3 (2)](https://user-images.githubusercontent.com/42506611/60071647-84979480-9738-11e9-9754-b49b50707432.jpg)

* A 12 volt 60 rpm DC motor to rotate four brushes and brush the shoe.


### Design Idea-2

![Document 4_2 (2)](https://user-images.githubusercontent.com/42506611/60071640-7f3a4a00-9738-11e9-8c80-6f93d0661d63.jpg)

* A gripper with servo motor to squeeze polish.
* A circular or rectangular DC motor clamped with a Dc motor to rotate it.

### Design Idea-3

![Document 4_4 (2)](https://user-images.githubusercontent.com/42506611/60071664-911bed00-9738-11e9-9b50-cd3165367c03.jpg)

* A fluid dispenser to squeeze the polish.
* A high rpm DC motor with two circular brush in it.


### Design Idea-4

![Document 4_5 (2)](https://user-images.githubusercontent.com/42506611/60071674-9bd68200-9738-11e9-8258-c6afb5ef3e07.jpg)

* An pick and place mechanism to rub the polish.
* An DC motor and stepper motor is required to rub the brush.




