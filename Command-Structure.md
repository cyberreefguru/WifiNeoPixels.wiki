# Command Structure, Properties, and Values

The JSON properties are as follows:

    cmd = command.  See below for valid values.
    noc = notify on completion (true=1, false=0)
    rly = relay command (true=1, false=0)
    rn = relay nodes; JSON array of node IDs
    fps = frames per second (0-255)
    udtime = update time (0-255)
    p = pattern (0x00-0ff)
    pl = pattern length (1-8)
    d = duration (0-2^32)
    r = repeat (0-255)
    dir = direction. 0=LEFT|DOWN|IN, 1=RIGHT|UP|OUT
    fb = fade by (0-255)
    pwin = probability (0-255_
    ca = clear after (true=1, false=0)
    ce = clear end (true=1, false=0)
    onc = on color (RGB, 32-bit unsigned integer)
    offc = off color (RGB, 32-bit unsigned integer)
    ont = on time (32-bit unsigned integer)
    offt = off time (32-bit unsigned integer)
    bt = bounce time (32-bit unsigned integer)
    ft = fade time (0-255)
    fi = fade increment (0-255)
    st = status (SUCCESS=0x01 | ERROR = 0x10)
    nid = node index (1-255)
    i = intensity (0-255)
    idx = index (0-255)
    s = show (true=1, false=0)
    uid = unique ID (32-bit unsigned integer)

Match the JSON keys to the variable specified by the C signatures.  The node-red element helps allow in understanding the code.

The values for the command property are below:

    // Basic Functions
    #define CMD_FILL                0x01	// Fills strip with specified color
    #define CMD_FILL_PATTERN        0x02	// Fills strip with specified pattern
    #define CMD_SET_PIXEL			0x03	// Sets specific pixel specified color
    #define CMD_SHOW				0x04	// Shows pixels
    
    // Basic Animations
    #define CMD_PATTERN 			0x11	// Fills with pattern and rotates pattern
    #define CMD_SCROLL			    0x12	// Scrolls pattern across strip
    #define CMD_BOUNCE				0x13 	// Bounces pattern back and forth
    #define CMD_MIDDLE				0x14	// Starts in middle and fills out
    #define CMD_RANDOM_FLASH        0x15	// Randomly flashes pixels
    #define	CMD_FADE				0x16	// Fades pixels
    #define CMD_STROBE				0x17	// Rapid flash pixels
    #define CMD_LIGHTNING			0x18	// Simulates lightning
    #define CMD_STACK				0x19	// Progressively stacks pixels
    #define CMD_FILL_RANDOM			0x1A	// Randomly fills pixels
    #define CMD_WIPE				0x1B	// Wipes a single pixel
    
    // Advanced Functions
    #define CMD_RAINBOW             0x20
    #define CMD_RAINBOW_FADE        0x21
    #define CMD_CONFETTI            0x22
    #define CMD_CYLON               0x23
    #define CMD_BPM                 0x24
    #define CMD_JUGGLE              0x25
    
    // Administrative Functions
    #define CMD_SET_INTENSITY		0x32

    // Other "commands"
    #define CMD_COMPLETE			0x5E
    #define CMD_ERROR               0x5F
    
    // Error codes
    #define STATUS_SUCCESS			0x01
    #define STATUS_ERROR			0x10

