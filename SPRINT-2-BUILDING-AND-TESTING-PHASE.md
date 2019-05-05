## SPRINT 2: MOVEMENT (WHEELS AND BASE)
### FABRICATION PLAN:
Aluminium composite material was used to make the base or the chassie by use of heavy duty metal cutter and then four motor clamps were fixed at the four side of the composite material to which four DC motors are fixed with the help of the nuts and four 10 inch diameter wheels are fixed to the four dc motors .And on the front side of the chassie ,place is made by removing a rectangular region of the composite material to attach the mesh for the filtration of the sand and in order to remove the sand when the waste falls into the storage area.


***

### SYSTEM INTERACTION DETAILS:
There is spatial interaction between the sub system 1 which is the conveyor system and sub system 2, and sub system 3.

### PROGRAM:

***



int ena1=11;//left1

int ena2=10;

int ena3=12;//right1

int ena4=13;//right2

int in1=15;//left1

int in2=16;

int in3=17;//left2

int in4=18;

int in5=19;//right1

int in6=20;

int in7=21;//right2

int in8=22;

void setup() {

  // put your setup code here, to run once:


  pinMode(ena1,OUTPUT);//left1

   pinMode(in1,OUTPUT);

  pinMode(in2,OUTPUT);
  
  pinMode(ena2,OUTPUT);//left2

  pinMode(in3,OUTPUT);

  pinMode(in4,OUTPUT);

  
  pinMode(ena3,OUTPUT);//right1

  pinMode(in5,OUTPUT);

  pinMode(in6,OUTPUT);
  
  pinMode(ena4,OUTPUT);//right2

  pinMode(in7,OUTPUT);

  pinMode(in8,OUTPUT);

}

void loop() {

  // put your main code here, to run repeatedly:


         digitalWrite(ena1,HIGH);//left1

         digitalWrite(in1,HIGH);

         digitalWrite(in2,LOW);


         digitalWrite(ena2,HIGH);//left2

         digitalWrite(in3,HIGH);

        digitalWrite(in4,LOW);


        digitalWrite(ena3,HIGH);//right1

        digitalWrite(in5,HIGH);

        digitalWrite(in6,LOW);


        digitalWrite(ena4,HIGH);//right2

        digitalWrite(in7,HIGH);

        digitalWrite(in8,LOW);


}


### SUB SYSTEM PHOTO:

***
![](https://user-images.githubusercontent.com/46928965/57189783-7b582b80-6f30-11e9-94e7-a4344c4caaa2.png)

***
                                      MOVEMENT-WHEELS-SUBSYSTEM 2

### FUNCTIONALITY TEST REPORT:

The bot could move forward,backward ,left,right ,stop and the movement of the conveyor belt in clockwise direction by controlling via the bluetooth module and application.The functioning was shown to the guide on 7 th of april 2019.