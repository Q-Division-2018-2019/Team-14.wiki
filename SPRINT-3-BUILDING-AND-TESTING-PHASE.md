# SPRINT 3:STORAGE AND OBSTACLE DETECTION:
## FABRICATION PLAN:
The aluminium composite material sheets were used on the three sides in  the two opposite sides and the front side of the chassie which were fixed to the base with the help of half inch L clamps and using nuts and bots of required size.Whereas, on the back side 5 mm foam board was used . Inside again 5 mm foam board was  used   to make a compartment for the electronic components to be placed. The whole system of storage was covered using plywood sheet and fixed using L clamps and nuts and bolts.In the front side conveyor belt system is attached with the help of aluminium patte (strips) and aluminium composite strips so that it stands in a sliding attached to the storage.Enough space is provided between the conveyor system and storage so that the wastes can easily go inside the storage without affecting the electronic components present above.
the foam board at the back side is attached to the plywood material with the help of the hinges. And on the front side with the help of the foam board an ultrasonic sensor is placed for obstacle detection.

***

## SUB SYSTEM INTERACTION :
There is a spatial interaction between the sub system 2 and sub system 1.There is data interaction between sub syetem 2 and subs  system 3.

***


### PROGRAM:

int ena1=11;//left1

int ena2=10;

int ena3=12;//right1

int ena4=13;//right2

int ena5=14;//conveyer

int in1=15;//left1

int in2=16;

int in3=17;//left2

int in4=18;

int in5=19;//right1

int in6=20;

int in7=21;//right2

int in8=22;

int in9=24;//conveyer

int in10=26;

int trg=30;

int ech=32;

long duration;

int distance;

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

  
  pinMode(ena5,OUTPUT);//conveyer

 pinMode(in9,OUTPUT);

  pinMode(in10,OUTPUT);


  pinMode(trg,OUTPUT);

pinMode(ech,INPUT);

    
  Serial.begin(9600);
  
  
  
}

void loop()
{
  // put your main code here, to run repeatedly:

    char data;

  digitalWrite(trg,LOW);

delayMicroseconds(2);

digitalWrite(trg,HIGH);

delayMicroseconds(10);

digitalWrite(trg,LOW);

duration=pulseIn(ech,HIGH);

distance=duration*(0.034/2);

Serial.print("DISTANCE");

Serial.println(distance);

//forward

if(distance > 10)
{
  data=Serial.read();

       if(data=='1')

        {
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

       digitalWrite(ena5,HIGH);//conveyer

        digitalWrite(in9,LOW);

        digitalWrite(in10,HIGH);
        }
else if(data=='2') //backward

   { 
      digitalWrite(ena1,HIGH);//left1

      digitalWrite(in1,LOW);

      digitalWrite(in2,HIGH);

     digitalWrite(ena2,HIGH);//left2

     digitalWrite(in3,LOW);

     digitalWrite(in4,HIGH);

     digitalWrite(ena3,HIGH);//right1

     digitalWrite(in5,LOW);

     digitalWrite(in6,HIGH);

     digitalWrite(ena4,HIGH);//right2

     digitalWrite(in7,LOW);

     digitalWrite(in8,HIGH);

     digitalWrite(ena5,HIGH);//conveyer

     digitalWrite(in9,HIGH);

     digitalWrite(in10,HIGH);

    
   }

   else if(data=='3')//left

     { 
        digitalWrite(ena1,HIGH);//left1

       digitalWrite(in1,HIGH);

       digitalWrite(in2,HIGH);
       
       digitalWrite(ena2,HIGH);//left2

       digitalWrite(in3,HIGH);

       digitalWrite(in4,HIGH);

       digitalWrite(ena3,HIGH);//right1

       digitalWrite(in5,HIGH);

       digitalWrite(in6,LOW);

       digitalWrite(ena4,HIGH);//right2

       digitalWrite(in7,HIGH);

       digitalWrite(in8,LOW);

       digitalWrite(ena5,HIGH);//conveyer

       digitalWrite(in9,LOW);

       digitalWrite(in10,HIGH);

      
     }

    else if(data=='4')//right

       {
           digitalWrite(ena1,HIGH);//left1

           digitalWrite(in1,HIGH);

           digitalWrite(in2,LOW);
       
           digitalWrite(ena2,HIGH);//left2

           digitalWrite(in3,HIGH);

          digitalWrite(in4,LOW);

           digitalWrite(ena3,HIGH);//right1

           digitalWrite(in5,HIGH);

           digitalWrite(in6,HIGH);

          digitalWrite(ena4,HIGH);//right2

          digitalWrite(in7,HIGH);

          digitalWrite(in8,HIGH);

           digitalWrite(ena5,HIGH);//conveyer

           digitalWrite(in9,LOW);

           digitalWrite(in10,HIGH);

      
       }

else if(data=='5')//stop

           {  
               digitalWrite(ena1,HIGH);//left1

                digitalWrite(in1,HIGH);

                digitalWrite(in2,HIGH);
       
               digitalWrite(ena2,HIGH);//left2

               digitalWrite(in3,HIGH);

               digitalWrite(in4,HIGH);

               digitalWrite(ena3,HIGH);//right1

               digitalWrite(in5,HIGH);

               digitalWrite(in6,HIGH);

               digitalWrite(ena4,HIGH);//right2

               digitalWrite(in7,HIGH);

               digitalWrite(in8,HIGH);


               digitalWrite(ena5,HIGH);//conveyer

               digitalWrite(in9,HIGH);

               digitalWrite(in10,HIGH);
       
           }
           else if(data=='6')//conveyer

            {  digitalWrite(ena1,HIGH);//left1

                digitalWrite(in1,HIGH);

                digitalWrite(in2,HIGH);
       
               digitalWrite(ena2,HIGH);//left2

               digitalWrite(in3,HIGH);

               digitalWrite(in4,HIGH);

               digitalWrite(ena3,HIGH);//right1

               digitalWrite(in5,HIGH);

               digitalWrite(in6,HIGH);

               digitalWrite(ena4,HIGH);//right2

               digitalWrite(in7,HIGH);

               digitalWrite(in8,HIGH);

               digitalWrite(ena5,HIGH);//conveyer

               digitalWrite(in9,LOW);

               digitalWrite(in10,HIGH);
            }  
}
   
      else

        {      digitalWrite(ena1,HIGH);//left1

                digitalWrite(in1,HIGH);

                digitalWrite(in2,HIGH);
       
               digitalWrite(ena2,HIGH);//left2

               digitalWrite(in3,HIGH);

               digitalWrite(in4,HIGH);

               digitalWrite(ena3,HIGH);//right1

               digitalWrite(in5,HIGH);

               digitalWrite(in6,HIGH);

               digitalWrite(ena4,HIGH);//right2

               digitalWrite(in7,HIGH);

               digitalWrite(in8,HIGH);

               digitalWrite(ena5,HIGH);//conveyer

               digitalWrite(in9,HIGH);

               digitalWrite(in10,HIGH);
        }     
}
### SUB-SYSTEM PHOTO:

***

![](https://user-images.githubusercontent.com/46928965/57189982-d12dd300-6f32-11e9-8de9-17bedb8aa4ea.png)

***
                                       STORAGE-SUBSYSTEM-3
### FUNCTIONALITY TEST REPORT:
The conveyor belt system was attached to the storage system and all the electronic components were placed above the storage and also ultrasonic sensor was attached to the storage system to detect the obstacles.The conveyor belt was able to collect and push it into the storage through gravity and the ultrasonic sensor was able to detect the obstacles which made the bot stop .This was tested and shown to the guide on 17 th of april 2019
                                            