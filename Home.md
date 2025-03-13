# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 – Moving with Purpose: Sensing and Mobility
* By: Abbie Davidson and Natalie Willett

# Introduction

The goal for this lab was to learn about program structure, how to use ultrasonic sensors and motors, and how both of them work. We created a circuit with the ultrasonic sensor to test its resolution, and a circuit with two motors and a motor driver to work on creating code to create an option for different speeds. Finally, we combined both circuits and created a program that would stop the motos when the distance measured by the ultrasonic sensors was less than 10 cm. With the help of Charlie and Jakes group for Circuits 2 and 3, we successfully created all three programs. Finally, we created a repository in github to store the lab report. This report is stored in this repository as a wiki.

# Materials
From the SparkFun Inventor’s kit, we needed: redboard, HC-SR04 ultrasonic sensor, two motors, and a motor driver

# Methods

## Assembly Procedures
**Part 1**
1. For part 1 of the lab, we constructed a simple circuit using a Reboard that controlled an ultrasonic sensor HC-SR04 (distance sensor). The circuit diagram from Dr. Jarro's lab manual is shown in Figure 1. The completed circuit is shown in Figure 2.


<p align="center">
<img width=50% src="https://github.com/natwillett/BAE-305-SP25-Lab6/blob/main/Circuit%201%20Diagram">
</p>
<p align="center">
  <em>Figure 1: Diagram of Circuit 1 from the Lab 6 Manual</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE-305-SP25-Lab6/blob/main/Circuit%201%20Picture.JPG">
</p>
<p align="center">
  <em>Figure 2: Completed Circuit 1</em>
</p>

2. Then we used the Arduino IDE software to create an algorithm that could read the distance with the sensor, then send that value back to the computer. The Serial Monitor on Arduino IDE would report the distances in centimeters. The code that we developed is shown in the Test Procedures.

**Part 2**
1. For part 2 of the lab, we built a circuit to control two motors. The circuit included a Motor Driver along with two motors. We based our circuit on the diagram in Dr. Jarro's lab manual shown in figure 3; however, we did not include the switch. Our circuit is shown in figure 4.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE-305-SP25-Lab6/blob/main/Circuit%202%20Diagram">
</p>
<p align="center">
  <em>Figure 3: Diagram of Circuit 2 from Lab 6 Manual</em>
</p>


<p align="center">
<img width=50% src="https://github.com/natwillett/BAE-305-SP25-Lab6/blob/main/Circuit%202%20Picture.JPG">
</p>
<p align="center">
  <em>Figure 4: Completed Circuit 2</em>
</p>

2. Then we created a program to control the movement of the motors using Arduino IDE. We pasted a large portion of this code from a website called "SparkFun", then we edited it so that we no longer received input from a switch. Our completed code can be found in the test results. The source code from Arduino IDE Project Hub is pasted below:

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

3. After learning how to control the movement of the motor, we then edited our code to control the speed of the motor. We included a place for users to input their desired speed, which was turned into a variable that adjusted the speed of the motors. While working on this part of the code, our computer crashed, and we began working with Jake and Charlie. With them, we developed the code shown in the Test Results.

4. After learning how to control the speed of the motors, we edited the code so that the motors would stop once the distance sensor measured less than 10 cm. We did this by writing an if statement that would set the motor speed to zero if the distance was less than 10. Again, this part of the code was developed with Jake and Charlie. The code that was written is shown in the Test Results.



## Test Equipment
1. A computer running Arduino IDE

## Test Procedures
**Part 1**
1. To test the code for the distance sensor, we used a ruler to place a flat object at a known distance from the sensor. We used a flat object to control for any curvatures that could affect distance readings. Then, we confirmed that the distance reported by the Serial Monitor matched the known distance. We determined that the sensor was accurate within a couple of tenths of a centimeter.

2. To qualitatively test how precise our code and sensor was, we tried moving the flat object small distances to see how the outputs from the Serial Monitor changed. We determined that it is somewhat precise. When we moved our object by a millimeter, the reading changed by 0.2 cm. We determined that these discrepancies in distance were due to the time it takes for an ultrasonic pulse to hit an object and come back.

