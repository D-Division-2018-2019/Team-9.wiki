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



