
# Building phase:
An acrylic sheet and a foam board are joint together with metal rods,L-clamps and nuts and bolt ,where the guitar is placed for playing.A shelf is created using another small rectangular acrylic sheet to hold the servo motor and guitar pick to play the string.

## Fabrication phase:
Finally finishing touches are given and painted black.There will be no interaction with the user through this subsystem.

### Program:
#include<Servo.h>

Servo s1,s2,s3,s4;

void setup() 

{

s1.attach(5);

s2.attach(6);

s3.attach(7);

s4.attach(8);

s1.write(0);

s2.write(0);

s3.write(0);

s4.write(0);

}

void loop() 

s4.write(70);// 2 times 

delay(500);

s4.write(0);

delay(500);

s4.write(70);

delay(500);

s1.write(50); //pressing of 1st

s4.write(0);

delay(500);

s1.write(0);//retract of 1st

s4.write(70); //once

delay(500);

s4.write(0);

delay(50);

s3.write(50); //pressing of 3rd

s4.write(70); //once

delay(500);

s4.write(0);

delay(500);

s3.write(0);//retract of 3rd

s2.write(50); //pressing of 2nd

s4.write(70); //once

delay(500);

s4.write(0);

delay(50);

s2.write(0);//retract of 2nd

}



#### Functionality Test Report
* The servo is working properly.
* The guitar fits perfectly into the space provided.
* It produces right amount of sound.