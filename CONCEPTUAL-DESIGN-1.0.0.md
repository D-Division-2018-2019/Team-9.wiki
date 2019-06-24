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
|1.|Switch on|Starts within 'x' seconds|
|2.||Detects the shoe with IR sensor|
|3.||Squeezes polish|
|4.||After shoe removed it stops|
|

### 2.Brushing the shoe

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

![screenshot 140](https://user-images.githubusercontent.com/42506611/46154631-3467d080-c293-11e8-9bb1-e02a8855ccc5.png)




## MORPHOLOGICAL CHART FOR ACHIEVING THE FUNCTIONS
|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
|Automated|Evive![evive c 2](https://user-images.githubusercontent.com/42506611/45877986-2a3e6180-bdbd-11e8-9e55-d28cc006e674.png) |WI-FI ![wifi](https://user-images.githubusercontent.com/42506611/45878156-b486c580-bdbd-11e8-92fe-b12ca5911898.png)|Bluetooth![bluetooth](https://user-images.githubusercontent.com/42506611/45878339-4b538200-bdbe-11e8-94e8-85af1763c6e4.png)|Radio waves![radiowaves3](https://user-images.githubusercontent.com/42506611/45878451-b56c2700-bdbe-11e8-8285-2e329b6b51cb.png)|
|Sensing three colours|RBG colour sensor with Arduino![arduino](https://user-images.githubusercontent.com/42506611/45878565-20b5f900-bdbf-11e8-8dea-93f211ddd64f.png)|RBG colour sensor with white LED![coloursensor](https://user-images.githubusercontent.com/42506611/45878621-64a8fe00-bdbf-11e8-9646-b9f1c140a96f.png)|Colour sensor using IR LED![rbgsensor](https://user-images.githubusercontent.com/42506611/45878704-adf94d80-bdbf-11e8-97ba-8b0011f87ce5.png)|Colour sensor using red LED![sensor](https://user-images.githubusercontent.com/42506611/45878768-e8fb8100-bdbf-11e8-83da-ce2f155a5f76.png)|
|Sensing the object|Infrared radiation![ir sensor](https://user-images.githubusercontent.com/42506611/45924757-4d842080-bf25-11e8-8610-1ea8f9ef5d61.png)|Passive infrared radiation![pir](https://user-images.githubusercontent.com/42506611/45924777-bbc8e300-bf25-11e8-9a08-8f03cdb4aaba.png)|Limit switches ![limitswitch2](https://user-images.githubusercontent.com/42506611/45879719-26add900-bdc3-11e8-8c6d-e7447ab6ef9c.png)|Ultraviolet sensor![uv](https://user-images.githubusercontent.com/42506611/45924791-53c6cc80-bf26-11e8-98bd-b991a22cd8df.png)|
|Working with both electricity and external battery|LCD display![lcd](https://user-images.githubusercontent.com/42506611/45924482-bfa53700-bf1e-11e8-9d27-0aad5cc9de0e.png)|LED display so that which voltage is suitable![led](https://user-images.githubusercontent.com/42506611/45924504-21fe3780-bf1f-11e8-8ea0-11e00ff63178.png)|Speed switches![speed switches](https://user-images.githubusercontent.com/42506611/45924793-57f2ea00-bf26-11e8-9a9e-5a66310d533e.png)|CRT display![tube](https://user-images.githubusercontent.com/42506611/45878849-2bbd5900-bdc0-11e8-8cc1-06c789d460ef.png)|
|Arm movement|Four bar linkage![four bar mechanism](https://user-images.githubusercontent.com/42506611/45924469-7ce35f00-bf1e-11e8-914a-56f626303212.png)|MARV robotic arm![marv](https://user-images.githubusercontent.com/42506611/45924597-c5504c00-bf21-11e8-9ac1-8693db25d0df.png)|Cylindrical arm robot![cylindical robot](https://user-images.githubusercontent.com/42506611/45924564-11e75780-bf21-11e8-9759-4b8ed6e6bcd7.png)|Delta robotic arm![delta robotic arm](https://user-images.githubusercontent.com/42506611/45924460-4f96b100-bf1e-11e8-9c4d-751f6ed28fbb.png)| 
|Picking|3 Jaw gripper![3](https://user-images.githubusercontent.com/42506611/45924828-4231f480-bf27-11e8-9366-750950ab6673.png)|Plate holder![plate](https://user-images.githubusercontent.com/42506611/45924856-e451dc80-bf27-11e8-958f-f5c29f94585d.png)|2 Jaw gripper![2](https://user-images.githubusercontent.com/42506611/45924843-72799300-bf27-11e8-96cb-4a0e940ca139.png)|Needle gripper![needle](https://user-images.githubusercontent.com/42506611/45924858-f2076200-bf27-11e8-85b8-2c2b20aea7d0.png)|

## FEASIBLE SOLUTIONS

### Design Idea-1
![document 3_2](https://user-images.githubusercontent.com/42506611/46155450-f1a6f800-c294-11e8-8f40-4dcbeaa33898.jpg)

* Four bar robotic arm for motion of picking and placing the boxes.
* Using Evive for fully automated.
* RBG colour sensor for colour sensing.
* Infrared radiation for sensing the object.
* Working for external battery for particular functioning of power supply.
* Three jaw gripper for picking the boxes.

### Design Idea-2
![cylindrical robot_3](https://user-images.githubusercontent.com/42506611/46239787-1e552f80-c3bb-11e8-8030-3263a46bb9ec.jpg)

* MARV ROBOTIC ARM is used for picking the boxes.
* Plate holder for gripping the boxes.
* RBG COLOUR SENSOR FOR Colour sensing.
* LED DISPLAY to display which voltage is suitable.
* PIR(Passive Infrared Radiation) for object sensing.


### Design Idea-3
![cylindrical robot_2](https://user-images.githubusercontent.com/42506611/46239785-185f4e80-c3bb-11e8-81dd-c201cbf283bc.jpg)

* CYLINDRICAL ARM ROBOT is used for picking the boxes.
* 2 JAW GRIIPPER for gripping the boxes.
* COLOUR USING IR(Infrared Radiation) for colour sensing.
* SPEED SWITCHES to display voltage is suitable.
* LIMIT SWITCHES for object sensing



### Design Idea-4
![delta_2](https://user-images.githubusercontent.com/42506611/46239788-22814d00-c3bb-11e8-91ee-41e042b2ad71.jpg)

* DELTA ROBOTIC ARM is used for picking the boxes.
* NEEDLE GRIPPER for gripping the boxes.
* COLOUR SENSOR used for colour sensing.
* CRT DISPLAY to display which voltage is suitable.
* ULTRAVIOLET SENSOR for object sensing.





