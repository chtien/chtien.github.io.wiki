### Remote Raspbery Pi via LAN cable with VNC server



1. Install VNC server:

`Sudo apt-get install tightvncserver`

2. Install  xrdb

`Sudo apt-get install xrdp`

3. Create server on terminal

`vncserver :1`

`Type password:`

`Verify password:`

4. On Window launch [VNC-viewer](https://www.realvnc.com/download/viewer/) to remote Raspberry Pi

Check Rasp Pi IP: `ifconfig`