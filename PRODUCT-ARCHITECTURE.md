# PRODUCT ARCHITECTURE


## CLUSTERING OF GLASS BOX

![screenshot 140](https://user-images.githubusercontent.com/42506611/46154631-3467d080-c293-11e8-9bb1-e02a8855ccc5.png)

## IDENTIFYING THE SUB SYSTEMS
1. Picking and placing unit.
2. Colour sensing unit.
3. Power supply unit.

## INTERACTION BETWEEN THE SYSTEMS

### 1. PICKING AND PLACING UNIT
|UNIT|INTERACTION|COLOUR SENSING UNIT|POWER SUPPLY UNIT|
|----|-----------|-------------------|-----------------|
|Picking and placing unit|Material|Yes|No|
|Picking and placing unit|Data|Yes|No|
|Picking and placing unit|Energy|No|Yes|
|Picking and placing unit|Spatial|Yes|No|

* Picking and placing unit needs material for colour sensing.
* The robot to pick and place the colour sensing boxes must have data/programme in it.
* The robot must have the energy from power supply unit to work.
* The pick and placing unit must have some degree of freedom to work.

### 2. COLOUR SENSING UNIT
|UNIT|INTERACTION|PICKING AND PLACING UNIT|POWER SUPPLY UNIT|
|----|-----------|------------------------|-----------------|
|Colour sensing unit|Material|Yes|No|
|Colour sensing unit|Data|Yes|No|
|Colour sensing unit|Energy|No|Yes|
|Colour sensing unit|Spatial|Yes|No|

* Colour sensing unit needs material for pick and placing.
* Colour sensing needs data/programme for pick and placing.
* The robot must have the energy from power supply unit to work.
* The robot must have a spatial geometric dimension to work.

## 3. POWER SUPPLY UNIT
|UNIT|INTERACTION|COLOUR SENSING UNIT|PICK AND PLACING UNIT|
|----|-----------|-------------------|---------------------|
|Power supply unit|Material|No|No|
|Power supply unit|Data|No|No|
|Power supply unit|Energy|Yes|Yes|
|Power supply unit|Spatial|No|No| 

* Energy must be given to robot to pick and place.
* Energy must be given to robot to colour sense.

 

