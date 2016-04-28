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