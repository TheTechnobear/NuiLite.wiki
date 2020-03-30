In the unlikely event that you have an issue with sidekick

you can get the log files using

````
journalctl -u sidekick
````


# Editing sidekick.json, wont boot

if you edit your sidekick.json file, and sidekick stops booting you can get back the original file by doing
````
cp /usr/local/sidekick/sidekick.json ~/sidekick
````
