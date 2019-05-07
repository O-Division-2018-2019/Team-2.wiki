
# sub system name 
- Polishing unit

# Fabrication plan 
1.  Linkages are made with Aluminium(3 mm thickness).
1.  Linkages are attached to DC motor with the help of nylon rod drilled to it.
1.  Dc motors are fixed to the Aluminium C channel with the help of motor clamp.
1.  Single DC motor is connected to L angle for the front brush.


# Interaction aspect details.
1. Data interaction- Bot is controlled by bluetooth module.
1. Energy interaction- energy to the bot is given by 12V adaptor.
1. spatial interaction-The linkages of DC motor and the links are connected with the help of washers nuts and bolts.

# program.
void setup() {

Serial.begin(9600);

pinMode(5,OUTPUT);

pinMode(6,OUTPUT);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,OUTPUT);
 }

 void loop() {

 char data;

 data=Serial.read(); 

 if(data=='1')

{digitalWrite(5,HIGH);

digitalWrite(6,LOW);

digitalWrite(11,LOW);

digitalWrite(12,HIGH);

  delay(250);

digitalWrite(5,LOW);

digitalWrite(6,HIGH);

digitalWrite(11,HIGH);

digitalWrite(12,LOW);

  delay(250);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

  }
  
  else if(data=='2')

  {
digitalWrite(5,LOW);

digitalWrite(6,LOW);

digitalWrite(11,LOW);

digitalWrite(12,LOW);
 
delay(250);

digitalWrite(5,LOW);

digitalWrite(6,LOW);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

delay(250);

digitalWrite(7,HIGH);

digitalWrite(8,HIGH);

 }

 else if(data=='3')

 {
digitalWrite(11,HIGH);

digitalWrite(12,LOW);

delay(250);

digitalWrite(11,LOW);

digitalWrite(12,HIGH);

 delay(250);

}

  else if(data=='4')

 {

digitalWrite(5,HIGH);

digitalWrite(6,LOW);

delay(250);

digitalWrite(5,LOW);

digitalWrite(6,HIGH);

delay(250);

 }

else if(data=='5')

 {

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

  }

else if(data=='6')

 {
digitalWrite(5,HIGH);

digitalWrite(6,LOW);

digitalWrite(11,LOW);

digitalWrite(12,HIGH);

delay(220);

digitalWrite(5,LOW);

digitalWrite(6,HIGH);

digitalWrite(11,HIGH);

digitalWrite(12,LOW);

delay(220);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

 }

 }
 


# built sub system photo 
![](https://user-images.githubusercontent.com/47130867/57307566-6fbc5e80-7102-11e9-830e-4872182b19c1.jpeg)
