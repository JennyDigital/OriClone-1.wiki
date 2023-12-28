Firstly, If you intend to fit this board into an existing Oric-1 or Atmos case, then the components at the thin end _cannot_ be socketed.  Failure to do so will result in the case bottom not fitting.

With that out of the way, I'd gather up all your necessary parts and begin ([Parts List](https://github.com/JennyDigital/OriClone-1/wiki/OriClone-1-parts.txt)) by fitting the lowest parts first, followed by progressively taller parts.  You really should fit a socket for the HCS10017 ULA, and the EEPROM.  If you are fitting the board to an Oric-1 case, then the pin header plastic should be on the top side to reduce the effective pin length, but for all other options, fit it from the bottom side.  In all cases the pins for the keyboard should point out the bottom of the PCB.

Take care to install the diodes, IC's, electrolytic capacitors and transistors in the correct orientation.  C7 should be laid down flat if any traditional Oric case is used.

You may wish to substitute R23 for a wire link with version 2.32 to make the sound a bit louder, this will be addressed in a later revision.

IC9 (74F04) can also be a 74LS04, but the 'F' variant is _slightly_ better.

If using a 7805 regulator, use the biggest heat-sink that will fit in the case you choose and include an insulator between the regulator and the PCB, but if using an alternative switch mode regulator, beware of instability due to the output capacitance.  It could conceivably oscillate.

Some people prefer to buy a 5V power supply, and if that is your route, then link the outermost two pads of the 7805 footprint to pass power directly from the jack to the circuitry.

**Watch this space.  I will be adding further information for debugging and keyboard build instructions!**
