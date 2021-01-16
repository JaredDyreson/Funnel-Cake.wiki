Firstly, this project is an application that uses the Spotify API.
Therefore to proceed, you need to register a developer account.
That link can be found [here](https://developer.spotify.com/dashboard/login).
Once you have an account, you should be greeted with a screen that looks like this: ![](https://i.imgur.com/GZSDMvr.png)

You need to click the button labeled "Create An App" and you will see this pop-up window appear: ![](https://i.imgur.com/mXAp1jE.png)

Fill in the fields as you wish.
Once done, navigate to the pane of the application you just created: ![](https://i.imgur.com/0DwXkAh.png)

After that, you need to note the client id and client secret: ![](https://i.imgur.com/USKuDR7.png)
This information will go into a configuration file and is used by the program.

For the authentication app to work properly, you need to specify some redirect URI's for Flask.
Add the following in the window you see below:

- http://127.0.0.1:5000/spot/authenticate/authorized
- http://127.0.0.1:5000/spot/authenticate/authorized?next=http://127.0.0.1:5000/
- http://127.0.0.1:5000/spot/authenticate/authorized?next=http%3A%2F%2F127.0.0.1%3A5000%2Fabout
- http://127.0.0.1:5000/spot/authenticate/authorized?next=http%3A%2F%2F127.0.0.1%3A5000%2F

![](https://i.imgur.com/2Z39HcB.png)

Navigate to the releases page and grab the latest FunnelCake driver code and install the module via `pip` using the following command:

```bash
pip install git+https://github.com/JaredDyreson/Funnel-Cake.git
```

After that, you can place the `funnel` "binary" anywhere on your system.
My personal preference is to put it into a scripts folder where you can mantain them yourself, but do as you feel is right.
Running the following commands will then allow you to use the application as intended.

```bash
python funnel --config
python funnel --authenticate
```