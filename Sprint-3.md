# Sprint name - Holding
## Building Phase
## Fabrication Plan

### Things required:-

1. Gripper
2. DC motor
3. Plastic gears
4. Metal support
5. Two channel relay

### Fabrication Process:

Two high density foam sheet gripper hands which are connected to metal support by nut and bolts. And the gear is connected to the DC motor shaft. And the other gear is connected to the first gear. The gears is used for operating the gripper hands in order to make it open and close. When DC motor is moved  clock wise, the gripper opens and when it moves anti clock wise its closes.

### Interaction aspect:-

When bot moves towards bomb object cutting part cut the wire and gripper holds the bomb and then it places the bomb to another place.

### Program:-

#include <Servo.h>
Servo myservo;
int pos = 0;
void setup()
{
Serial.begin(9600);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
  myservo.attach(7);
  pinMode(12,OUTPUT);
  
  pinMode(13,OUTPUT);

}

void forward()
{
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  digitalWrite(11,LOW);
}
void backward()
{
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(11,HIGH);
}
void right()
{
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,LOW);
  digitalWrite(11,HIGH);
}

  void left()
  {
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,HIGH);
  digitalWrite(11,LOW);
  }
  void stop()
  {
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,LOW);
  digitalWrite(11,LOW);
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
  } }            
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
  while(Serial.available())
    {
        char data=Serial.read();
        if(data=='1')
        {
            Serial.println("FORWARD");
            forward();
         }
        else if(data=='2')
        {
            Serial.println("BACKWARD");
            backward();
        }
        else if (data=='4')
        {
            Serial.println("RIGHT");
            right();
        }
        else if (data=='3')
        {Serial.println("LEFT");
            left();
            }
 
        else if(data=='0')
          { Serial.println("stop");
            stop();
            } 
        
        }
}

## Functionality test report
In first attempt, it worked for sometime then the gears got stucked. Then we resolved the problem by setting the gears properly in its place. Then the gripper was able to hold the bomb object and successfully place the bomb to the another place.