**Part 2**
1. We wanted to make sure that our motors could move so that a robot could go straight, backward, left, and right. To test this, we gave commands to the Serial Monitor on Arduino IDE. The command included the distance and the direction. An example command is “f 50”, which tells the motors to move forward for a time duration of 50. If the code did not work, we troubleshooted and rewrote sections until the code accomplished its task.


2. After adjusting our code to include speed, we tested it by inputting commands in the Serial Monitor on Arduino IDE. The command now included distance, direction, and speed. An example command is “f 200 50,” which tells it to move forward for a time duration of 50 at a motor speed of 200. The code editing process was iterative. We would run the code over and over with new edits to determine what needed to change. Ultimately, our computer crashed while we worked on the speed control, so we completed the remainder of this lab with Jake and Charlie.


3. After mastering the speed control, we were heavily involved in the testing process for the distance dependent motor control. When an object was within 10 cm, we wanted the motors to stop moving. To test this, we would run the code with the object far away and the motors would begin to move. Then, we would bring an object close to the distance sensor and see if the motors stopped. We also tested to see if the motors would remain still if there was already an object too close to the sensor when you ran the code. We tested the code by running it under different circumstances, monitoring the circuit's behavior, then editing the code based what happened.

# Test Results

1. The code for Part 1 used to read the distance from the ultrasonic sensor and send the value over serial communications is shown below. 

```cpp


const int trigPin = 6;


const int echoPin = 7;


float duration, distance;


void setup() {
  // put your setup code here, to run once:
pinMode(trigPin, OUTPUT);


pinMode(echoPin, INPUT);


Serial.begin(9600);
}


void loop() {
  // put your main code here, to run repeatedly:
digitalWrite(trigPin, LOW);  
  delayMicroseconds(2);  
  digitalWrite(trigPin, HIGH);  
  delayMicroseconds(10);  
  digitalWrite(trigPin, LOW);




duration = pulseIn(echoPin, HIGH);
distance = (duration*.0343)/2;  


Serial.print("Distance: ");  
  Serial.println(distance);  
  delay(100);  
}
```

2. The code for Part 2 used to make the motors move at 3 different speeds is shown below. 

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot


  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326


  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.


  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/




//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor


//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor


int switchPin = 7;             //switch to turn the robot on and off


const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches


const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees


                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction
String SpeedOfMotor;
int motorSpeed;


/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped


  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);


  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);


  Serial.begin(9600);           //begin serial communication with the computer


  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance and a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("f = fast, m = medium, s = slow");
  Serial.println("Example command: f 50 m");
}


/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space


      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());


      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}


/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

3. The code for the last section of Part 2 used to make the motors stop when the distances measured by the ultrasonic sensor is less than 10 cm is shown below.

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

// Define the pins that Trig and Echo are connected to.
const int trigPin = 6;  
const int echoPin = 7; 

// Declare duration and distance floats
float duration, distanceRead;  


const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed;                  // the speed the robot will drive 
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  // Declare the Trig pin as an output, the Echo pin as an input, and start Serial communications. 

	pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT);  

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction, followed by a speed, followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 200 50");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);  
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW);

  //Store return time
  duration = pulseIn(echoPin, HIGH);  

  //Calculate distance
  distanceRead = (duration*.0343)/2; 

  Serial.print("Distance: ");  
	Serial.println(distanceRead);  
	delay(100);  

  if (distanceRead > 10)
  {
                                                 //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' ');              //read the characters in the command until you reach the second space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the third space
      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.print(speed.toInt());
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(speed.toInt());                                //drive the right wheel forward
        leftMotor(speed.toInt());                                 //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-speed.toInt());                               //drive the right wheel forward
        leftMotor(-speed.toInt());                                //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-speed.toInt()+0.2*speed.toInt());                               //drive the right wheel forward
        leftMotor(speed.toInt());                                 //drive the left wheel forward
        //delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
       // rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(speed.toInt());                                //drive the right wheel forward
        leftMotor(-speed.toInt()+0.2*speed.toInt());                                //drive the left wheel forward
        //delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else 
  {
   rightMotor(0);                                  //turn the right motor off
   leftMotor(0);                                   //turn the left motor off
}
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed

}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

