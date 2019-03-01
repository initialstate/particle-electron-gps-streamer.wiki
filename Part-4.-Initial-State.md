We want to stream all of our GPS data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. Our data needs a destination. We will use Initial State as that destination.

### Step 1: Register for Initial State Account
Go to [https://iot.app.initialstate.com](https://iot.app.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Particle%20Electron%20GPS%20-%20%5BSU%5D%20-%20sign%20up) and sign in or create a new account.

### Step 2: Access Keys
In order to associate the data you're sending with your Initial State account, you need a unique access key. Your Initial State account access key is a long series of letters and numbers. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

### Step 3: Profit
With your access key on hand, you are now ready to start streaming real data from your Particle Electron!

[<< Part 4: Streaming to Initial State](Part-4.-Streaming-to-Initial-State) - [Part 4: Using Particle's Webhooks >>](Part-4.-Using-Particles-Webhooks)