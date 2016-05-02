Grab the sketch called [electrongps.ino](https://github.com/InitialState/particle-electron-gps-streamer/blob/master/electrongps.ino) from the repo.

This sketch is just adapted from the FullExample inside of the TinyGPS++ library. Webhook calling happens on Line 93 after doing some formatting of the latitude and longitude. 

You shouldn't need to edit anything in this script unless you want to change the one minute between readings (line 96) or you named your webhook something different than "sendgps" (line 93).

Save as firmware.bin, put your Electron in listening mode, and run `particle flash --serial firmware.bin` in the terminal.

> Note: The TinyGPS library does something weird when there isn't valid location data that makes it very difficult to keep it from reporting the coordinates 0.00000,0.00000. Because those coordinates are valid, they mess up the first point on the map in the dashboard. This can be filtered out using the [timeline](http://support.initialstate.com/knowledgebase/articles/716787-tiles-timeline), but if anyone figures out how to keep it from streaming altogether, let me know!

[<< Part 4: Using Particle's Webhooks](Part-4.-Using-Particles-Webhooks) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)