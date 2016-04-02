# WIFI Neopixel Client

Hello.  Welcome to the WIKI for the Node MCU LED Client.  This software allows you to control a strip/string of LEDs using JSON.

# Prerequisites

You will need:

* [Fast LED](http://fastled.io)
* [Arduino JSON](https://github.com/bblanchon/ArduinoJson)
* [MQTT Arduino Client](http://pubsubclient.knolleary.net)

You will also need an MQTT Server like [mosquitto](http://www.mosquitto.org)

# Hardware

The software has only been tested with [Node MCU](http://www.nodemcu/index_en.html).  Other ESP8266 boards will likely work, but I don't have them to test.  If you have success, please report back.

You can power between 10-20 LEDs from normal USB port for testing.  Anything more requires an external power supply.  +5 can be provided to "vin" and run to the LEDs.

The data stream is on `D8` of the Node MCU board.  This is changeable in the source code if required

# Compiling
The software can be easily compiled using Eclipse and the Arduino plug-in.  Clone the repository, import the project to Eclipse, add the required libraries (FastLED, Arduino JSON, and MQTT Arduino), and click compile.

Some day when I'm adventurous, I will fully document the process for setting up Eclipse and compiling, but for now YMMV.

# Configuring
Out of the box, the client is filled with default information.  You will need to configure the client to get on your WIFI and connect to your MQTT server. To configure the client, connect the Node MCU to your computer via a USB cable.  Launch your favorite serial control, and connect using 155.2K baud, 8/N/1 settings.  Press return and you should see the menu.

    COMMAND MODE:
    C - Change Node ID
    L - Number of LEDs
    I - Change Server IP
    S - Change SSID
    P - Change Password
    D - Dump Configuration
    E - Save to Flash
    Q - Quit

The setup menu options should be self explanatory.  If you need help, well, find a different hobby ;)

**NOTE:** Please make sure you save the configuration to flash before exiting.  Otherwise, all your changes will be lost.

**NOTE:** I could not get the chip to reliably reset after configuration, so it locks up with a rapidly flashing LED until the power is cycled.  This guarantees a clean reset.  So, cycle power after you are done changing settings.  

# Commands

## Channels
Commands are sent to the client via an MQTT channel. Please see the instructions on the [Mosquitto](http://www.mosquitto.org) website for setting up MQTT if you don't already have one.

Each client is registers with the MQTT server upon power up and subscribes to the following channels:

    crg/led/all - all nodes accept and respond to commands sent to this channel
    crg/led/node/x - where "x" is the node ID; only the node with this node ID will respond to the command
    crg/led/resp/x - where "x" is the node ID; only the node with this node ID will publish to this channel
    crg/led/reg - sends a message to this channel when powered up and ready to receive messages

You can have up to 255 nodes, though it hasn't been tested with that many.

## Command Syntax

Commands are JSON formatted [strings](https://github.com/cyberreefguru/WifiNeoPixels/wiki/Command-Structure).  The detailed JSON properties are described in detail [here](https://github.com/cyberreefguru/WifiNeoPixels/wiki/Command-Structure). Simply provide a key and value for each required property and send the command.  Here are some examples:

* Fills string with blue and notifies when complete:
`{"cmd":1,"uid":79085949,"noc":1,"rly":0,"s":0,"idx":0,"p":1,"pl":NaN,"d":0,"r":0,"dir":0,"fb":200,"pwin":0,"ca":0,"ce":0,"onc":255,"offc":0,"ont":250,"offt":250,"bt":250,"ft":250,"fi":25,"fps":120,"udtime":20,"i":200}`

* Rotates Blue and White Pattern
`{"cmd":17,"uid":16435621,"noc":0,"rly":0,"s":0,"idx":0,"p":51,"pl":NaN,"d":0,"r":0,"dir":1,"fb":200,"pwin":0,"ca":0,"ce":0,"onc":16777215,"offc":255,"ont":400,"offt":400,"bt":250,"ft":250,"fi":25,"fps":120,"udtime":20,"i":200}`

* Bounces Single Magenta Pixel Left and Right
`{"cmd":19,"uid":6207982,"noc":0,"rly":0,"s":0,"idx":0,"p":129,"pl":1,"d":0,"r":0,"dir":1,"fb":5,"pwin":0,"ca":1,"ce":1,"onc":16711935,"offc":0,"ont":50,"offt":0,"bt":50,"ft":250,"fi":25,"fps":120,"udtime":20,"i":200}`

* Red Confetti (Popping LEDs with fade out)
`{"cmd":34,"uid":31741528,"noc":0,"rly":0,"s":0,"idx":0,"p":0,"pl":NaN,"d":0,"r":0,"dir":0,"fb":15,"pwin":80,"ca":0,"ce":0,"onc":16711680,"offc":0,"ont":50,"offt":250,"bt":250,"ft":250,"fi":25,"fps":20,"udtime":1,"i":200}`

I have created a Node Red [node](https://github.com/cyberreefguru/node-red/tree/master/nodes/node-red-contrib-led-animator) node that can send all commands with all the parameters.  By manipulating the values, you can get some very interesting effects. See recommended command values [here](https://github.com/cyberreefguru/WifiNeoPixels/wiki/Recommended-Settings).

## How to Send Commands

To send commands to all nodes at the same time, publish a command string to the `crg/led/all` channel.

To send commands to a specific node, publish a command string to the `crg/led/node/x` channel, where x is the node you wan to receive the command.

If you send, Notify on Complete, the node will respond with a response string on the `crg/led/resp/x` channel, where x is the node you sent the command to.

The response string will have the following variables set:
* cmd = CMD_COMPLETE (0x5E)
* nid = the node's node ID
* uid = unique ID sent with the original command; you can use this to associate completion messages with command messages.
* st = status of command; STATUS_SUCCESS (0x01) | STATUS_ERROR (0x10)

## Command Basics

Each command has its own input variables, but most commands have a base set of variables.  Specifically, things like duration and repeat can be set for most commands, as can relay and notify on complete.  

* Notify On Complete = true | false; when the command is complete, sends a message to the node's response channel
* Duration = 0-2^32; the amount of time to run specified in milliseconds
* Repeat = 0-256; the number of times to repeat the sequence.

If duration and repeat are both set, the first one to expire will end the command.  If neither are set, the command will run until a new command is issued.

Relay allows any node to "forward" the command to another node.  The relay property is a comma delimited list of node IDs.  The receiving node will execute the command and then send the command to the next node in the list.  This allows chaining effects across a wide array of nodes with a single command. 

**NOTE:** You should set a repeat or duration value when relaying commands.  Without a defined "end" to the command, the node will wait until a new command is received before relaying to the next node.  This maybe desirable or not depending on what you are trying to accomplish.

## Recommended Settings

The [recommended](https://github.com/cyberreefguru/WifiNeoPixels/wiki/Recommended-Settings) settings for some of the functions can be found here.

# API
The client accepts the following commands:

	void setPixel(int16_t index, CRGB color, uint8_t show);
    void fill(CRGB color, uint8_t show);
    void fillPattern(uint8_t pattern, CRGB onColor, CRGB offColor);

    void wipe(uint16_t repeat, uint32_t duration, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime, uint8_t clearAfter, uint8_t clearEnd);
    void rotatePattern(uint16_t repeat, uint32_t duration, uint8_t pattern, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime);
    void scrollPattern(uint16_t repeat, uint32_t duration, uint8_t pattern, uint8_t patternLength, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime, uint8_t clearAfter, uint8_t clearEnd);
    void bounce(uint16_t repeat, uint32_t duration, uint8_t pattern, uint8_t patternLength, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime, uint32_t bounceTime, uint8_t clearAfter, uint8_t clearEnd);
    void middle(uint16_t repeat, uint32_t duration, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime, uint8_t clearAfter, uint8_t clearEnd);
    void randomFlash(uint16_t repeat, uint32_t duration, uint32_t onTime, uint32_t offTime, CRGB onColor, CRGB offColor);
    void fade(uint8_t direction, uint8_t fadeIncrement, uint32_t time, CRGB color);
    void strobe(uint16_t repeat, uint32_t duration, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime );
    void lightning(uint16_t repeat, uint32_t duration, CRGB onColor, CRGB offColor);

    void stack(uint16_t repeat, uint32_t duration, uint8_t direction, CRGB onColor, CRGB offColor, uint32_t onTime, uint8_t clearEnd);
    void fillRandom(uint16_t repeat, uint32_t duration, CRGB onColor, CRGB offColor, uint32_t onTime, uint32_t offTime, uint8_t clearAfter, uint8_t clearEnd);

    void rainbow(uint32_t duration, uint8_t glitterProbability, CRGB glitterColor, uint32_t onTime, uint8_t hueUpdateTime);
    void rainbowFade(uint32_t duration, uint32_t onTime);
	void confetti(uint32_t duration, CRGB color, uint8_t fadeBy, uint32_t onTime, uint8_t hueUpdateTime);
	void cylon(uint16_t repeat, uint32_t duration, CRGB color, uint32_t fadeTime, uint8_t fps, uint8_t hueUpdateTime);
	void bpm(uint32_t duration, uint32_t onTime, uint8_t hueUpdateTime);
	void juggle(uint32_t duration, uint32_t onTime );