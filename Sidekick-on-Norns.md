
## Orac, Sidekick and Pure Data for Norns

These are 3 related projects  :
- Orac - Pure Data based Modular Sync
- Sidekick - a utility to allow for application switching on Norns
- NuiLite - a C++ and Pure Data (external) for developing standalone apps.


https://youtu.be/Ukzc3W_lcjk


### Status
Release

### Known issues

### Change Log
0.2.0-1 - OSC support, Supercollider support, patch sub-directories, details   [see this post](https://llllllll.co/t/orac-sidekick-and-pure-data-for-norns/26198/317?u=thetechnobear)
0.1.95 - New install procedure for all, MEC cpu optimised, 'check for updates' feature 
0.1.93 - New install procedure
0.1.92 -  Factory norns only experimental release, download from DROPBOX, see details below
0.1.91 - Dixed for rPI3 fates board, reduce error logging on 3 enc norns
0.1.90 - Initial beta

### Requirements

DIY Norns
Factory Norns 

### Installation 
Installing orac/sidekick/pure data for the first time:
a) network connection
ensure your norns is connected to your local network via wifi, and that it has connection to the internet.

b) log in to Norns
```
ssh we@norns.local (password: sleep) 
```
c) run the installer
copy n' paste the following command to your norns, and press enter
```
sudo curl https://thetechnobear.github.io/apt-norns/install.sh | sh
```

Thats it your done, subsequent updates can be done directly from Sidekick (see below).


note: if you installed orac/sidekick using the old method of copying files to the norns, you should use this 'first time install' procedure too.

### Updates to Orac/Sidekick 
when you would like to update Orac and Sidekick, you can do this directly from Sidekick
simple:

- network connection
ensure your norns is connected to your local network via wifi, and that it has connection to the internet.
- in Sidekick, select 'Check for updates' from the menu 
this will then automatically update whatever components are needed to be updated.

----


### Using Sidekick

Sidekick runs quietly in the background, until you 'activate' it

to activate sidekick ,  press all 3 buttons at the same time for 5 seconds

(note: activating sidekick will quit the current active application)

after this a list of applications and 'actions' for sidekick will appear,

use ENC 1 to select, and button 1 to select the action/application.

#### additional notes:
- you may add new applications to launch in ~/sidekick/system, and pure data patches in ~/sidekick/patches
- when the norns first boots up, sidekick will start the last application that you used (or norns when first run), however if you hold down BUT 1, this will prevent this, and instead bring up the menu.
-  sidekick has a preference file where a defaults can be altered (e.g time to activate)



### Using Orac

for an overview of Orac, I recommend watching loopops [excellent introduction to orac2](https://www.youtube.com/watch?v=fF9Ts7mKuBM&t=485s) 

whilst this is shown on the Organelle, its basically the same on Norns, 
except we need to use the following 'controls'

#### Main control 

But 1 = bring up menu
But 3 + enc 2 = switch module
But 3 + enc 3 = switch page
(But 2 will become Aux in future release!) 

on 4 encode norns - enc 1to  enc 4, change values on page.
on 3 encode norns - enc 2 selects parameter, enc 3 changes values.

#### Menu control
once menu is brought up.
Enc 1 = scroll menu items 
But 1 = exit menu
But 2 = back
But 3 = enter/ok 

note: module selection 
modules are categories into groups, 
when you enter the menu,  it initially has the current module selected, 
if you want a different type of module, scroll to top to '..' and select, to traverse hierarchy.


### Other notes
- if your are a Monome Norns owner, Id also love to get some feedback from you, and hear your thoughts , see [this post](https://llllllll.co/t/orac-sidekick-and-pure-data-for-norns/26198/75?u=thetechnobear)

- Using VNC for remote editing of PD, see [this post](https://llllllll.co/t/orac-sidekick-and-pure-data-for-norns/26198/66?u=thetechnobear)

- Advanced Midi setup
midi should work 'out of the box' for most controllers.
however, you can edit post-patch.sh, to form additional/custom midi connection
I cover many related topics in a post/video over at [C&G forum](https://forum.critterandguitari.com/t/how-to-advanced-midi-setup-3-1) 
- Advanced Configuration/Setup 
Norns / Fates are currently built on Raspbian. I think that the Blokas (guys behind PiSound) forum is one of the best forums for information about setting up/using rPI for musical use - they are also super responsive ... so if want to do something , [check out their forum](https://community.blokas.io)
  

### more info
- [Orac wiki](https://github.com/TheTechnobear/Orac/wiki) 
early days, but a place for the community to help document Orac.

### Additional Downloads

### Demo Pure Data apps featured in video 
SimplePd - https://patchstorage.com/simple-demo-patch-for-norns/
PolyPd - https://patchstorage.com/polypd-for-norns/

### Source code

Orac - https://github.com/TheTechnobear/Orac  (dev branch)
pure data side of Orac

Mec - https://github.com/TheTechnobear/MEC (dev branch)
interface to Orac, Norns and other stuff 

NuiLite - https://github.com/TheTechnobear/NuiLite   (master branch) 
(includes Sidekick and Pure Data External)


### Known Issues (0.2.0-1)

- some PD patches having initial screen overwritten by 'Launching "
this is caused by the new paint optimisation, now fixed in dev
- Upgrading sidekick, removes existing patches
so backup ~/sidekick before upgrade
not sure why, Ive got a preinst script which is suppose to backup ~/sidekick, but apt does not appear to be calling it!

### Upcoming features 

as well as fixing above issues, here is what I'll be hoping to add.
note: this does not include generic (cross platform) orac changes.

-  aux button/aux line/aux status (high priority) 
the aux button is used in many patches to do a variety of things, e.g. start/stop sequencers.
currently you can activate this using a midi CC (see router midi settings).
however, I plan to make button 2 the 'aux' button, and then display the status etc on Norns at bottom
- but 3 + enc 1 (?) - overall volume control.
- midi activity/audio levels (mid priority)  
it be nice to show currently input/output levels, and some indication of midi activity.

-------------

Generally I consider this a kind of 'BETA', in that Id like to see what people make of it, how useful it is...
I know of a couple of minor issues in Orac/MEC, which I'll fix in next few days, but hopefully some feedback from the beta can guide a few things.

Testing : 
Im using the fantastic 'FATES' DIY norns as detailed in [this thread](https://llllllll.co/t/fates-a-diy-norns-dac-board-for-raspberry-pi/22999).
I see no reason that is shouldn't work on a standard norns (and i have tested the 3 encoder form)

Note: 
No changes are made to the existing Norns software when you install this.