Firstly, this project is an application that uses the Spotify API.
Therefore to proceed, you need to register a developer account.
That link can be found [here](https://developer.spotify.com/dashboard/login).
Once you have an account, you should be greeted with a screen that looks like this: ![](https://i.imgur.com/GZSDMvr.png)

You need to click the button labeled "Create An App" and you will see this pop-up window appear: ![](https://i.imgur.com/mXAp1jE.png)

Fill in the fields as you wish.
Once done, navigate to the pane of the application you just created: ![](https://i.imgur.com/0DwXkAh.png)

After that, you need to note the client id and client secret: ![](https://i.imgur.com/USKuDR7.png)
This information will go into a configuration file and is used by the program.

Go back to the project folder and run the following commands:

```bash
python ./funnel.py --config
```

Once that's done, you need to authenticate:

```bash
python ./funnel.py --authenticate
```
