Welcome to the BATT-PCB wiki!

Why use a battery-backer PCB?  Well, there are alot of advantages!

1) Flexibility - the packs are inter-connected with flexible wiring and not a monolithic block, so the pack can flex with the board as needed.

2) Safety - using a PCB allow you to implement cell-level fusing, dramatically reducing the chance of a thermal runaway due to a bad cell in a p-group.

3) Modularity - Repairing a battery is simple - undo 3 connections to the bad p-group (serial in, serial out, balance) and remove it. Replace it with a new p-group, re-make the connections (serial in, serial out, balance) and you're on your way.

_But how do it do?_

Is easy!

***


**Step 1**: Choose a PCB and get it made from by a fab house of your choosing.

_Example:  I had these made up for my first build._

![Front](https://i.imgur.com/BPJrh9H.jpg)

![Back](https://i.imgur.com/VeMvo0N.jpg)

_You may notice the holes marked 'BAL' - they were for JST connectors but I decided against using them._

Typical fab specs:

![Typical Specs](https://i.imgur.com/MYC9suX.png)

***

**Step 2**: Glue up your cells

The PCB's come in handy here.  Make sure you have the polarity correct then wrap a rubber band around the p-group of batteries and the PCB.  Flatten them out and arrange so they're parallel.  Use spare PCB's to hold the batteries in place while you tack them together with hot glue.  Align the p-group to the PCB and tack in place.

![Gluing them up!](https://i.imgur.com/VC6TBke.jpg)

Once the glue is cool remove the rubber band and add more glue between the cells and between the cells and the PCB to increase the strength of the pack.

![Bottom](https://i.imgur.com/gpmZS5K.jpg)

![Top](https://i.imgur.com/AZRaJOV.jpg)

Repeat this process n times until all your packs are glued up and ready to go.

***

Step 3: Making the bus connections

Now the fun begins!  You should really [read this thread in its entirety](https://endless-sphere.com/forums/viewtopic.php?f=14&t=68005&sid=4f9a451644561a3513b9424bd97cfc49) before you choose which nickel strips to use.

I kinda went a different way and machined my tabs.  If I had to do it over again I wouldn't - I'd simply buy the nickel strip and spot weld away.  But you've made it this far, so enjoy my folly.

First things first!  ADD FISHPAPER INSULATORS TO THE POSITIVE END OF THE BATTERIES.  I know it's tedious, just do it, and make sure all your packs have them installed before moving on to the next step!  If you don't have them just search ebay or amazon, just search '18650 insulator ring'.

Don't be a dumbass like me and forget to add them!

![D'oh!](https://i.imgur.com/lJLJlhS.jpg)

What an idiot.

![Better!](https://i.imgur.com/20ARIu2.jpg)

That's better!

So you'll probably be using nickel strips, but I've got these custom tabs.  Idea is the same, just a different implementation.

If you have a 3D printer i highly recommend making a jig so your terminals are straight, otherwise they'll turn out like a set of awful-looking teeth!

The jig
![](https://i.imgur.com/jPg60Q5.jpg)

Lining up the first victim.
![](https://i.imgur.com/LcfIMiX.jpg)

First one down!
![](https://i.imgur.com/S8c7Xdf.jpg)

Use the jig to align the second one.
![](https://i.imgur.com/b5gvvYs.jpg)

All tacked into place!
![](https://i.imgur.com/CerUUnU.jpg)

Welded!
![](https://i.imgur.com/iVMJsKX.jpg)
/more to come!