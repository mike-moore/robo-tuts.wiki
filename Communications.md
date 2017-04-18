![logo](https://raw.githubusercontent.com/wiki/mike-moore/robo-tuts/images/CommLogo.png)


## Talking to robots

Introduction to communication systems. Highlight the importance of communication systems. Allows us to get data from the robot remotely. Command it remotely. Etc

Examples of communication systems. Wired, wireless, serial, etc.

Importance of flexibility in communication system design. The data that will be sent and received will often change and grow as the design of your robot advances. Example. With that in mind, it's important to design a communications system that can accommodate these types of changes. This tutorial will show one approach of implementing a flexible communications system architecture using an Arduino, Xbees, and Google's protocol buffers.

## Simple communication protocol

Our goal for this tutorial is to be able to send and receive data to/from our robot over a wireless channel. This will enable us to later separate our control logic into low and high rate processes. We will do the more CPU intensive control logic on a PC. The lower level motor control and signal processing will be performed on the Arduino. The two control processes will use the wireless channel to share state information and commands. Our goal is to end up with a communication system that is very flexible and will easily allow for the addition of new data to the command and telemetry packets. As stated earlier, we will use a pair of Xbee radios, an Arduino, and Google's protocol buffer library to build our system.

Here's a simplified block diagram to illustrate where we are going.

![commarch](https://raw.githubusercontent.com/wiki/mike-moore/robo-tuts/images/ProtoWiCommArch.png)

Here's a picture of the actual hardware connections.

TBD

### Getting started with Protobufs

Our communication system will utilize Google's protocol buffer library. This library is extremely useful for building flexible communication protocols. This tutorial is not intended to be an in-depth lesson on Google's protocol buffer library. Instead, this tutorial will focus on one particular use-case for the library. This tutorial will only cover basic installation and usage of the protobuf compiler. It is highly recommended that you do some background reading on this library. Links are provided below.

Useful Links
  - https://github.com/google/protobuf/releases/tag/v2.5.0
  - https://developers.google.com/protocol-buffers/docs/overview
  - https://developers.google.com/protocol-buffers/docs/pythontutorial

### Installation of Protobuf
The following instructions were tested on Ubuntu 16.04. Our communication system was built using version 2.5.0 of protocol buffers. 

#### Installing Protobuf Compiler 
Use the following steps first in order to install the protobuf compiler:

``` shell
$ mkdir ~/protobuf
$ cd ~/protobuf
$ wget https://github.com/google/protobuf/releases/download/v2.5.0/protobuf-2.5.0.tar.gz
$ tar -xvf protobuf-2.5.0.tar.gz
$ cd protobuf-2.5.0
$ ./configure
$ make
$ sudo make install
```
The protobuf compiler should now be installed. You can use the following command to verify the installation:

``` shell
$ protoc --version
>> libprotoc 2.5.0
```
The installation was successful if the above command returns libprotoc 2.5.0. The next step is to install the protobuf Python support modules.

#### Installing the Protobuf Python modules

You should be in your protobuf-2.5.0 folder when running the following commands:

``` shell
$ cd python/
$ python setup.py build
$ python setup.py test
$ python setup.py install
```

You can test the installation of the Python support modules by running the following commands:

``` shell
$ python
Python 2.7.12 (default, Nov 19 2016, 06:48:10) 
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import google.protobuf
>>> 
```

All is working if the above import works without error. It is now safe to clean up the build directory:

``` shell
$ rm -rf ~/protobuf
```

#### A note on Nanopb
The Arduino side of our communication system relies on nanopb. This is a lightweight C implementation of Google's protocol buffers. This is used because the full C++ implementation of protocol buffers is too memory intensive to run on an Arduino. Nanopb fits the bill nicely. The source code for nanopb is checked into the Proto-Wi Github repository. This means that there are no further installation steps for nanopb. You can find out more information here https://github.com/nanopb/nanopb

#### Using protobuf for our robot
Run the following commands to check that protocol buffers can be used to generate interface code for our robot.

``` shell
$ git clone https://github.com/mike-moore/Proto-Wi
$ cd Proto-Wi/PacketDefinitions/
$ make

>> protoc --plugin=protoc-gen-nanopb=/users/mmmoore2/protobuf/Proto-Wi/Arduino/ProtoWi/nanopb/generator/protoc-gen-nanopb --nanopb_out=../Arduino/ProtoWi comm_packet.proto
python ParseCmdDefines.py
protoc --python_out=../Python/ comm_packet.proto

```
#### What just happened?

The make command used above called both the protoc compiler and the nano-pb wrapper of the protoc compiler. The compilers auto-generate interface code that can be used to encode and decode our custom communication protocol. We will get into this in more detail in the coming sections of this tutorial. It is enough, at this time, to know that if you make changes to our robot's communications interface (if you modify the .proto file), you must run the make command in order to regenerate that encoding/decoding auto-code. Type git status to see what changed when you ran the make command:

``` shell
[PacketDefinitions/417]: git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   ../Arduino/ProtoWi/comm_packet.pb.c
	modified:   ../Arduino/ProtoWi/comm_packet.pb.h
	modified:   ../Python/comm_packet_pb2.py
```

The files listed above contain Python and C code that provide the encode/decode API for our communication protocol. The C code is compiled on the Arduino side, and the Python code runs on the PC side of the channel.

### Defining the communication packet

One of the first tasks in designing a communication system is deciding on the type of information that needs to be exchanged over the communication channel. It is also important to think about how rapidly this data needs to be exchanged between our two control processes. We may not know the exact answers to these questions yet, but we will make an educated guess for now, and be sure to implement a flexible architecture to accommodate the changes that we know will come as we progress with the implementation of our robot.

Here's a screenshot of a robot interface definition file that we can use to get started. You will notice that this file is given a .proto file extension. It also contains some strange syntax. This is your first introduction to a protocol buffer .proto file. This file is used by Goggle's protocol buffer library in order to generate encoding/decoding Python and C glue code that will enable a flexible interface definition between our two control processes.

![commpacket](https://raw.githubusercontent.com/wiki/mike-moore/robo-tuts/images/CommPacketDefinition.png)

This file defines two message structures -- a CommandPacket and a TelemetryPacket. The CommandPacket encapsulates the information that is sent from the PC to the Arduino. The TelemetryPacket contains the information that is sent from the Arduino to the PC. Refer to the architecture diagram above. Another important thing to note is the distinction between required and optional fields. Required fields will be sent in every single communication transaction over the channel. Optional fields are sent optionally -- that is to say that they may or may not be present in any given individual transaction over the channel. The next two sections will take a closer look at each packet.


### The robot command packet
We want our robot to accept and navigate to a series of way-points. To achieve this goal, one of the first things we should add to our command packet is a way-point command. A way-point command is a message structure itself. A way-point command will contain a Name, Heading, and Distance. Every way-point must have these three fields, hence the use of the required identifier. If a user of our communication system attempts to send a way-point command where a Name, Heading, or Distance is not specified, our communication system will throw an exception.

In addition to a way-point command, we also want to be able to send some general purpose commands. Perhaps we want to be able to request the name of the way-point the robot is currently navigating. Maybe we'd like to send an emergency stop command. At this point we don't need to concern ourselves with exactly what kinds of commands we'd like to send. It's enough to be aware that we expect some growth in the exact commands that we will be able to send in our final implementation. For now, we can use a repeated field of IdValuePairs. The IdValuePairs message type is simply a general purpose Key/Value pair. The Key is required, the value is not. We will see later how this message structure can be used for a general purpose command and telemetry data type. Finally, notice that all fields within our command packet are actually optional (repeated fields are always optional within Protobuf). In our design, it is possible to send an empty command packet. The Arduino will always respond to any command packet by sending back a telemetry packet.

### The robot telemetry packet
A quick glance at the telemetry packet definition in comm_packet.proto will immediately reveal a key difference between the telemetry and commands for our robot. Our telemetry packet has two required fields: MeasuredHeading and MeasuredDistance. These fields will eventually be populated by the magnetometer and distance sensors on our robot. Every telemetry packet sent from the robot will contain these fields. Finally, like the CommandPacket, the telemetry packet contains a repeated field of Key/Value pairs. This allows for future growth in optional telemetry types.


### The protocol buffer options file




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
I have created a C++ Arduino library that solves most of the headache required to read and write Protobuff packets to a serial port on an Arduino. This library can be used to implement a flexible communication system for our robot. We will use it for wireless communication via Xbees.

#### Installing on Linux
To install the Protobuff Serial library, just use git to clone the library and place it in your Arduino libraries folder. Here's an example set of commands that work if you installed the Arduino IDE to /opt/.

``` shell
cd /opt/arduino-1.8.1/libraries
git clone https://github.com/mike-moore/ProtobuffSerial.git
```
