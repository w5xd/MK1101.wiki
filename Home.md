<h1>MK1101 through MK1104</h1>
The <a href="http://writelog.com/support2/w5xd-multikeyer">W5XD Multi-Keyer model MK-1100</a> has been out of
production
for many years, but several of its features are still not obsolete. These include:
<ul>
<li>Seamless integration with WriteLog.
<li>Optically isolated Left and Right Morse CW and PTT outputs.
<li>Footswitch input.
<li>Reliable front panel Morse speed and Left/Right overides. 
<li>One COM port does both CW and rig control.
</ul>
<p>Aside from the fact you can't get one, the MK-1100's biggest issue in the modern ham shack is its
requirement for low latency
 on the PC COM port modem control lines. PC's with a motherboard COM port can be counted on to 
have adequate specifications for the MK-1100, but USB to Serial dongles generally do
not. </p>
<p>Here are redesigns that resolve both those issues.</p>
<p>The MK-1103 and MK-1104 are the newest designs, stacked on the left, using SMD parts and 3D printed enclosures:</p>
<p align='center'><img src='MK1103 and MK1104.JPG' alt='MK1103 and MK1104.JPG'/></p>
<p align='center'><img src='MK1103 and MK1104 back.JPG' alt='MK1103 and MK1104 back.JPG'/></p>
<p>
They are software compatible with all versions
of WriteLog back to version 10.10 (minor exceptions detailed below) and 
pin-out compatible with the original MK-1100.
The new parts are smaller, so you get a smaller footprint at your operating position.
A complete parts list is provided <a href="#Construction-MK1101-1102">below</a>,
including designs for 3D printed
enclosures. Printed circuit layouts
are published here in the format supported by <a href='http://expresspcb.com'>http://expresspcb.com</a>. 
The necessary
firmware
is also published <a href='/w5xd/MK1101/blob/master/mk110x/MK110x.ino'>here</a>.</p>
<p>This design can be built in either of two variations: (a) the MK-1103 has the essential features 
for SO2R in the smallest package and (b) the MK-1104
 adds the full implementation 
of all features and connectors of the original MK-1100. WriteLog accesses any of them with its
same MK-1100 setting. The 
features in the MK-1104 omitted from the smaller MK-1103 device are:</p>
<ul>
<li>25 pin D LPT outputs for both Left and Right radios with TTL levels for 4-bit band decoding, 
L/R radio indicator, 
CW and PTT.
<li>Stereo audio switching for Left and Right receivers to Headphones.
</ul>

The MK-1103 and MK-1104 designs share the main printed circuit board implementing
the features they have in common. The MK-1104 adds a second circuit board 
(named "Aux" on its silkscreen) with the LPT
ports. The RX audio switching section needed in the MK-1104 is partitioned on the main board
with a clearly marked series of holes. Use them to saw the full width board down to the 
MK-1103 smallest possible footprint.
Each design fits into a custom 3D printed
enclosure.
<h2>Differences from MK-1100</h2>
The MK-1103 and MK-1104 are highly compatible with the original MK-1100 with these minor differences.
<ul>
<li>USB-C connector to PC instead of RS-232 9 pin D.
<li>sidetone on audio sounder instead of coupling into headphone switching.
<li>the manual speed and L/R switch are on the front panel instead of on remote cable.
<li>
MK-1100 required external 7.5-25V DC, accepting either polarity on center pin. 
<ul>
<li>the MK-1103 has no external power jack and instead is powered through USB
<li>MK-1104 requires 7.5-12V DC, positive on center pin, but accepts the same power
connector as the MK-1100.
</ul>
<li>The self test built into the MK-1101 through MK-1104 requires a different
	fixture than the MK-1100. A PCB layout for the newer test fixture is published here.
<li>The MK-1104 fits into a much smaller space than the MK-1100, and the MK-1103 is smaller still.
</ul>
<h2>Cabling and Operation</h2>
<p>
The MK-1103 and MK-1104 jacks have the same pinout as the original 
MK-1100, and, except for substituting the micro-USB for the 9 pin D, and the
requirement for positive polarity on the 12VDC center pin,
the <a href="Connections">instructions for connecting the MK-1101 through MK-1104</a> are identical to the 
<a href='http://www.writelog.com/support2/w5xd-multikeyer#Connections'>instructions for the original model</a>.
</p>
<h2 id='Construction'>Construction</h2>
<p><a href="Construction-MK1103-MK1104">Parts lists and complete instructions for building both the MK-1103 and MK-1104</a>.
</p>
<h2>Schematics</h2>
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1104-schematic.pdf'>MK-1103 and MK-1104 main board</a></p>
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1104-schematic-2.pdf'>MK-1104-only section of main board</a></p>
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1104-schematic-3.pdf'>MK-1103 and MK-1104  main board serial port diagnostic switch.</a></p>
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1104-schematic-aux.pdf'>MK-1104 aux board</a></p>
<h2>Test Fixture</h2>
<p>If you're going to build more than one of these keyers, this <a href="TestFixture">Test Fixture</a> 
simplifies the checkout.
</p>
<h2>Older devices</h2>
<p>For reference, hare are photos of the older MK-1101 and MK-1102 designs in 
their aluminum Bud enclosures.</p>
<p align='center'><img src='MK1100-MK1101-MK1102.jpg' alt='MK1100-MK1101-MK1102.jpg'/></p>
<p align='center'>The MK1101 (back panel, before application of dry transfers) front left, MK1102 (front panel) back left, and original MK1100, right. </p>
<p>
These updated devices duplicate the 
functionality of the MK-1100, plug into your PC using USB, 
and can be built in quantity one using parts readily available in 2018. </p>
<p align='center'><img src='MK1102-front.jpg' alt='MK1102-front.jpg'/></p>
<p align='center'><img src='MK1102-back.jpg' alt='MK1102-back.jpg'/></p>
