# SPRINT 3:STORAGE AND OBSTACLE DETECTION:
## FABRICATION PLAN:
The aluminium composite material sheets were used on the three sides in  the two opposite sides and the front side of the chassie which were fixed to the base with the help of half inch L clamps and using nuts and bots of required size.Whereas, on the back side 5 mm foam board was used . Inside again 5 mm foam board was  used   to make a compartment for the electronic components to be placed. The whole system of storage was covered using plywood sheet and fixed using L clamps and nuts and bolts.In the front side conveyor belt system is attached with the help of aluminium patte (strips) and aluminium composite strips so that it stands in a sliding attached to the storage.Enough space is provided between the conveyor system and storage so that the wastes can easily go inside the storage without affecting the electronic components present above.
the foam board at the back side is attached to the plywood material with the help of the hinges. And on the front side with the help of the foam board an ultrasonic sensor is placed for obstacle detection.
## SUB SYSTEM INTERACTION :
There is a spatial interaction between the sub system 2 and sub system 1.There is data interaction between sub syetem 2 and subs  system 3.
PROGRAM:


int trg=30;
int ech=32;
long duration;
int distance;
void setup() {
  // put your setup code here, to run once:
pinMode(trg,OUTPUT);
pinMode(ech,INPUT);
    
  Serial.begin(9600);
  
}

void loop() {
  // put your main code here, to run repeatedly:
digitalWrite(trg,LOW);
delayMicroseconds(2);
digitalWrite(trg,HIGH);
delayMicroseconds(10);
digitalWrite(trg,LOW);
duration=pulseIn(ech,HIGH);
distance=duration*(0.034/2);
Serial.print("DISTANCE");
Serial.println(distance);
}
### SUB-SYSTEM PHOTO:
