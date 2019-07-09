# Let's get down to business

## Buy the parts

Ok so first things, first, time to cough up the cash and get all your parts. Below is a list of components you will need. You can either buy them, or if you have it already, congrats on saving money! If appropriate, I will list a cheaper place to get the part if you can do it. Otherwise, Amazon is your friend. 

It is best to order all the parts now, so they can get to your house as soon as possible and you can start building. 

If you would like to support me (this is quite some effort to write this guide), buying from my links helps a bit. 

[Amazon Parts list](https://www.amazon.com/hz/wishlist/ls/3DN1QNZ95HD8Q?ref_=wl_share&_encoding=UTF8&tag=comdanielpeac-20&linkCode=ur2&linkId=c6eecf3afde5d8af0be0d756e2fa8841&camp=1789&creative=9325)

You will notice the two "ideas" listed on the list above. The MDF board, which is best to buy from your local hardware store. You will want one 4ft x 8ft board, 1/2in thick. You will also want an older monitor you can get cheap from Goodwill pretty easily. Just make sure it is less than 17 inches wide and it has either a VGA or HDMI (even better) port so it can be plugged into the pi using the parts we are buying. Just make sure to get the appropriate cord to fit your monitor. I have a VGA-to-HDMI cord in the above list.

## Cut the board

If you bought the MDF board from your local hardware store, chances are they will have a large saw to cut it up for you. I recommend making sure they do before buying the board there. Makes transporting the board easier unless you have a truck. 

You will want to make sure they cut the board in the approximate cuts. You may want to draw the cuts out on the board to make sure they cut it the right way, because you should be able to get all the pieces from one board, and if you can't, it is because they cut it wrong. I would also make sure to label the cuts with measurements and/or names as they cut them so you can remember which is which when you get home. The *approximate* cuts are as follows:

> I say *approximate* because you still will need to shape and perhaps trim the board at home. 

> The cuts scheme is: width * height (count) - what part they are (aka)

* __17" x 28"__ (2) - the side panels
* __17 1/2" x 15"__ (1) - the monitor panel
* __17 1/2" x 8"__ (1) - control panel
* __17 1/2" x 5"__ (1) - bottom front panel (kicker)
* __17 1/2" x 5 1/2"__ (1) - top front panel (marquee)
* __17 1/2" x 5"__ (2) - top front and back panels
* __17 1/2" x 22 1/2"__ (1) - back panel
* __17 1/2" x 14 1/2"__ (1) - bottom panel

Remember that several of these will need to be trimmed when you get home to get the right angles and shape you need.

The next part of cutting is to use your saws (table, circular, jigsaw) to cut out the panels. You will want to recreate the diagram below on your actual cuts of wood that will be the side panels. Make sure they are exact mirrors of each other so they can go on either side of the arcade cabinet.

**TODO: add diagram**

The next cut you will want to do is to cut out a hole with the jigsaw for the monitor. Make this hole big enough for the monitor, only and not the edge of the monitor. Notice in the finished picture, you cannot see the entire monitor bezel.

## Build control panel

The last cut (for now) you will want to do is the control panel. Go ahead and sketch out where you would like your buttons and joysticks (or use my diagram), and then drill out the holes.

**TODO: add diagram**

Next, add the joysticks by putting the tops through the bottom of the panel and screwing their boxes to the underside of the panel. **Be sure your screws are short enough to not poke through the panel**

Now it is time to add the buttons. Put each button through the top of the panel, then add its screw-on ring to the bottom, securing it. Lastly, attach a click-switch to each button, with the click part facing up to the button and make sure it clicks when pressed. 

**TODO: add finished control panel image**

## Assemble the frame 

Now that you have cut out the side panels and built the control panel, use one of the side panels as the guid to put the rest of your pieces together. I laid one side panel face-down and stood all the other pieces on top of it, making sure they would all fit together, and making trim/angle adjustments where necessary. Once they would all fit together, I nailed them all together. I put wood glue in between each layer, and then used the nail gun (you could also use a hammer or a drill bit and screws) to attach them all. The finished product at this point should look like the below image: 

**TODO: add image of frame assembled**

> You will notice I added spacer/braces, and corner pieces to nail to. You will most likely want to do this too, to make the frame stronger.

## Wire up the control panel

Congrats, you have the frame of the cabinet together, now it is time to wire up the control panel. So get your wires, your spade connectors, your buttons, your joysticks, your wire cutters, strippers, and crimpers, and lets get to it.

### I-PAC board explanation.

Your I-PAC board is built for two people, with identical controls on either side of it. Generally, you will want to mirror your controls for player one and two. The board is programmable, so don't worry too much about which exact terminal you wire to, but be aware that you will be programming the board in a bit to align the button presses with normal keyboard keystrokes.

Now for the wiring. Start by cutting out strips of wires for each of your controls. I tried to color coordinate my wires to their purpose, and if you wish to do the same go ahead. I did green for P1 joystick, white for P1 buttons, blue for P2 joystick, and yellow for P2 buttons. I used red for control buttons (we will add these later), and black for ground. Regardless if you color code or not, you will need the a wire for each joystick direction (4 directions x 2 joysticks = 8 wires). You will also need a wire for each button (5-6 buttons x 2 players = 10-12 wires). You will also need a ground wire for each player, plus extra for control buttons in the future (10-12 buttons + 8 joystick wires + 3 control buttons = 21-23 ground wires). 

> The following is just estimations, and really you just need to make sure each wire is long enough to reach from its control to the I-PAC board.

Make two ground wires longer, about 10 inches (these will connect to the board), and all the other ground wires about 2 inches long. All the other colored wires will need to be anywhere from 4-10 inches long, depending on how far they need to reach. As you cut each wire, strip a bit off each end. Then insert one end into a female spade connector and crimp the entrance. You can then attach that part to the necessary control, and the other end can slide into the I-PAC board, and you can screw the terminal down to lock the wire in place. 

The ground wires will need to be daisy chained to each control. I had a daisy chain for each side of the board. In order to do this insert the first ground wire into the board as normal, then insert its other end, and the end of the next ground wire, into a female spade connector. Once the spade connector has both ends firmly in it, crimp the entrance and repeat to the next end. Do this until you have enough female connectors for all the controls.

> See the images below to see how to connect the spade connectors to the controls

**TODO: add diagram images of spade connectors to the controls**

Continue until each control is wired up to the I-PAC board. 

## Attach the side panels

The first thing you will want to do is decide how many and what controls you want on the side panels. A basic setup might call for a quit/esc button on one side, and a player1 and a player2 button on the other side. You can adjust this however you want. Once you decide, go ahead and drill the holes for your controls.

Now you can put the controls in the holes in the same way we did for the control panel. Connect the control wires and ground wires. Now, attach your first side panel. Just line it up and use a nail gun, nails, or screws to secure it. 

**Now before you add the second panel**, you may wish to do 1 or 2 things. First go ahead and cut out a large portion of your back panel to use as a door later. You will add hinges and some sort of latch once the other panel is put together.

Next, if you are going to be adding speakers, slide those in the upper compartment now, before the second panel is added. Otherwise you will have difficulty getting the speakers in there later. Either way, you can now attach the second panel and connect the wires to the I-PAC board.

## Program the I-PAC board

Now that all our controls are wired up to the board, we can program the board and tell it what keys to simulate when a button is pressed. How the I-PAC board works, is that if your red button is wired to the **p1 1** terminal, you will use a special program to tell the board what key press to send to the computer when the red button is pressed. For example, you could tell it to send a **'W'** key press when the joystick is pressed up. And so on. 

So in order to do this, [download the WinIPAC progam](http://www.ultimarc.com/winipacv2setup.exe). You will need to do so on a Windows computer, as that is all they support for now. So once you install the program, just plug the I-PAC board into your computer, and start the program. It will now present you with a program that visualizes your board and allows you to totally customize the controls you wish to use. [Check out their docs](http://www.ultimarc.com/winipacv2.html) for full instructions.

## Add the monitor

The next step is to add a monitor to your cabinet. You first want to add a 17 inch long strip to the bottom of the monitor hole for the monitor to sit on. Then you will build a back brace to hold the monitor in. Start with a 15 inch long strip of wood, and place it on top of your monitor while it is face-down. Then measure and add two braces to that strip. It should all fit so that the monitor is snug in the brace. Once you have this, attach the pieces, and put the monitor and brace in the cabinet.

## Attach the door

Now we will add that panel we cut off the back on as a door. Add hinges and a latch of some sort and put it back on the back. You may need to shave it down a bit in order to swing freely. 

## Time to add the pi!

Congratulations! It's been a lot, but you now have the cabinet built. Now for the programming. Go to the instructions on that in order to add your Raspberry Pi and add the software to make your program happen!

Once you do that, come back here to add any additional components you may want.

## Extra components

* power switch
* ethernet/usb outlets
* controller outlet
* Speakers
