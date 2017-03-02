![logo](https://raw.githubusercontent.com/wiki/mike-moore/robo-tuts/images/CommLogo.png)


## Talking to robots

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum ut tempor tellus. Mauris imperdiet pretium varius. Etiam eu magna eleifend, ornare orci et, ornare arcu. Nam viverra nisi a mi tincidunt, at aliquet nisi pharetra. Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

## Simple communication protocol

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

### Getting started with Protobufs

Using version 2.5.0 . Look at examples folder in wheel bot emulator project repo. I modified the google example code+makeile to only use Python. Going to keep it in repository as simplest possible example to test your protobuff setup. We will be creating our own protobuf structure for wheelbot comm between Comm system and emulator.

Useful Links
  - https://github.com/google/protobuf/releases/tag/v2.5.0
  - https://tungweilin.wordpress.com/2015/01/04/python-serial-port-communication/
  - http://pyserial.readthedocs.io/en/latest/pyserial_api.html#serial.Serial.read

## Building a robot emulator

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

Useful Links
  - http://stackoverflow.com/questions/2291772/virtual-serial-device-in-python


## Flexible architecture

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

```C++
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```