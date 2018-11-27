Head over to [Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Particle%20Electron%20GPS%20-%20%5BSU%5D%20-%20webpage). In order to expose the events that we've sent, we need to create a bucket that is associated with the Bucket Key we used for our webhook.

Click on the +cloud icon at the top of the Bucket Shelf on the left. Name your bucket whatever you'd like to see it as and check the "Configure Endpoint Keys" box to reveal the Bucket Key option. Change the randomly generated Bucket Key to the same one you used in the webhook ("electronstream" if you copied me). _Then click the Create button at the bottom of the shelf._

<p align="center">
<img width="420" alt="triggersetup1" src="https://cloud.githubusercontent.com/assets/10930201/14947043/3c78ee68-0ff2-11e6-9e7b-5a097fe895da.png">
</p>

You should see your streaming Particle events start popping up! The tile should automatically know that it's location data and default to a map!

Here is a dashboard showing my trips to work and the dentist on the same map:

![screen shot 2016-04-27 at 4 24 20 pm](https://cloud.githubusercontent.com/assets/10930201/14947192/eeb0a9b6-0ff4-11e6-8558-895ed35b36e3.png)

You can read more about how to configure, resize, rename, move, plot multiple signals, and more [here](https://support.initialstate.com/hc/en-us/articles/360002665692-Introduction-to-Tiles?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Particle%20Electron%20GPS%20-%20%5BFUS%5D%20-%20Tiles%20Support).

Wasn't that easy? And the Electron has a battery and everything! I didn't even use a quarter of my 1 MB streaming these two trips (which was about an hour of travel time).

[<< Part 4: The Code](Part-4.-The-Code)