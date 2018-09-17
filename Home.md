Welcome to the BATT-PCB wiki!

You've probably read threads like [this](https://www.electric-skateboard.builders/t/ollinboards-cell-level-fuse/7392) and [this](https://www.electric-skateboard.builders/t/fishpaper-and-cell-level-fusing-use-it/35026).  Good!  If not, you should and absorb some wisdom.

Check out Ernesto's (@Kaly) work [here](https://www.instagram.com/nyc.kaly/?hl=en).

And much thanks to @Blasto for pioneering this work and feedback!

Why use a battery-backer PCB?  Well, there are alot of advantages!

1) Flexibility - the packs are inter-connected with flexible wiring and not a monolithic block, so the pack can flex with the board as needed.

2) Safety - using a PCB allow you to implement cell-level fusing, dramatically reducing the chance of a thermal runaway due to a bad cell in a p-group.

3) Modularity - Repairing a battery is simple - undo 3 connections to the bad p-group (serial in, serial out, balance) and remove it. Replace it with a new p-group, re-make the connections (serial in, serial out, balance) and you're on your way.

_But how do it do?_

Is easy!

***
_**DISCLAIMER**_

_**Use the following at you're own risk.  I'm not advocating that you do this, at all, ever.  I'm just showing you what I did.  Because, in the end, I know this:**_

