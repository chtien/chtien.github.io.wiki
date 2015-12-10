## Access the Raspberry Pi GUI with a Remote Desktop Connection

PuTTY is a great application for accessing the command line in Raspbian from another computer, but you can’t use it to access the Raspbian desktop (GUI). In order to access the Raspbian GUI from another computer, we need to configure it to work with a remote desktop application. This will allow us to access our Raspberry Pi desktop (or the command line) from anywhere as long as we have a computer with an internet connection. 

1. first install a service on the Raspberry Pi called xrdp. Log into your Raspberry Pi with PuTTY, and enter `sudo apt-get install xrdp` to install the xrdp service.

2. Go to your Windows computer, open  “Remote Desktop Connection”, enter your local IP address for your Raspberry Pi connected over WiFi:

![](https://s-media-cache-ak0.pinimg.com/originals/8f/a9/18/8fa9188dc51fd20f0ebb14f4257527ec.png)

Enter your username and password here (username= pi and password= raspberry). Click “Ok” and you will be logged into the Rasbian GUI:

![](http://i1.wp.com/www.circuitbasics.com/wp-content/uploads/2015/01/Remote-Desktop-Desktop.png)

## Configure for Access Outside Your Home Network