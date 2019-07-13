# SPRINT 1

## SQUEEZING OR RUBBING THE POLISH

### Designers: 
1. Vinay Vijay Madgaonkar -438. 
2. Siddhiprasad Nagarlmath-418. 
3. Siddhanth Shetty-416. 
4. Vikas L Tirakannanavar-436. 


### 3-DIMENSIONAL DIAGRAM
![Screenshot (214)](https://user-images.githubusercontent.com/42506611/60239457-6c0bb380-98cb-11e9-99f1-0393d6ff9c89.png) 

### CIRCUIT DIAGRAM

![Screenshot (227)](https://user-images.githubusercontent.com/42506611/60673384-3485a400-9e95-11e9-8eb5-4fa62226a915.png)



### FLOW CHART

![Screenshot (222)](https://user-images.githubusercontent.com/42506611/60248429-4046f880-98e0-11e9-8f46-d09fd99480f4.png)


### Program


const int IR_Sensor=10;

void setup() 
{

// initialize the digital pin as an output.

// Pin 13 has an LED  on  Arduino boards:

pinMode(13, OUTPUT);

//Pin 2 is connected to the output of IR_Sensor

pinMode(IR_Sensor,INPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);
pinMode(7,OUTPUT);
pinMode(8,OUTPUT);
pinMode(22,OUTPUT);
pinMode(24,OUTPUT);
Serial.begin(9600);

}

void loop() {

if(digitalRead(IR_Sensor)==HIGH)      //Check the sensor output

{

digitalWrite(13, HIGH);// set the LED on
digitalWrite(4,HIGH);
digitalWrite(5,LOW);
delay(0);
digitalWrite(7,HIGH);
digitalWrite(8,LOW);
delay(0);
digitalWrite(22,LOW);
digitalWrite(24,HIGH);
delay(0);

}

else

{

digitalWrite(13, LOW);  // set the LED off
digitalWrite(4,LOW);
digitalWrite(5,LOW);
delay(0);
digitalWrite(7,LOW);
digitalWrite(8,LOW);
delay(0);
digitalWrite(22,LOW);
digitalWrite(24,LOW);
delay(0);

}

delay(200);              // wait for a 2 milli second




### BILL OF MATERIALS

|SERIAL NUMBER|PART NAME|MATERIAL WITH WHICH PART IS MADE|DESCRIPTION ABOUT PART|QUANTITY REQUIRED|FABRICATION PROCESS|
|-------------|---------|--------------------------------|----------------------|-----------------|-------------------|
|1.|Micro controller|Arduino MEGA|2560 R3|1|-|
|2.|USB cable|-|A to B|1|-|
|3.|Adapter power supply|-|12 V|2|-|
|4.|Bread board|-|Half size|1|-|
|5.|Jumper wires pack|-|M/M and M/F|40|-|
|6.|L-clamps|Metal|2"|6|-|
|7.|DC geared motor|-|12 V,30 rpm|2|-|
|8.|Base kit|Plywood or foam sheet|Tough,High strength|1|cutting|
|9.|Brush supporter kit|Acrylic sheet|Tough,High strength(150 x 250 x 3)mm|2|Laser cutting|
|10.|2 channel relay|12 V|Power supply and controlling of motor|2|-|
|11.|Aluminium rod hollow circular ring|300 mm|Tough,High strength|2|Cutting and drilling|
|12.|Shoe brush|-|-|4|-|

### Sub-system photo

![IMG_20190702_155336](https://user-images.githubusercontent.com/42506611/61167957-d5462480-a563-11e9-8d17-142a3606c029.jpg)