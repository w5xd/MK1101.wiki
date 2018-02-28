<h1>Test Fixture</h1>
The test fixture is optional. The MK-1101 and MK-1102 can be checked out using 
only WriteLog. The test fixture was designed to simplify
debugging for the original development, and is also
helpful to diagnose issues if the hardware is damaged.
<p><a href='/w5xd/MK1101/blob/master/TestFixture.rrb'>TestFixture.rrb</a> Test Fixture printed circuit layout.</p>
<p>The MK-1101 firmware has a self test mode that can be invoked
by connecting a serial interface to the Arduino Pro Mini's programming
header. (Note that the Adafruit USB and the Arduino programming header must
<i>never</i> be simultaneously connected to VCC.)
The "selfTest" command invokes the test. Read the source code ino file for more details.</p>
<p><a href='/w5xd/MK1101/blob/master/pdf/Schematic-p3.pdf'>Test fixture schematic</a></p>
<p>The TestFixture is designed to be used with the selfTest command built
into the firmware. See <a href='/w5xd/MK1101/blob/master/MK1101.ino'>MK1101.ino</a>.</p>