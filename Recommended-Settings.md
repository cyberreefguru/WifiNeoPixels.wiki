# Recommended Settings

Getting the setting adjusted for any specific routine can be a little challenging.  Below are some recommended settings to get you going - I highly recommend you branch out from there:

* Bounce
  * Clear After = true; sets pixel to offColor before moving on to next one; false leaves entire string set to onColor when complete.
  * Clear End = true; sets string to offColor when complete; false leave entire string set to onColor when complete.
  * On Time = 50; the amount of time the pixels are set to onColor. lower is less time;
  * Off Time = 0; the amount of time the pixels are set to offColor. lower is less time.
  * Bounce Time = On Time; the amount of time the pixels are set to offColor before returning in other direction.

* Cylon
  * FPS = 10-20; How fast the pixels move left to right; higher is faster
  * Fade Time = 10-20; amount of time each pixel spends fading from onColor to Black; higher is longer fade time.
  * On Color - the color to fade; 0 = rainbow.  Hue Update Time required.
  * Hue Update Time = 1-10; Only required for onColor = 0; higher = slower rainbow cycle

* Confetti
  * Hue Update Time = 1; only meaningful when onColor = 0.  Higher means slower hue update time.
  * Duration = 0; determines how long the routine will run in ms
  * Fade By = 15;(somewhere between 10-20 is interesting.  Higher fade faster, lower fades slower.
  * On Color = <any>; 0 = Rainbow; Any reasonable works here but full intensity and saturation works best.
  * On Time = 50; lower = faster "pop" time; higher is longer to "popping"

* Rainbow
  * Hue Update Time = 1-255; lower is faster fade
  * Probability = 0-20; 0=no glitter; 5=occasional; 20 a lot; 200 = all the time - blah.
  * On Color = 0xffffff; glitter color - should be something "bright".
  * On Time = time LEDs are on. Most obvious for glitter as this is the "pop" time.  Hue time is incremented during this cycle.  A large On Time and a large Hue Update Time makes a very long fade time.

* Fading Rainbow
  * On Time = 1; time on before moving to next color.

* Random Flash
  * On Color = <any>; 0 = random
  * Off Color = <any>; something other than black is interesting as a "base" color;
  * On Time = 20-50; Lower = faster.  
  * Off Time = 20-50; Lower = faster; Long off time with short On Time is interesting.

* Wipe
  * Repeat - 1 or 0; 1 only wipes once; 0 will wipe until a new command arrives
  * Clear After - true = sets to off color before going to next pixel - great if you want send a pixel across the string; false = leaves set to on color - great if you want to fill the whole string one by one.
  * Clear End - true sets string to off color at end; false leave string as is. If you use repeat or duration, this should be true or you won't see any change after the first run.
  * On Color = <any>; 
  * Off Color = <any>; non-black makes interesting contrast

* Beats Per Minute
  * Hue Update Time = 1-20; higher is longer between hue updates
  * On Time = 10-20; higher is longer between updates; large number causes flickering

* Juggle
  * On Time = 1-20; Higher is longer between updates
