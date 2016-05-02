Head over to [Initial State](https://initialstate.com/app). In order to expose the events that we've sent, we need to create a bucket that is associated with the Bucket Key we used for our webhook.

Click on the +cloud icon at the top of the Bucket Shelf on the left. Name your bucket whatever you'd like to see it as and check the "Configure Endpoint Keys" box to reveal the Bucket Key option. Change the randomly generated Bucket Key to the same one you used in the webhook ("electronstream" if you copied me). _Then click the Create button at the bottom of the shelf._

You should see your streaming Particle events start popping up! The tile should automatically know that it's location data and default to a map!

Here is a dashboard showing my trips to work and the dentist on the same map:

![screen shot 2016-04-27 at 4 24 20 pm](https://cloud.githubusercontent.com/assets/10930201/14947192/eeb0a9b6-0ff4-11e6-8558-895ed35b36e3.png)

You can read more about how to configure, resize, rename, move, plot multiple signals, and more here.