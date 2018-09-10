# CONCEPTUAL DESIGN

## PROBLEM DEFINITION
"Design a speed pick and place robot which is safe, stable and affordable and of low cost and should be easily transported.Further it should differentiate three colours and should lift the boxes and should work with both with both external battery and electricity and the robot should be fully automated".

## USE CASE DIAGRAM 

![screenshot 91](https://user-images.githubusercontent.com/42506611/45304488-d4082d80-b535-11e8-8005-56ee46d2ca35.png)


 ## INPUTS AND OUTPUTS OF BLACK BOX MODEL
|SERIAL NUMBER|INPUTS|OUTPUTS|
|-------------|------|-------|
|1.|Power supply|Heat and actuate Robot|
|2.|Boxes|Lifting the boxes|
|3.|Programming by arduino|Automation|

 ## BLACK BOX
![screenshot 90](https://user-images.githubusercontent.com/42506611/45304665-306b4d00-b536-11e8-9e64-3a17b4087a4c.png)


 ### FUNCTIONS OF SYSTEM

1. Automated
2. Sensing three colour
3. Lifting the boxes at 2.5 metre above the ground.
4. Works with both external battery and electricity

## ACTIONS PERFORMED BY USER ASSOCIATED WITH EACH USE CASE:


### 1.Automated

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Switch on|Starts within 'x' seconds|
|2.||Moves the robotic arm within 'x'seconds|
|3.||Starts for lifting the boxes from conveyer within 'x'seconds|
|4.||Dropping the box to bins 'x'seconds|
|5.||Again the cycle repeats|

### 2.Sensing three colours

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Keeping the colour boxes|Sensing those boxes|
|2.||Picking the correct colour box from conveyer in 'x' seconds|
|3.||Dropping the box to respective bins in 'x' seconds|

### 3.Lifting the boxes at 2.5 metres above the ground

|Serial number|User action|Machine response|
|-------------|-----------|-----------------|
|1.|Keeping the boxes|Lifting the boxes at altitude of 2.5 metres|

### 4.Works with both external battery and electricity

|Serial number|User action|Machine response|
|-------------|-----------|----------------|
|1.|Connecting the battery or switch|Identifying which is Alternating current or Direct currrent|

## GLASS BOX REPRESENTATION IN TERMS OF FUNCTIONS AND USER ACTIONS

![screenshot 66](https://user-images.githubusercontent.com/42506611/45297174-22133600-b522-11e8-8c69-df74dee2d7ab.png)




## MORPHOLOGICAL CHART FOR ACHIEVING THE FUNCTIONS
|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
|Automated|Evive  |WI-FI|Bluetooth|Radio waves|
|Sensing three colours|RBG colour sensor with Arduino|RBG colour sensor with white LED|Colour sensor using IR LED|--|
|Sensing the object|Infrared radiation|Passive infrared radiation|Limit switches|Reed switches|
|Working with both electricity and external battery|Speed switches|LED display so that which voltage is suitable|LCD display|CRT display|
|Arm movement|Four bar linkage|
|Picking|3 Jaw gripper|Plate holder|2 Jaw gripper|Needle gripper|

## FEASIBLE SOLUTIONS

### 1. DESIGN IDEA 1
![img_20180907_195134](https://user-images.githubusercontent.com/42635747/45224722-4b408600-b2d8-11e8-89df-393cad0d19de.jpg)

* They are faster and can meet the work done in seconds compared to their human counterparts.
* They are flexible and have the appropriate design.
* They are accurate.
* They increase the safety of the working environment and actually never get tired.

### 2.DESIGN IDEA 2
![img_20180907_195146](https://user-images.githubusercontent.com/42635747/45224776-74f9ad00-b2d8-11e8-8184-9abc2feb0a5e.jpg)

* Robot arms no longer exist in the automotive plant or large industrial operations. The types of robot arms evolve with their need. The need has no limits.

* Robot arms work in agriculture, aviation, postal services, recording studios, and a thousand other applications.

* Ease of use, the range of mobility, and re-programmability define the modern robot arm.

* Let’s break down how each of these features makes a robot arm indispensable in a pick and place operation.

### 3.DESIGN IDEA 3

![img_20180907_224905](https://user-images.githubusercontent.com/42635747/45250019-44e9f280-b348-11e8-8e54-c2fc5f8e288a.jpg)

* Ease of use

* Progamme controlled

* Two arms for picking ,faster than manually robots,timing adjustemts 

* Consumes less space

### 4.DESIGN IDEA 4
![](https://user-images.githubusercontent.com/42493001/45234329-0118ce00-b2f3-11e8-8fd5-dde6ad539a11.jpg)

* Fully automoted by progamming

* There is no arm for picking objects 

* It contains vaccum tube by which object is picked 

* Modern robot, Very accurate compared to any other robot


