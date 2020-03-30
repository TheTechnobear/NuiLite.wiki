In the unlikely event that you have an issue with sidekick, here are some tips

# log files

````
journalctl -u sidekick
````

# restarting sidekick from cmd line
````
sudo systemctl restart sidekick
````

# stopping sidekick from cmd line
````
sudo systemctl stopping sidekick
````

# running sidekick manually 
note: make sure you stop sidekick service first (see above)
````
cd ~/sidekick
/usr/local/sidekick/sidekick
````



# Editing sidekick.json, wont boot

if you edit your sidekick.json file, and sidekick stops booting you can get back the original file by doing
````
cp /usr/local/sidekick/sidekick.json ~/sidekick
````
