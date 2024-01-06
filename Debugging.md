Should your new OriClone-1 not work, you may find help from [Signal 11](https://oric.signal11.org.uk/html/diagrom.htm) in the form of diagnostic ROM and sundry, but before you go break out the big kit, oscilloscope, logic analyzer, sledge hammer etc, get your multimeter out.

First, give the board a thorough visual check.  I've lost count of the times I've picked up the wrong resistor or bent a leg on a chip.
Next, assuming it's completely dead check voltages.  The regulator should have approximately +9V at the input, and +5V at the output.
If you have junk on the screen, check the RAM is fitted correctly and if in sockets, maybe even swap it out, Orics of all flavours really, REALLY need the RAM to be good.

If you have a good picture but not all the keys behave properly, ensure you have a good connection between the keyboard and the mainboard.  Next ensure the AY-3-8912 is seated properly.  A word on AY-3-8912's however, there are a _lot_ of dodgy ones out there and they have to be good or they won't play nice with the OriClone-1.  Its not just playing music, its helping out with the keyboard, and being driven by the 6522!

This [Schematic](https://github.com/JennyDigital/OriClone-1/blob/master/OriClone-1.pdf) should help with debugging, and as the OriClone-1 is very similar to the Atmos and Oric-1, the diagnostic flow chart in the official service manual will help somewhat, but the part designators will *not* be the same.

To help with probing around, I have included a PDF of most of the various [pinouts](https://github.com/JennyDigital/OriClone-1.wiki/media/OriClone-1%20IC%20Pinouts.pdf) on the OriClone-1 ICs 

P.S. Many bad chips run hotter than good ones, but don't touch the heatsink on the regulator if you have a small one to fit one of the standard cases for it'll be extremely hot.

