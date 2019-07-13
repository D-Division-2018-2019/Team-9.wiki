## VIRTUAL INTEGRATION

### 3 Dimensional Diagram

![Screenshot (214)](https://user-images.githubusercontent.com/42506611/60239457-6c0bb380-98cb-11e9-99f1-0393d6ff9c89.png)

### FLOW CHART

![Screenshot (236)](https://user-images.githubusercontent.com/42506611/61168163-708cc900-a567-11e9-9fee-2009648ffc52.png)

### PROGRAM

const int IR_Sensor=10;

void setup() 
{



pinMode(13, OUTPUT);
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

if(digitalRead(IR_Sensor)==HIGH)      

{

digitalWrite(13, HIGH);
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

digitalWrite(13, LOW);  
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

delay(200);              

}



### CIRCUIT DIAGRAM

![Screenshot (238)](https://user-images.githubusercontent.com/42506611/61168202-1c361900-a568-11e9-9c73-d1a9b5719fa6.png)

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
|13.|Jumper wires pack|-|M/M and M/F|40|-|
|14.|L-clamps|Metal|1/2"|4|-|
|15.|DC geared motor|-|12 V,60 rpm|1|-|
|16.|Shoe polish|-|-|4|-|
|17.|Polish supporter kit|Acrylic sheet|Tough,High strength(20 x 75 x 3)mm|4|Laser cutting|
|18.|2 Channel relay module|12 V|Power supply and controlling of motor|1|-|
|19.|Adapter power supply|-|12 V|1|-|
|20.|Shiner|-|-|1|-|

### INTEGRATED SUBSYSTEM PHOTO

![Screenshot (234)](https://user-images.githubusercontent.com/42506611/61168041-13901380-a565-11e9-8eea-639d7a354b1d.png)








