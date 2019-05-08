#   Subsystem 1: Movement
## Fabrication plan
### Things required

1. wheels
2. Chassis
3. Two DC motor 
4. Four DC holders
5. Two channel relay
6. Two dummy shafts

## Fabrication plan
 DC holders are joined to the chassis by nut and bolts.Two DC motors are fixed into the DC holders at the back and two dummy shafts are fixed into the DC holders at the front. Wheels are then joined to the DC motors and the dummy shafts. All the necessary connections are made and the battery is also joined. 

## Interaction aspect details
The bot moves forward, backward, right and left according to the gesture given to it through mobile accelerometer.

## Program

void setup()

{

Serial.begin(9600);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);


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

  }

## Built subsystem photo

![image](https://user-images.githubusercontent.com/46956675/57357365-64b00f80-7190-11e9-813d-562ad8dbdbbf.png)

## Functionality test report
In the first attempt one wheel moved in clockwise direction and other wheel moved in anticlockwise direction .Then further in the next attempt both the wheels moved in same direction and worked according to gesture give by mobile accelerometer .
