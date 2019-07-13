# CONCEPT SELECTION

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

### IDENTIFIED AND PRIORTISED OBJECTIVES
1. Safety.
2. Stable.
3. Affordable.
4. Speed.

### WEIGHTAGE OF GIVEN OBJECTIVES

|Objectives|Weightage|
|----------|---------|
|Safety|9|
|Stable|7|
|Affordable|5|
|Speed|8|

### PUGH CHART

|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|-------------|-------------|-------------|-------------|
|Safety|++|Datum|+|-|
|Stable|-|Datum|--|---|
|Affordable|+|Datum|+|+|
|Speed|+|Datum|-|-|
|+ Score|31|0|14|5|
|- Score|-7|0|-22|-38|
|Total|24|0|-8|-33|

### JUSTIFICATIONS

|Design Idea Number|Objectives|Score given|Justification|
|------------------|----------|-----------|-------------|
|1.|Safety|18|The brushes can rub the polish|
||Stable|-7|It can be stable because high rpm DC motor is used|
||Affordable|5|It can assist other units|
||Speed|8|Speed is at the limiting speed since brushes are used|
||||||
|2.|Safety|0|Datum|
||Stable|0|Datum|
||Affordable|0|Datum|
||Speed|0|Datum|
||||||
|3.|Safety|9|A High rpm DC motor can held problem.|
||Stable|-14|It cannot be stable because fluid dispenser is used|
||Affordable|5|It can assist|
||Speed|-8|Since the machine is not in a 3 dimensional way so the speed is not so much|
|||||||
|4.|Safety|-9|A pick and place mechanism to rub the polish can held the problems|
||Stable|-21|It cannot be stable since stepper and DC motors are used|
||Affordable|5|It can assist other parts because it is a dimensional machine|
||Sped|-8|Since the machine is not in a 3 dimensional way so the speed is not so much|


## **The Best Concept selected is Design Idea 1**


# PRODUCT ARCHITECTURE

## CLUSTERING OF GLASS BOX

![Screenshot (218)](https://user-images.githubusercontent.com/42506611/60239323-dec85f00-98ca-11e9-8fae-134c4d271ada.png)

## IDENTIFYING THE SUB SYSTEMS
1. Squeezing or Rubbing the polish.
2. Brushing the shoe.


## INTERACTION BETWEEN THE SYSTEMS

### 1.SQUEEZING OR RUBBING THE POLISH

|UNIT|INTERACTION|BRUSHING THE SHOE|
|----|-----------|-------------------|
|Squeezing the polish|Material|Yes|
|Squeezing the polish|Data|No|
|Squeezing the polish|Energy|Yes|
|Squeezing the polish|Spatial|Yes|

* The material is shoe as it is used by both.
* The data is separate as the code is different.
* The energy is same as electricity.
* Both should have degree of freedom to work.

### 2. BRUSHING THE SHOE
|UNIT|INTERACTION|SQUEEZING OR RUBBING THE POLISH|
|----|-----------|------------------------|
|Squeezing the polish|Material|Yes|
|Squeezing the polish|Data|No|
|Squeezing the polish|Energy|Yes|
|Squeezing the polish|Spatial|Yes|


* The material is shoe as it is used by both.
* The data is separate as the code is different.
* The energy is same as electricity.
* Both should have degree of freedom to work.



