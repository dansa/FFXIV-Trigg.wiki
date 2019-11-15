![header](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/aethergauge.png)
## The Dumb Meditation Tracker

> https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/Triggers/Meditation%20Tracker/Meditate.xml

### Table of Contents
* **[Features](#features)**  
* **[Usage](#usage)**  
* **[Setup](#setup)** 


***
 

### Features
The Meditation Tracker is quite self explanatory in the sense that it keeps track of your Meditation stacks in a better way than showing them in the buff bar.
Currently the features implemented are
*   A visual gauge, either in the style of Aetherflow or in the style of a "simplified" gauge (see above).
*   An Audio effect on reaching 3 stacks, it is the same effect as is used when other job gauges are filled (such as kenki). **Please make sure you properly read the Setup guide as this option requires you to download and setup a sound file.**
*   A Text-to-Speech call out when you gain stacks.
*   A Combo ring meant to be placed on the Shoha button on your hotbar that will display once you've reached 3 stacks.  
![comboring](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/shoharing.png)  

&ensp;These features can be disabled/modified individually so you can more or less get the setup you'd like.
***

### Usage  
&ensp;The way I've built my triggers requires them to manually be initialized, this is either done by swapping into  the job the trigger is for (Samurai in this case) or by entering a command into chat.
The commands for the Meditation Tracker are the following.
 > **`/e !gosam`** - **Enables** the visual elements.

 > **`/e !nosam`** - **Disables** the visual elements & Resets charges

***

### Setup  
&ensp; First off, if you are clueless on how to install triggers on Triggernometry, please reference this guide - Link  

**1 - Settings**, Assuming you have the trigger installed into Triggernometry, the first thing you want to do is open up the Settings Trigger.  
 The settings are changed by opening up the actions and setting either **1**, or **0** in the Expression fields.
![Settings](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/medisettings.png)
 * **dmMiniGauge** - Toggles between the Aetherflow looking gauge and the Mini Gauge. **0 = Aetherflow, 1 = Mini Gauge**
 * **dmTTSCounting** - Toggles the Text-to-Speech counting of Meditation stacks. **0 = Off, 1 = On**
 * **dmGaugeNoise** - Toggles the Gauge fill sound upon reaching 3 stacks. **0 = Off, 1 = On**
 * **dmComboRing** -  Toggles the "Combo Ring" indicator which will light up on 3 stacks. **0 = Off, 1 = On**  

**2 - Moving things**, I have tried to make moving things around as painless as possible.  
&ensp;There are three elements you should move to suit your HUD Layout, and they are all inside the Setup Trigger.
![Things to move](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/medimoving.png)  
**You only have to move the three elements listed above, the rest will adjust accordingly to the position of those.**

The process of moving these things is quite straightforward, 
1. Open up the action of the element you want to move
1. Press the big "Use visual guide for placement" button
1. Move the element and then 
1. Right click the element and Save changes.
1. Save the Action and the Trigger
1. **Enter `/e !gosam` into the FFXIV chat or simply swap in/out of the Samurai job to apply your changes.**  
A visual representation of the process can be seen **here** - [Link](https://gfycat.com/generoustatteredafricanparadiseflycatcher)

**I STRONGLY advice that you do not touch the width/height of the gauges as the placement of the stack elements will likely dis-align**


**3 - Setting up the "Gauge Noise"**  
First of all, download this file and place it somewhere convenient on our PC.
> https://github.com/dansa/FFXIV-Trigg/raw/master/Resources/gauge.mp3

Open up the **Meditation things > Gain Meditation > Play sound file** Action and change the path to the mp3 file you just downloaded.
![Sound Gauge Setup](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/medigaugesound.png)



