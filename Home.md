# Introduction
Hello.  Welcome to the WIKI for the Node MCU LED Client.  This software allows you to control a strip/string of LEDs using JSON.

# API
The client accepts the following commands:

#define CMD_FILL                0x01	// Fills strip with specified color
#define CMD_FILL_PATTERN        0x02	// Fills strip with specified pattern
#define CMD_SET_PIXEL		0x03	// Sets specific pixel specified color
#define CMD_SHOW		0x04	// Shows pixels

// Basic Animations
#define CMD_PATTERN 		0x11	// Fills with pattern and rotates pattern
#define CMD_SCROLL		0x12	// Scrolls pattern across strip
#define CMD_BOUNCE		0x13 	// Bounces pattern back and forth
#define CMD_MIDDLE		0x14	// Starts in middle and fills out
#define CMD_RANDOM_FLASH        0x15	// Randomly flashes pixels
#define	CMD_FADE		0x16	// Fades pixels
#define CMD_STROBE		0x17	// Rapid flash pixels
#define CMD_LIGHTNING		0x18	// Simulates lightning
#define CMD_STACK		0x19	// Progressively stacks pixels
#define CMD_FILL_RANDOM		0x1A	// Randomly fills pixels

// Advanced Functions
#define CMD_RAINBOW             0x20
#define CMD_RAINBOW_FADE        0x21
#define CMD_CONFETTI            0x22
#define CMD_CYLON               0x23
#define CMD_BPM                 0x24
#define CMD_JUGGLE              0x25

// Administrative Functions
#define CMD_SET_FPS             0x30
#define CMD_SET_HUE_UPDATE_TIME   0x31
#define CMD_SET_INTENSITY	  0x32






