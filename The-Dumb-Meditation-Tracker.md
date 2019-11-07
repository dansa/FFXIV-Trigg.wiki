![header](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/aethergauge.png)
## The Dumb Meditation Tracker

> https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/Triggers/Meditation%20Tracker/Meditate.xml

### Features
The Meditation Tracker is quite self explanatory in the sense that it keeps track of your Meditation stacks in a better way than showing them in the buff bar.
Currently the features implemented are
*   A visual gauge, either in the style of Aetherflow or in the style of a "simplified" gauge (see above).
*   An Audio que for reaching 3 stacks, the same audio que as is used once any job gauge is maxed out (such as kenki).
*   A Text-to-Speech callout when you gain stacks.
*   A Combo ring meant to be placed on the Shoha button on your hotbar that will display once you've reached 3 stacks.  
![comboring](https://raw.githubusercontent.com/dansa/FFXIV-Trigg/master/docs/screens/shoharing.png)  

&ensp;These features can be disabled/modified individually so you can more or less get the setup you'd like.
***
### Setup  
&ensp; First off, if you are clueless on how to install triggers on Triggernometry, please reference this guide - Link  

**1 - Settings**, Assuming you have the trigger installed into Triggernometry, the first thing you want to do is open up the Settings Trigger.  
 The settings are changed by opening up the actions and setting either **1**, or **0** in the Expression fields.

 * **dmMiniGauge** - Toggles between the Aetherflow looking gauge and the Mini Gauge. **0 = Aetherflow, 1 = Mini Gauge**
 * **dmTTSCounting** - Toggles the Text-to-Speech counting of Meditation stacks. **0 = Off, 1 = On**
 * **dmGaugeNoise** - Toggles the Gauge fill sound upon reaching 3 stacks. **0 = Off, 1 = On**
 * **dmComboRing** -  Toggles the "Combo Ring" indicator which will light up on 3 stacks. **0 = Off, 1 = On**  

**2 - Moving things**, I have tried to make moving things around as painless as possible.

<iframe src='https://gfycat.com/ifr/SparklingHollowIcterinewarbler' frameborder='0' scrolling='no' allowfullscreen width='640' height='354'></iframe>

