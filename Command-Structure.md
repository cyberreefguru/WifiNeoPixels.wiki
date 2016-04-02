# Command Structure, Properties, and Values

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
