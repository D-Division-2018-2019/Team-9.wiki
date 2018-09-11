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
|Automated|Evive |WI-FI|Bluetooth|Radio waves|
|Sensing three colours|RBG colour sensor with Arduino|RBG colour sensor with white LED|Colour sensor using IR LED|Colour sensor using red LED|
|Sensing the object|Infrared radiation|Passive infrared radiation|Limit switches|Reed switches|
|Working with both electricity and external battery|Speed switches|LED display so that which voltage is suitable|LCD display|CRT display|
|Arm movement|Four bar linkage| Four bar linkage| Four bar linkage|Four bar linkage| 
|Picking|3 Jaw gripper|Plate holder|2 Jaw gripper|Needle gripper|

## FEASIBLE SOLUTIONS

### Design Idea-1
![img_20180910_205522](https://user-images.githubusercontent.com/42506611/45341199-5e44a600-b5b7-11e8-9b7d-bd518c8e6c54.jpg)

### Design Idea-2
![img_20180910_205545](https://user-images.githubusercontent.com/42506611/45341300-c5faf100-b5b7-11e8-8867-b2cdcdcee011.jpg)

### Design Idea-3

![img_20180910_205637 2](https://user-images.githubusercontent.com/42506611/45347939-e7190d00-b5ca-11e8-995e-b6ea8f78627d.jpg)




### Design Idea-4
![img_20180910_205649](https://user-images.githubusercontent.com/42506611/45341403-330e8680-b5b8-11e8-8db7-dd9ff1035e43.jpg)








