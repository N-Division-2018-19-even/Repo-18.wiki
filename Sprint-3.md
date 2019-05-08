# Subsystem 2: Cutting

## Fabrication Plan

## Things required:-

1. wire stripper
2. Servo motor
3. Acrylic square base
4. Thread like wire 
5. Supporting base

## Fabrication Process:

We took an acrylic sheet and made a square type of base out of it for the servo motor to be fitted with in properly .
Then a wire was attached to the servo motor so as to facilitate the proper wire cutting function in a suitable manner .The wire got elongated and compressed as the servo motor used to turn by the specified angle in clockwise and anticlockwise direction,thus making the wire stripper to open and close as per the requirement. 

## Interaction aspect:-

When the bot moved to the desired location ,the cutter was being instructed through the mobile gesture to open and cut the wire.It opened and did the function assigned to it as a result of which the wire was being cut and the bomb got dismantled.So this way the wire stripper did its own work . 
## Program:-

#include <Servo.h>

Servo myservo;

int pos = 0;

void setup()

{

Serial.begin(9600);

 myservo.attach(7);

}

void loop()

{

   char c=myservo.read();

if(c=='a'){

   for (pos = 0; pos <= 90; pos += 1)

   { 

    myservo.write(pos);              

    delay(15);                      

  }

}
  
if(c=='b'){

  for (pos = 90; pos >= 0; pos -= 1)

  {

    myservo.write(pos);             

    delay(15);  

  }

 }                
        }
}

## Subsystem photo

![image](https://user-images.githubusercontent.com/46956675/57357557-cd978780-7190-11e9-8f61-b50d44ec4428.png)


## Functionality test report
In first attempt, it worked for sometime then the servo got stuck. Then we resolved the problem by rejoining the connections and then it worked again in the specified way and let our work to be done and now its working properly .But being an electric gadget , we cannot ascertain its functionality all the time and so sometimes it may get stuck too.But as per our last attempt to make it work ,it was working quite proficiently.


## Assembled bot photo

![image](https://user-images.githubusercontent.com/46956675/57357782-64644400-7191-11e9-823d-17c82f24a4f8.png)
