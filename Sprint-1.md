## Building phase.

## polishing unit.

## fabrication plan.

## interaction aspect details.

## program.
void setup(){

Serial.begin(9600);

pinMode(5,OUTPUT);

pinMode(6,OUTPUT);

# pinMode(7,OUTPUT);

# pinMode(8,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,OUTPUT);
}

void loop()
{

digitalWrite(5,HIGH);

digitalWrite(6,LOW);

digitalWrite(11,LOW);

digitalWrite(12,HIGH);

delay(250);

digitalWrite(5,LOW);

digitalWrite(6,HIGH);

digitalWrite(11,HIGH);

digitalWrite(12,LOW);

delay(250);

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

}

# Built subsystem photo

![](https://user-images.githubusercontent.com/47130846/57276293-c142fa00-70be-11e9-9bf4-306886d60725.jpg)