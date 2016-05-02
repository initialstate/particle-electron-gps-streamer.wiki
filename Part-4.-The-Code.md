Grab the sketch called [electrongps.ino](https://github.com/InitialState/particle-electron-gps-streamer/blob/master/electrongps.ino) from the repo.

This sketch is just adapted from the FullExample inside of the TinyGPS++ library. Webhook calling happens on Line 93 after doing some formatting of the latitude and longitude. 

You shouldn't need to edit anything in this script unless you want to change the one minute between readings (line 96) or you named your webhook something different than "sendgps" (line 93).

Save as firmware.bin, put your Electron in listening mode, and run `particle flash --serial firmware.bin` in the terminal.

[<< Part 4: Using Particle's Webhooks](Part-4.-Using-Particles-Webhooks) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)