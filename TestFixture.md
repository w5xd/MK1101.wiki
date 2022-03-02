<h1>Test Fixture</h1>
The test fixture is optional. The MK-1103 and MK-1104 can be checked out using 
only WriteLog, but this test fixture  simplifies
checkout, and is also
helpful to diagnose issues if the hardware is damaged.
<p><a href='/w5xd/MK1101/blob/master/TestFixture.rrb'>TestFixture.rrb</a> Test Fixture printed circuit layout.</p>
<p>The MK-1103 and MK-1104 firmware has a self test mode that can be invoked
by connecting a serial interface to the Arduino Pro Mini's programming
header. (Note that the Adafruit USB and the Arduino programming header must
<i>never</i> be simultaneously connected to VCC.) Instead of using that Arduino programming header, you may
alternatively use the built in
serial port diagnostic switch described below.</p>
<p>
The "selfTest" command invokes the test. Read the source code ino file for more details.</p>
<p><a href='/w5xd/MK1101/blob/master/pdf/Schematic-p3.pdf'>Test fixture schematic</a></p>
<p>The TestFixture is designed to be used with the selfTest command built
into the firmware. See <a href='/w5xd/MK1101/blob/master/mk110x/MK110x.ino'>MK110x.ino</a>.</p>

<h2>Using the serial port diagnostic switch</h2>
The MK-1103 and MK-1104 have a solid state relay that normally routes the TXD and RXD from the COM port on the FT232H 
to the Rig RS-232 port on the back panel. That relay can be switched by changing the EEPROM programming on 
the FT-232H using the FT-PROG program from <a href='https://ftdichip.com/utilities/#ft_prog'>https://ftdichip.com/utilities/#ft_prog</a>.
Here is a screen shot for how to change the FT232H EEPROM to run diagnostics
<p align='center'><img src='FT-Prog.png' alt='FT-Prog.png'/></p>