# Discussion

For this lab, we were learning about program structure, how to use ultrasonic sensors and motors, and how both of them work. We started with a discussion on program structure. Program structure includes global declarations, setup with local declarations, and loop with local declarations. For if else statements, it starts with an if statements, then an else-if, then an else statement. This structure is shown in the code below. 

```cpp
If(Logic Statement)
{
}
else(Logic Statement)
{
}
else
{
}
```

All code has global declarations, to call libraries, define constants, and includes what variables you need to have for your program to run. They include the name, type, value. Types include int (integer), float (real numbers), bool (true or false), int16 (2 byte integers, and String. Values for variables are the initial value, and for constants its the constant value. Name is in the form:

```cpp
int <name> = ##
```

Your code can have as many functions as the program will allow you. Arduino has two main functions, setup which tells the code what your outputs and inputs and has the communication cell, and loop, which will run over and over until you power down your arduino. Python has 1 main function that runs once as the basic structure, but you can add loops or call other functions.

For all code, we start with descriptions of what the code does in the beginning, as well as before setup and loop. These descriptions include does it have an input, what are the outputs, and what the code is meant to do. 

Now getting into Part 1 of the lab, we started by creating circuit 1 with the HC-SR04 ultrasonic sensor. The ultrasonic sensor measures the distance by finding the time it takes for a pulse of ultrasonic to hit an object and come back to the sensor. Using the ruler to test our algorithm, we found that the minimum distance the sensor would recognize is 2.40 cm, and the maximum was around 90. Closer or farther than these values resulted in a lot of fluctuation and inconsistencies with the distance it should be measuring. We also found that the sensor had pretty great resolution, and was always within a couple of tenths of the distance we were measuring. Resolution is the minimum difference in values. When we moved our obstacle by a millimeter, the sensor changed by 0.2 cm. This small difference we found could have also just been due to human error in the measuring, like if we were holding the object at an angle. 

For Part 2 of this lab we had some difficulties with getting our code to successfully run on our computers without our computers restarting. So, we joined Jake and Charlie’s group for the remainder of this lab. For this portion of the lab we were writing a program to control the movement of both motors in circuit 2, using given code as guidance. The code provided operated the motors forwards, backwards, turning right, and turning left for different distances. We inserted commands into the code to also move the motors at 3 different speeds (slow, medium, and fast). The motors in our box range from 0 to 255, so we initially set our slow speed to be 50, fast to be 255, and medium to be 150. Charlie and Jake found that the minimum speed number for the motors to move forward was 26. This behavior is due to what’s known as a “threshold” effect in motor control. Even though our PWM values span from 0 to 255, the motor requires a minimum input to overcome static friction and internal resistances. So below this value, the voltage/current are not high enough to produce sufficient torque to start turning the motor. In our case, this minimum input was 26. 

# Conclusion

The aim of this lab was to work on our program structuring. We did this by creating three programs with three circuits. We used the first circuit to create an algorithm to read the distance from the ultrasonic sensor and send over serial communications. For this part we found that the sensor has very good resolution, and is usually accurate down to a millimeter as long as the object is not angled and held steady. For part two we used the second circuit to create a program to make two motors move as if a robot were turning left, right, and going backwards or forwards, at three different speeds. For the last section of part three, we combined the first two circuits and created a program that would shut off the motors when the ultrasonic sensor measured a distance of less than 10 cm. All final code is shown in the test results section above, and all runs of the code were successful. 

# References

ChatGPT. (2025, March 10). Explanation of the deadband threshold effect in PWM motor control. ChatGPT conversation.

Carlos Jarro. (2025, March). Lab 6 - Moving with Purpose: Sensing and Mobility for Basic Robot Applications

