With the GPS all hooked up, we can move on to testing it!

This part is super easy - just head on over to the Library section of Particle Build and type "gps" in the search box toward the bottom. Click on the TinyGPS++ library:

![particlebuildlibrary](https://cloud.githubusercontent.com/assets/10930201/14899052/e46c6afa-0d4f-11e6-9612-9704ca78f749.png)

Under the "Files:" section, select the third file, "Fullexample.ino" and then click "Use This Example". You will be taken to the file (so you can edit it), and it will now be included in your "Apps".

Before we can run this, we need to change a few lines. 

1. Comment out (with a //) line 2: `#include <SoftwareSerial.h>`
2. Comment out line 8: `static const int RXPin = 4, TXPin = 3;`
3. Change the baud rate on line 9 from `4800` to `9600`
4. Comment out line 15: `SoftwareSerial ss(RXPin, TXPin);`
5. Change line 20 from `ss.begin(GPSBaud);` to `Serial1.begin(GPSBaud);`
6. Inside of the smartDelay function on line 86, change `while (ss.available())` to `while (Serial1.available())`
7. Change line 87 from `gps.encode(ss.read());` to `gps.encode(Serial1.read());`

If you'd rather just copy-paste, you can use [editedFullExample.ino](https://github.com/InitialState/particle-electron-gps-streamer/blob/master/editedFullExample.ino).

You will also need a way to read the Serial output of the GPS. You can do this with most IDEs (like the Arduino one). I chose to use Atom, or rather, [Particle's IDE based on Github's Atom project](https://www.particle.io/dev).
Like I said, doesn't really matter, but if you don't have a way to monitor serial already, just go ahead and download/install Particle Dev.

Now, go to your edited FullExample.ino and click on the folder icon to save the script, put your Electron in listening mode, and enter this in the command line:

`particle flash --serial firmware.bin`

Hit enter, wait for the lights on the Electron to stop going crazy, and head over to your serial monitor of choice. The script is set to 115200 baud, so be sure you're serial monitor is set to that.

You should start see something similar to this printing:

<img width="955" alt="screen shot 2016-04-28 at 8 57 51 pm" src="https://cloud.githubusercontent.com/assets/10930201/14945733/c79924f6-0fdc-11e6-9a69-e4a88a6202dd.png">

If you're using Adafruit's GPS module, it actually had a status fix LED. If the red LED is blinking faster than once every 15 seconds, then it doesn't have a fix yet, and you'll just see a bunch of asterisks printing.

Once your GPS gets a fix and you see coordinates printing out, you're ready to move on!

[<< Part 3: Circuit Setup](Part-3.-Circuit-Setup) - [Part 4: Streaming to Initial State >>](Part-4.-Streaming-to-Initial-State)