_**![](https://i.imgur.com/yjeqYZY.jpg)**_

_**And you do stupid stuff.  You'll probably burn your house down and kill not only yourself but your entire family because you're a god-damned moron.**_

_**You've been warned.**_

***


**Step 1**: Choose a PCB and get it made from by a fab house of your choosing.

_Example:  I had these made up for my first build._

![Front](https://i.imgur.com/BPJrh9H.jpg)

_Kopeng im ta natingeng!_

![Back](https://i.imgur.com/VeMvo0N.jpg)

_You may notice the holes marked 'BAL' - they were for JST connectors but I decided against using them._

Typical fab specs:

![Typical Specs](https://i.imgur.com/MYC9suX.png)

***

**Step 2**: Glue up your cells

The PCB's come in handy here.  Make sure you have the polarity correct then wrap a rubber band around the p-group of batteries and the PCB.  Flatten them out and arrange so they're parallel.  Use spare PCB's to hold the batteries in place while you tack them together with hot glue.  Align the p-group to the PCB and tack in place.

So I've made a faux-pas here.  Apparently, hot glue is a no-no.  Better to use silicone as a way to attach the cells together.  I didn't know this at the time - see, I'm an idiot.  Remember that disclaimer above?  Take it seriously.

![Gluing them up!](https://i.imgur.com/VC6TBke.jpg)

Once the adhesive is set remove the rubber band and add more adhesive between the cells and between the cells and the PCB to increase the strength of the pack.

![Bottom](https://i.imgur.com/gpmZS5K.jpg)

![Top](https://i.imgur.com/AZRaJOV.jpg)

Repeat this process n times until all your packs are glued up and ready to go.

***

Step 3: Making the bus connections

Now the fun begins!  You should really [read this thread in its entirety](https://endless-sphere.com/forums/viewtopic.php?f=14&t=68005&sid=4f9a451644561a3513b9424bd97cfc49) before you choose which nickel strips to use.

I kinda went a different way and machined my tabs.  If I had to do it over again I wouldn't - I'd simply buy the nickel strip and spot weld away.  But you've made it this far, so enjoy my folly.

First things first!  ADD FISHPAPER INSULATORS TO THE POSITIVE END OF THE BATTERIES.  I know it's tedious, just do it, and make sure all your packs have them installed before moving on to the next step!  If you don't have them just search ebay or amazon, just search '18650 insulator ring'.

Don't be a dumbass like me and forget to add them!

![D'oh!](https://i.imgur.com/9BfTzK8.jpg)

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

**PRO TIP!**  

_Batteries don't like heat.  That's why we use a spot welder instead of soldering the terminals onto the batteries.  But spot welders generate heat too!  After all, it's like a miniature sun for a fraction of a second.  So do a single spot-weld on one battery and move onto the next.  Once each battery in the p-group has a weld circle back to the first battery and start over._

So now the tabs need to be bent over so we can solder fuses to them.  I used a piece of 1.75mm 3D printer filament as a guide, but you can use anything - just try to use something non-conductive as accidents can happen!

Filament is ready to go.
![](https://i.imgur.com/dKqCYN7.jpg)

Bend the first and last tabs in the p-group to hold the filament.
![](https://i.imgur.com/BZQRj6V.jpg)

Bend the rest of the tabs over.
![](https://i.imgur.com/8aCsmtj.jpg)

Profile shot.
![](https://i.imgur.com/16GbSDD.jpg)

So now that the positive tabs are on, let's solder up the fuses!

_**FUSE DISCUSSION!**_

Consider [this chart.](https://www.powerstream.com/wire-fusing-currents.htm)  Depending on the size of the p-group and the current output of the batteries we need to find an appropriate wire AWG to act as a fuse.  

How big should the fuses be?  Well, 200% of continuous load and 150% of peak load should be good.  But that's not the only thing we should consider.  How reliably will this pack blow a fuse if a short occurs?  For that we need to talk about Safety Factor.  How much current is available in a pack if an element or elements of the p-group fails?  We want Safety Factor to be 2 or above.  Anything below 1 means that the pack is incapable of blowing a single fuse and that a thermal runaway is possible!  This is BAD, and what we're hoping to avoid!  Remember - these fuses are essentially resistive heating elements that fail at a certain temperature!  We want to have as high a safety factor as possible, balancing safety against performance so we don't heat the fuses up unnecessarily!

Thought experiment time!  

Let's say you want to use Samsung 30Q.  The have a continuous output of 15A, with a supposed peak of 20A. A 24AWG fuse is rated at 29.2A, that's 194% of continuous load and 146% of peak load.  A dead short across a cell will draw 29.2A to blow the cell fuse.  If you're running a 5p-group with a single dead cell that's 60A (4@15A) of inrush current to blow this fuse, a safety factor of 2.05 - that's good!  If you're running a 4p-group with a single dead cell that's 45A (3@15A), a safety factor 1.54 - that's OK.

If you're running a 3p group it becomes a little more interesting.  Assuming a dead short on a single cell that's 30A (2@15A) to blow a 29.2A fuse.  That's some razors-thin safety factor right there, 1.03!  25AWG might be a better choice in this instance!  It has a fusing current of 24.5A, 163% of continuous load and 122% of peak load.  The safety factor of 25AWG is 1.22, which is meh.  You want a safety factor greater than 1.5.  Possible lesson here: cell-level fusing below 4p is not robust.

But what happens if I choose a heavier wire, like 22AWG?  More is better, yes?

Let's see.

Let's start at 5p and 30Q.  22AWG has a fusing current of 41.5A.  That's a continuous load of 277% and a peak load of 208%!  That's waaaaaaay too high.  And the safety factor looks bad too!  It's only 1.45!

Let's talk about 4p, 30q with 22AWG.  This starts to get dangerous.  The safety factor here is 1.08.  That's thin, too damn thin!

And let's go to 3p, 30Q with 22AWG.  This is outright dangerous.  The safety factor is below 1!  This means that this pack is INCAPABLE of blowing a fuse and will thermal runaway on you!!!  NO BUENO!

I can hear it in your head! "But wait!  You're using continuous discharge instead of peak when calculating the inrush current!"  Yes!  You're right!  Why?  Because safety.  I'm using continuous discharge instead of peak because I'm being conservative and we're talking about human lives here.  There may be a variety of reasons that limit the ability of a pack to produce the desired current (heat, damage, degradation, etc).  

Lastly, let's talk about the ABSOLUTE MAX current in your VESC.  This setting needs to be looked at.  Normally this is 130A.  Let's assume a 5p-group again.  130A/5 = 26A.  Damn, that's awfully close to the 130A ABSOLUTE MAX.  89% in fact.  It might be a good idea to turn this down a bit so that the ABSOLUTE MAX current is at or below 80% of the fuse rating.  In this example, if I change the ABSOLUTE MAX to 115A that puts me at a comfortable 23A, 79% of the fuse rating.  

Let's look at a 4p pack.  At 130A each fuse will have to carry 32.5A of current.  That's 111% of the fuse rating!  If the current draw is short enough then it should be OK, but you want this pack to last and we're talking about safety here!  Maybe turn that ABSOLUTE MAX down to 95A, that's 24A per fuse, well within the fuse rating!

But I want MOAR POWRRR!!!  If that 130A ABSOLUTE MAX is singing it's siren song and it's not something you're willing to budge on then you can go down an AWG to up the fusing current, but you'll be reducing the safety factor of the p-group!

Damn, all this math.  I don't want to do that shit, I just want to build!

Lucky you! I've already made something for you to play with!  Check it out [here](https://docs.google.com/spreadsheets/d/1nhcrLE_z4jtsu0QhpxDCw249fO8yusu5JsRnDOvCwlo/copy).

So, now you've selected your fuse wire!  Great!  Let's move on to the getting the fuses put in place!

First, get some liquid flux...
![](https://i.imgur.com/Wx1Gdi5.jpg)

...and put a drop on each tab.
![](https://i.imgur.com/goNZSkL.jpg)

Then, as quickly as humanly possible heat the tab and get a pool of solder on there.  Once the solder forms a pool remove the soldering iron and blow on the terminal to cool it down.  You should be able to do a single tab in under 5 seconds.
![](https://i.imgur.com/VvPNckF.jpg)

Let the p-group cool completely before moving onto the next step.  Do this by performing the same process to the next p-group until all of them have solder pools on their tabs.

Now let's add the fuse wire.  Do not clip the fuse wire then try to attach it to the tab - you will burn yourself.  Instead, place the tip of the fuse wire onto the pool of solder and use your soldering iron to press the wire into the solder pool.  Ensure that the entire solder pool returns to a liquid state before removing the iron.  This should take about 5 seconds.  Blow on the tab to solidify the pool and fix the wire to the tab.  The wire may become hot as you hold it - that's normal as it is sinking the heat into the wire and away from the battery.  Once the wire is cool to the touch clip it and move onto the next terminal.

![](https://i.imgur.com/Ejfo9fw.jpg)

![](https://i.imgur.com/z5fP0ES.jpg)

OK, the fuse wires are on the tabs!  Progress!  Now let's fold them over onto the positive bus.
![](https://i.imgur.com/0Ehm5Hp.jpg)

Let's clean up their lengths so they're uniform.
![](https://i.imgur.com/wQ00uTy.jpg)

Set aside the p-group and move onto the next.

Once you have all the p-groups complete we can finish the fuses.  

Add a drop of flux to the PCB beneath the fuse - some of the flux may wick to the edge of the PCB, this is OK.

![](https://i.imgur.com/OVunaBw.jpg)

Using the soldering iron, press the fuse down to the PCB and feed solder into the wire/PCB joint - NOT the wire/soldering iron joint.  Liquid solder should flow onto the PCB and wick onto the wire.  Once you have a pool of solder use a tool to hold the fuse down against the PCB and remove the soldering iron.  Blow on the joint to cool it.  Repeat until the p-group is complete.

![](https://i.imgur.com/ZUxEXE0.jpg)

Fuses are DONE!  YAY!

But, I can hear you saying to yourself...'Hey, there are negative terminals already attached in those last two photos, what gives!"

Well, yes there are.  And I'm telling you - don't be like me and jump ahead!  Be safe!  Get the positive side 100% complete FIRST, then come back and do the negative side.  Why?  Well, if something accidentally shorts the fuse will blow!  That's why we're doing this in the first place - SAFETY!  And we should build safety protocols into the construction of these packs as well!

Moving on.  Now we can do the negative terminals and make these p-groups live.  This is a very straight-forward process, just:

1) Cut the strips to length.
1a) If you want to, make a bending jig to make all the terminals have the same length at the bend.
2) Tack them into place.
3) Weld the batteries one weld at a time to avoid heat-build up at the terminal.

![](https://i.imgur.com/e2bC1WR.jpg)

And that's it!  You've done the hard part!  Now to hook them up.  But that princess is in a different castle!

