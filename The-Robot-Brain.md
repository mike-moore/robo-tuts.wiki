![logo](https://raw.githubusercontent.com/wiki/mike-moore/robo-tuts/images/MicroControllersLogo.png)

## Microcontrollers

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum ut tempor tellus. Mauris imperdiet pretium varius. Etiam eu magna eleifend, ornare orci et, ornare arcu. Nam viverra nisi a mi tincidunt, at aliquet nisi pharetra. Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

## Programming

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

Useful links
  - Link 1
  - Link 2
  - Link 3

## The Arduino platform

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

### Your first sketch

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

### Your first control loop

Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.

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