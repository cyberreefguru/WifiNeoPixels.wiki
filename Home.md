# Introduction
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

`crg/led/all`
`crg/led/node/x` - where "x" is the node number

You can have up to 255 nodes.  Commands sent to the "all" channel are acted upon by all listening nodes.  Commands send to the "node" channel are only acted upon by the "receiving" node.

The IP address of the MQTT server, SSID and password for WIFI, and node ID are set using a serial console accessible via USB.  The console is 115.2K/8/N/1.

## JSON

The JSON properties are as follows:

> `#define	KEY_CMD						"cmd"`
> `#define KEY_NOTIFY_ON_COMPLETE		"noc"`
> `#define KEY_RELAY					"rly"`
> `#define KEY_RELAY_NODES				"rn"`
> `#define KEY_FPS						"fps"`
> `#define KEY_UPDATE_TIME				"udtime"`
> `#define KEY_PATTERN					"p"`
> `#define KEY_PATTERN_LENGTH			"pl"`
> `#define KEY_DURATION				"d"`
> `#define KEY_REPEAT					"r"`
> `#define KEY_DIRECTION				"dir"`
> `#define KEY_FADE_BY					"fb"`
> `#define KEY_PROBABILITY				"pwin"`
> `#define KEY_CLEAR_AFTER				"ca"`
> `#define KEY_CLEAR_END				"ce"`
> `#define KEY_ON_COLOR				"onc"`
> `#define KEY_OFF_COLOR				"offc"`
> `#define KEY_ON_TIME					"ont"`
> `#define KEY_OFF_TIME				"offt"`
> `#define KEY_BOUNCE_TIME				"bt"`
> `#define KEY_FADE_TIME				"ft"`
> `#define KEY_FADE_INCREMENT			"fi"`
> `#define KEY_STATUS					"st"`
> `#define KEY_NODE_ID					"nid"`
> `#define KEY_INTENSITY				"i"`
> `#define KEY_INDEX					"idx"`
> `#define KEY_SHOW					"s"`
> `#define KEY_UNIQUE_ID				"uid"`



