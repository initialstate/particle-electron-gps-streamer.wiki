When you get to [particle.io/start](particle.io/start), you'll be told to select the device you have. Choose the "Electron" in the middle.

You'll be taken to the Particle docs, which are very extensive and useful. For the time being though, you just want to find the link that says [SETUP MY ELECTRON](https://setup.particle.io/). Follow that link to a page that will ask you to sign up for a Particle account. You need to do this so that you can associate your device with the Particle cloud and activate your SIM card.

![particlesetup](https://cloud.githubusercontent.com/assets/10930201/14685388/0adcc2e0-06fa-11e6-98dd-5f23698ba858.png)

Once you've created an account, select "SETUP AN ELECTRON W/SIM CARD" and click next. You'll see a page that says "Let's setup your Electron!" Just click next again.

You'll be prompted to enter your SIM card ICCID. This can be found on both the SIM card and the business card-sized piece of plastic it came attached to.

Now it's time to actually plug stuff in! Follow the nicely illustrated steps on the next page (you'll have to remove the Electron from the breadboard to get the SIM card in).

![](https://cloud.githubusercontent.com/assets/10930201/14687910/71e47536-0705-11e6-9ac2-08b81d1ecbed.png)

> Note: You need to have the battery plugged in whenever you connect the Electron to your computer via USB to program it. This is also how you charge the battery!

Once you plug the Electron into your laptop via the USB cable, lights will start flashing. Once there is a single "breathing" cyan LED, you'll know that the board is connected to the Particle cloud!

You should now be taken to the Particle dashboard, where you will be asked to setup a payment method for Particle's cellular data plan.

This is worth talking about a little because 1. This is one of the cheapest data plans I've ever seen and 2. This is designed for tiny IoT devices sending tiny data packets.

First off, let me reiterate "cheap". I went into AT&T to get a SIM card for another project and not only would they only sell me a 30 GB plan (which is way more data than I could _ever_ use with an IoT device), the 30 GB expired in a month **and cost me $60**. You read that right. $60 for data _that would expire_.

**_Particle's data plan costs $2.99/month for a base 1 MB_**. And for each extra MB, it's only $0.99.

1 MB may not seem like a lot, but when your device is just sending small strings of text 1 MB will get you pretty far. In fact, I only used 0.25 MB for both testing _and_ running this project, and I had the GPS streaming for about an hour!

Getting the Electron would almost be worth it just to get your hands on the Particle SIM card and data plan. I never plan on using a different SIM card for an IoT project ever again.

You can read more about Particle's data plan [here](https://docs.particle.io/guide/getting-started/start/electron/#billing-for-electron).

Now that we're all powered on and connected, let's take a look at programming the Electron.

[<< Part 2: Unboxing your Electron](Part-2.-Unboxing-your-Electron) - [Part 2: Using the Particle IDE >>](Part-2.-Using-the-Particle-IDE)