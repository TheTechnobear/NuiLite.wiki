VNC is useful if you want to develop pure data patches on your Norns

all the following is done on norns

`sudo apt-get install realvnc-vnc-server`

then you can create a small bash script
`~/sidekick/System/startvnc.sh`

and just place in it 
`vncserver`
this will mean that you can start in manually in sidekick (only when you need it) 

(this will also work on std norns, as we are not using raspi-config)

next....

you need a (use realvnc) vnc client on mac/pc
start it , and connect to norns.local:5901

then in the terminal window from the vnc **client** window
````
sudo systemctl stop sidekick
cd sidekick
/usr/local/sidekick/sidekick 
````

now when you start a pd patch it will appear on your vnc display 

BUT there is an issue ... you cannot move windows...
because you dont have a windows manager, so we need a fairly lightweight one
back to norns


`sudo apt-get install jwm`

viola, we now have a vnc server, client that you can use PD with



