# WIFI Neopixel Client

Hello.  Welcome to the WIKI for the Node MCU LED Client.  This software allows you to control a strip/string of LEDs using JSON.

# API
The client accepts the following commands:

	void setPixel(int16_t index, CRGB color, uint8_t show);
    void fill(CRGB color, uint8_t show);
    void fillPattern(uint8_t pattern, CRGB onColor, CRGB offColor);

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

    void rainbow(uint32_t duration, uint8_t glitterProbability, CRGB glitterColor, uint8_t fps);
    void rainbowFade(uint32_t duration, uint8_t fps);
	void confetti(uint32_t duration, CRGB color, uint8_t fadeBy, uint8_t fps);
	void cylon(uint16_t repeat, uint32_t duration, CRGB color, uint32_t fadeTime, uint8_t fps);
	void bpm(uint32_t duration, uint8_t fps);
	void juggle(uint32_t duration, uint8_t fps);

## How to Send Commands
Commands are sent to the client via jSON using an MQTT channel.  Each client is registered with the MQTT server and subscribed to the following channels:

    crg/led/all
    crg/led/node/x - where "x" is the node number

You can have up to 255 nodes.  Commands sent to the "all" channel are acted upon by all listening nodes.  Commands send to the "node" channel are only acted upon by the "receiving" node.

The IP address of the MQTT server, SSID and password for WIFI, and node ID are set using a serial console accessible via USB.  The console is 115.2K/8/N/1.

## JSON

The JSON properties are as follows:

    cmd = command
    noc = notify on completion
    rly = relay (yes=1, no=0)
    rn = relay nodes; JSON array of node IDs
    fps = frames per second (0-255)
    udtime = update time
    p = pattern (0-255)
    pl = pattern length (1-8)
    d = duration (0-2^32)
    r = repeat (0-255)
    dir = direction. 0=LEFT, 1=RIGHT
    fb = fade by (0-255)
    pwin = probability
    ca = clear after
    ce = clear end
    onc = on color
    offc = off color
    ont = on time
    offt = off time
    bt = bounce time
    ft = fade time
    fi = fade increment
    st = status
    nid = node index
    i = intensity
    idx = index
    s = show
    uid = unique ID

Match the JSON keys to the variable specified by the C signatures.  The node-red element helps allow in understanding the code.
