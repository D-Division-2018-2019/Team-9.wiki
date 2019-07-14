# SPRINT 1

## SQUEEZING OR RUBBING THE POLISH

### Designers: 
1. Vinay Vijay Madgaonkar -438. 
2. Siddhiprasad Nagarlmath-418. 
3. Siddhanth Shetty-416. 
4. Vikas L Tirakannanavar-436. 


### 3-DIMENSIONAL DIAGRAM


![Screenshot (249)](https://user-images.githubusercontent.com/42506611/61182946-30f1da00-a658-11e9-9aef-56449bcc9f75.png) 

### CIRCUIT DIAGRAM

![Screenshot (227)](https://user-images.githubusercontent.com/42506611/60673384-3485a400-9e95-11e9-8eb5-4fa62226a915.png)



### FLOW CHART

![Screenshot (222)](https://user-images.githubusercontent.com/42506611/60248429-4046f880-98e0-11e9-8f46-d09fd99480f4.png)


### Program


const int IR_Sensor=10;

void setup() 
{


pinMode(13, OUTPUT);



pinMode(IR_Sensor,INPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);
pinMode(22,OUTPUT);
pinMode(24,OUTPUT);
Serial.begin(9600);

}

void loop() {

if(digitalRead(IR_Sensor)==HIGH)      
{

digitalWrite(13, HIGH);
digitalWrite(4,HIGH);
digitalWrite(5,LOW);
delay(0);
digitalWrite(22,LOW);
digitalWrite(24,HIGH);
delay(0);

}

else

{

digitalWrite(13, LOW);  
digitalWrite(4,LOW);
digitalWrite(5,LOW);
delay(0);
digitalWrite(22,LOW);
digitalWrite(24,LOW);
delay(0);

}

delay(200);  

}       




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