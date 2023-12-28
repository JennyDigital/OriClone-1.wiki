I don't have much in the way of add-on's to test it with, but the Erebus works flawlessly, and so should printers and PASE/IJK joystick interfaces.

Take care when using Oric add-ons, that you don't inadverantly short the PSU out.  This is because the original Orics used a 7905 _positive_ reference regulator.

You should make up an RGB to SCART lead that derives its blanking signal on pin 16 from the now provided 5V at the RGB socket. Adding a 180R resistor in series will set the voltage at pin 16 to about 1.47V, which is nicely near the middle of range assuming your TV presents with 75R input impedance.  The other pins can be connected directly since the OriClone-1 has 220R resistors in-built.  Please note, that the ones on eBay are meant for Orics that have the 7905 regulator and no +5V at the RGB socket and *will* need modding if they are to be used with the OriClone-1.  Please don't just plug those in or you'll break things.

If you find that a specific peripheral works/does not work for any reason, then politely, please let me know and I will see what I can do or suggest.