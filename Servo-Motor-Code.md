```cpp
#include <Servo.h>

Servo myservo;  // Create servo object
int potpin = A0; // Analog pin for the potentiometer
int val;        // Variable to read the value

void setup() {
  myservo.attach(9); // Connect servo signal to digital pin 9
}

void loop() {
  val = analogRead(potpin);            // Read the pot (0 to 1023)
  val = map(val, 0, 1023, 0, 180);     // Scale it to 0-180 degrees
  myservo.write(val);                  // Move servo to that exact angle
  delay(15);                           // Wait for the motor to get there
}

```


