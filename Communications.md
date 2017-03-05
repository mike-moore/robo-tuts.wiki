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

### Virtual serial ports for testing
Useful Links
  - http://stackoverflow.com/questions/2291772/virtual-serial-device-in-python


### Running the emulator
If this is your first time running the emulator, be on the look-out for the following error message:
``` shell
[WheelBotEmulator/502]: python Emulator.py 
Traceback (most recent call last):
  File "Emulator.py", line 26, in <module>
    main()
  File "Emulator.py", line 22, in main
    emulator = Emulator()
  File "Emulator.py", line 6, in __init__
    self.serialEmulator = SerialEmulator()
  File "/users/mmmoore2/wheel_bot/WheelBotEmulator/SerialEmulator.py", line 9, in __init__
    self.proc = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
  File "/usr/lib/python2.7/subprocess.py", line 711, in __init__
    errread, errwrite)
  File "/usr/lib/python2.7/subprocess.py", line 1343, in _execute_child
    raise child_exception
OSError: [Errno 2] No such file or directory
```

This can be resolved by installing the socat tool. This tool is used to emulate the WheelBot hardware's serial port communications interface.

``` shell
[WheelBotEmulator/503]: sudo apt-get install socat
```

Once socat is installed, you can run the WheelBot emulator like so:

``` shell
[WheelBotEmulator/507]: python Emulator.py
WheelBot emulator running on port : ./ttydevice
WheelBot emulator clients should connect through port : ./ttyclient
```

That will start up the WheelBot emulator, which spawns a process that listens on a virtual serial port named ttydevice. Clients to the emulator will read/write serial data to ttyclient. 

### Example emulator client: Command And Tracking System

The WheelBot has a CTS...blah... blah. blah details.

#### Running the CTS
First you must have the WheelBot emulator running. Open a separate terminal, and follow the instructions above to kick off the emulator. Then, with a separate terminal, run the following command within the WheelBotEmulator repository directory:

``` shell
python CommandAndTracking.py -p ./ttyclient
```


## Flexible architecture

Proin rhoncus quam in turpis auctor, at volutpat ante auctor. Ut id purus ac tortor feugiat lacinia. Etiam ac fringilla leo. Curabitur sit amet turpis mi. Sed rhoncus semper malesuada. Ut ultrices nulla ac dui pellentesque finibus. Vestibulum eget justo quam. Quisque mauris justo, congue vel consequat id, congue sit amet lorem. Ut euismod tortor ut porttitor efficitur. Ut ut nulla tortor.


### Getting started with the Arudino Protobuff Serial library
I have created a C++ Arduino library that solves most of the headache required to read and write Protobuff packets to a serial port on an Arduino. This library can be used to implement a flexible communication system for our robot. We will use is for wireless communication via Xbees.

#### Installing on Linux
To install the Protobuff Serial library, just use git to clone the library and place it in your Arduino libraries folder. Here's an example set of commands that work if you installed the Arduino IDE to /opt/.

``` shell
cd /opt/arduino-1.8.1/libraries
git clone https://github.com/mike-moore/ProtobuffSerial.git
```
