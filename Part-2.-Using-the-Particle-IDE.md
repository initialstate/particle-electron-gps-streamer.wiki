Particle has its very own web-based IDE called Particle Build. The IDE is useful because you can access a whole host of libraries, compile in the cloud, and (this will be important later) download your code as a "firmware.bin" file. You can [read Particle's docs on Build here](https://docs.particle.io/guide/getting-started/build/electron/).

You can also update your device's firmware over-the-air once you've connected your device to your Particle Build account. For cost reasons, we won't be doing this with the Electron, but it would be very useful for a WiFi board like the [Photon](https://store.particle.io/?utm_source=homesite&utm_medium=Nav&utm_campaign=TopMenu).

Now, go to [build.particle.io](build.particle.io) and create an account. **This is separate from your Particle account.** If you want to connect your device (which isn't exactly necessary since we won't be updating over-the-air, but I still liked doing it just in case), make sure your electron is connected to the cloud (breathing cyan), click on the devices icon, click "Add New Device", and enter your device number.

![particlebuilddevices](https://cloud.githubusercontent.com/assets/10930201/14869077/d0aff022-0c96-11e6-925f-7791fee44463.png)

Now go back to the code section (the "<>" icon). It's time to run our first app!

You'll notice that underneath the part where you can start your own code, there is a list of examples. Select #1 - Blink an LED:

![particleblinkled](https://cloud.githubusercontent.com/assets/10930201/14869722/e4f1b062-0c9a-11e6-99db-0e0802bbe245.png)

If you've ever messed with Arduino before, this code style will look familiar - hello C. This example will blink an onboard LED on the Electron. It will also blink an LED connected to D0, but we're not going to mess with that.

Lesson #1 about uploading code to your Electron: DON'T DO IT THROUGH THE CLOUD. While you can do this, it will get expensive fast on the Particle data plan. They're very good about warning you whenever you might be trying to send a large amount of data.

To get around this, we need to use Particle's CLI and a Serial USB connection. So plug your board into your computer if you haven't already, and open your terminal. You can follow Particle's super detailed instructions [here](https://docs.particle.io/guide/tools-and-features/cli/electron/), but I'm going to go over the gist of it.

1. Make sure you have node.js installed (you probably do)
2. Install the CLI by entering this into the command line:

    `npm install -g particle-cli`

    `particle login`

You should be prompted for your Particle username and password - be sure to use the ones for your dashboard and _not_ for Particle Build!

Alrighty, now go back to the Particle Build window and make sure you hit the big blue "Use This App" button underneath "Blink an LED". 

To flash our Electron over Serial we need to download the firmware.bin file from the Build IDE. To do this, click on the folder icon to save:

![particlebuildsave](https://cloud.githubusercontent.com/assets/10930201/14894392/0a2ee46e-0d39-11e6-9625-455945041063.png)

Where you save the file needs to be somewhere you can navigate to inside of the terminal. I'm lazy and just saved it in my home directory since that's where my terminal defaults to anywho.

Now to flash over serial!

Your Electron needs to be in listening mode, which can be achieved by holding the MODE button (clearly labelled on the Electron) down for 3 seconds until the LED begins blinking blue, as demonstrated by this beautiful illustration from Particle:

![particlelisteningmode](https://cloud.githubusercontent.com/assets/10930201/14894722/a99381a8-0d3a-11e6-92b5-dff8cf4129e3.gif)

Go to the command line and make sure you're in the same folder you saved firmware.bin to. Now enter:

`particle flash --serial firmware.bin`

You'll see a message reminding you to put your device in listening mode. Since it already is, just hit Enter. 

If you see the message "Flash success!", congratulations! You just flashed your Electron! You should notice a new LED on the board is now blinking.

[<< Part 2: Connecting to the Particle cloud](Part-2.-Connecting-to-the-Particle-Cloud) - [Part 3: Adding the GPS >>](Part-3.-Adding-the-GPS)