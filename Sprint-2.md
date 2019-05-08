# Subsystem 3: Holding

## Fabrication Plan

## Things required:-

1. Gripper
2. DC motor
3. Plastic gears
4. Metal support
5. Two channel relay

## Fabrication Process:

Two high density foam sheet gripper hands which are connected to metal support by nut and bolts. And the gear is connected to the DC motor shaft. And the other gear is connected to the first gear. The gears is used for operating the gripper hands in order to make it open and close. When DC motor is moved  clock wise, the gripper opens and when it moves anti clock wise its closes.

## Interaction aspect:-

When bot moves towards bomb object cutting part cut the wire and gripper holds the bomb and then it places the bomb to another place.

## Program:-

#include <Servo.h>

void setup()

{

Serial.begin(9600);



  pinMode(12,OUTPUT);
  
  pinMode(13,OUTPUT);

}


  char ch = Serial.read();

  if(ch == 'g')//open

  {

    Serial.println("Opening");

    digitalWrite(12,LOW);

    digitalWrite(13,HIGH);

  }

  else if(ch == 'i')

  {

    Serial.println("Closing");

    digitalWrite(12,HIGH);

    digitalWrite(13,LOW);

  }

  ## Subsystem photo
![image](https://user-images.githubusercontent.com/46956675/57357695-26672000-7191-11e9-93d5-609aea00cd27.png)


## Functionality test report
In first attempt, it worked for sometime then the gears got stucked. Then we resolved the problem by setting the gears properly in its place. Then the gripper was able to hold the bomb object and successfully place the bomb to the another place.

