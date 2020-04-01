VNC is useful if you want to develop pure data patches on your Norns


## setting up Vncserver (one-off) 

on norns:
````
sudo apt-get install realvnc-vnc-server jwm
````

then you can create a small bash script
`~/sidekick/System/startvnc.sh`

contents of ~/sidekick/System/startvnc.sh
````
vncserver
````

you can now use, startvnc on norns menu, when you need to use VNC clients
(this will also work on std norns, as we are not using raspi-config)


## using VNC
you need a (I recommend use realvnc) vnc client on mac/pc


on your desktop/laptop:
- start vnc client
- connect to norns.local:5901

(don't worry about warnings of insecure connections... this is all over your own local private network ;) )

### getting Pure Data to launch on your desktop/laptop screen

ok,so vnc is up n' running, 
but now we want sidekick to throw pure data onto our laptop screen.

to do this, we need to start sidekick, in a session on our vnc client.

so... 
first we need to stop sidekick, 

on Norns: 
- bring the sidekick menu up ... this will stop any patches that are running 
(important: as otherwise you will get conflicts later on, and need to kill the patches manually!)

now in the terminal window from the vnc **client** window
````
sudo systemctl stop sidekick
````

ok, so sidekick is stopped.

now lets start it in that terminal window:
````
cd ~sidekick
/usr/local/sidekick/sidekick 
````
do NOT close this terminal windows !

now when you start a pd patch it will appear on your vnc display 

viola, we now have a vnc server, client that you can use PD with



