# SPRINT 1
## SUBSYSTEM NAME:CONVEYOR BELT(COLLECTING UNIT)
### FABRICATION PLAN:
Two PVC pipes were used to form the two ends of the conveyor belt.In which 3 ends of the pipes were covered using an endcap which is also made of PVC material ,sanding was done on these ends to make the pipes to freely rotate inside the endcaps. the one end which was left free was attached to a 30 rpm DC motor by first inserting a bush (Nylon rod) of 20 mm in which hole is drilled using the bench lathe machine which will be equal to the diameter of that of the shaft of the DC motor.
rexin material which is normally used in bike seat covers was used as the belt and which wrapped around the two pipes and stuck using SR 998 adhesive. On which L  shaped jaws were made using GI sheet and were stuck on the belt in a row of 3 ,6 times upon which another layer of the belt was fixed for better stiffness and so that the jaws were made intact. PVC sheet was used to provide support for the belt while rotating using nuts and bolts on the opposite aluminium plates.Aluminium plates were used to join the adjacent ends of the end caps by the help of nuts and bolts  .

***

### INTERACTION-ASPECT DETAILS:

This subsystem interacts with the subsystem three which is the storage where there is spatial interaction and there is also material interaction when the waste is collected and is carried to the storage which is the sub system 3.
### PROGRAM:


***

int ena=15;

int in9=24;//conveyer

int in10=26;

void setup() {

  // put your setup code here, to run once:

  
pinMode(ena5,OUTPUT);//conveyer

 pinMode(in9,OUTPUT);

  pinMode(in10,OUTPUT);


}

void loop() {
 
 digitalWrite(ena5,HIGH);//conveyer

  digitalWrite(in9,LOW);


   digitalWrite(in10,HIGH);



}

***

### SUB SYSTEM PHOTO:

![](https://user-images.githubusercontent.com/46928965/57189649-96c23700-6f2e-11e9-97f3-d64504bc0d07.png)
                              

                                      CONVEYOR BELT -SUBSYSTEM 

## FUNCTIONALITY TEST REPORT :

The first subsystem which is the conveyor belt was able to move in clockwise direction continuously without any jerk or stopping in between and the power was given using the adapter.The functioning was shown to the guide on March 31st,2019. 

