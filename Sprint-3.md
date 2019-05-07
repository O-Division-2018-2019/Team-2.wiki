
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
* 1. void setup() {
* 1. Serial.begin(9600);
* 1. pinMode(5,OUTPUT);
* 1. pinMode(6,OUTPUT);
* 1. pinMode(7,OUTPUT);
* 1. pinMode(8,OUTPUT);
* 1. pinMode(11,OUTPUT);
* 1. pinMode(12,OUTPUT);
* 1. }

* 1. void loop() {
* 1. char data;
* 1.   data=Serial.read(); 
* 1.   if(data=='1')
* 1.  {digitalWrite(5,HIGH);
* 1.  digitalWrite(6,LOW);
* 1.  digitalWrite(11,LOW);
* 1.  digitalWrite(12,HIGH);
* 1.  delay(250);
* 1.  digitalWrite(5,LOW);
* 1.  digitalWrite(6,HIGH);
* 1.  digitalWrite(11,HIGH);
* 1.  digitalWrite(12,LOW);
* 1.  delay(250);
* 1.  digitalWrite(7,LOW);
* 1.  digitalWrite(8,HIGH);
* 1.  }
* 1.  
* 1.  else if(data=='2')
* 1.  {
* 1.   digitalWrite(5,LOW);
* 1.  digitalWrite(6,LOW);
* 1.  digitalWrite(11,LOW);
* 1.  digitalWrite(12,LOW); 
* 1.  delay(250);
* 1.  digitalWrite(5,LOW);
* 1.  digitalWrite(6,LOW);
* 1.  digitalWrite(11,LOW);
* 1.  digitalWrite(12,LOW);
* 1.  delay(250);
* 1.  digitalWrite(7,HIGH);
* 1.  digitalWrite(8,HIGH);
* 1.  }
* 1.  else if(data=='3')
* 1.  {
* 1.   digitalWrite(11,HIGH);
* 1.   digitalWrite(12,LOW);
* 1.   delay(250);
* 1.   digitalWrite(11,LOW);
* 1.   digitalWrite(12,HIGH);
* 1.   delay(250);
* 1.  }
* 1.  else if(data=='4')
* 1.  {
* 1.   digitalWrite(5,HIGH);
* 1.   digitalWrite(6,LOW);
* 1.   delay(250);
* 1.   digitalWrite(5,LOW);
* 1.   digitalWrite(6,HIGH);
* 1.   delay(250);
* 1.  }
* 1.  else if(data=='5')
* 1.  {
* 1.   digitalWrite(7,HIGH);
* 1.   digitalWrite(8,LOW);
* 1.   }
* 1.   else if(data=='6')
* 1.   {digitalWrite(5,HIGH);
* 1.  digitalWrite(6,LOW);
* 1.  digitalWrite(11,LOW);
* 1.  digitalWrite(12,HIGH);
* 1.  delay(220);
* 1.  digitalWrite(5,LOW);
* 1.  digitalWrite(6,HIGH);
* 1.  digitalWrite(11,HIGH);
* 1.  digitalWrite(12,LOW);
* 1.  delay(220);
* 1.  digitalWrite(7,LOW);
* 1.  digitalWrite(8,HIGH);
* 1.   }
* 1. }
 


# built sub system photo 
![](https://user-images.githubusercontent.com/47130867/57307566-6fbc5e80-7102-11e9-830e-4872182b19c1.jpeg)
