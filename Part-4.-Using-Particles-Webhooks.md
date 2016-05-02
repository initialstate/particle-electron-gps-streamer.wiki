Now for an easy way to tell the Electron where to send our data. Back in the day, you had to use Particle's CLI to create webhooks, too, but now they've built it into their Dashboard!

Go to your [Particle Dashboard](https://dashboard.particle.io/user/) and navigate to the Integrations section.

![screen shot 2016-04-19 at 11 29 02 am](https://cloud.githubusercontent.com/assets/10930201/14946367/e907ac5c-0fe6-11e6-8a59-5013b7c67a58.png)

Select "New Integration" and then "Webhook".

![screen shot 2016-04-19 at 11 29 19 am](https://cloud.githubusercontent.com/assets/10930201/14946428/a228383c-0fe7-11e6-9775-8e0e60f39ab7.png)

Now we need to actually build the webhook. The **Event Name** is what you call inside of your script to use the webhook - I set mine to "sendgps". The **URL** is what address we want our request to go to. To send to Initial State, it needs to be "https://groker.initialstate.com/api/events". Select "POST" from the **Request Type** dropdown, and whatever you decided to call your Electron from the **Device** dropdown.

Click on "Advanced Settings" to reveal more settings.

![screen shot 2016-04-19 at 11 30 24 am](https://cloud.githubusercontent.com/assets/10930201/14946437/ca4b9886-0fe7-11e6-8f8a-4aa4282bc05d.png)

Move down to the next section and leave "None" checked underneath **Send Custom Data**. This is the part where we structure our data to match the format accepted by the Initial State API. Create a parameter called "key" and set it equal to whatever you want your GPS data to be called (this will be the signal name within Initial State). Since I'm only streaming longitude + latitude, I set it to "Coordinates". Create a second parameter called "value" and set it equal to "{{SPARK_EVENT_VALUE}}". This will pass whatever value is in our webhook call inside of the script to the JSON that the webhook creates.

![screen shot 2016-04-19 at 11 31 26 am](https://cloud.githubusercontent.com/assets/10930201/14946487/919deb14-0fe8-11e6-95e2-be79bdebfa26.png)

Skip **HTTP Basic Auth** and go to **HTTP Headers**. Create the first one as "Content-Type" equal to "application/json". The second one is "X-IS-AccessKey" equal to your Initial State access key found [here](https://app.initialstate.com/#/account). Third is "X-IS-BucketKey". This value determines your Bucket Key, which is the hidden reference for this specific data set. I set mine equal to "electronstream". Finally, create "Accept-Version" equal to "0.0.2".

![screen shot 2016-04-19 at 11 32 58 am](https://cloud.githubusercontent.com/assets/10930201/14946569/94c54bd8-0fe9-11e6-93d3-f9cbeea33de4.png)

Scroll down to the very bottom and make sure that under **Include Default Data** "No" is checked and under **Enforce SSL** "Yes" is checked. Create the webhook!

![screen shot 2016-04-19 at 11 33 15 am](https://cloud.githubusercontent.com/assets/10930201/14946732/059f58dc-0fed-11e6-9c48-ad9f2e94956e.png)

You should see a success message and your new webhook!

<img width="868" alt="screen shot 2016-05-01 at 10 40 03 pm" src="https://cloud.githubusercontent.com/assets/10930201/14946772/bf17c20e-0fed-11e6-9e66-683a2cfe4270.png">

If you click on it, it should look like this:

![screen shot 2016-04-19 at 11 34 15 am](https://cloud.githubusercontent.com/assets/10930201/14946802/19fe44fe-0fee-11e6-8f54-9f3c2c291600.png)

Now let's give it a try!

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: The Code >>](Part-4.-The-Code)