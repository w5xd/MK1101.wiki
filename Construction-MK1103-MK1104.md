This page is for the MK-1103 and MK-1104 which are housed in 3D printed enclosures.
<h1>Construction Details</h1>
<h2>Parts lists</h2>
<p>
    <a href='https://www.digikey.com/short/w4hv5rp2'>Digikey shared cart for MK-1103 parts.</a> The
    same parts list in <a href='/w5xd/MK1101/blob/master/mk1103/mk1103-parts.pdf'>PDF format</a>.
</p>
<p>
    <a href='https://www.digikey.com/short/h4rwdrrt>Digikey'>Digikey shared cart for MK-1104 parts.</a> The
    same parts list in <a href='/w5xd/MK1101/blob/master/mk1103/mk1104-parts.pdf'>PDF format</a>. 
    This list is the
    complete list of parts for the MK-1104, including those in common with the MK-1103.
</p>
Not included in the above lists are two required cables:
<ol>
    <li>    USB-C to standard USB (to plug the keyer into your PC)
</ol>
<h2>Printed Circuits</h2>
These two PCB layouts are for http://expresspcb.com's software.
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1103-main.rrb'>Main board</a> for both MK-1103 and MK-1104</p>
<p><a href='/w5xd/MK1101/blob/master/mk1103/MK1104-aux.rrb'>Aux board</a> for MK-1104</p>


<h2>Assemble the components to the PCBs</h2>
<p>
    The PCBs are designed for reflow soldering in an oven. I use this home made 
<a href='https://www.whizoo.com/controleo3'>reflow oven</a> that
    starts with a toaster oven.
<ol>
<li>The main board SMD solder paste mask is in STEP format <a href='/w5xd/MK1101/blob/master/mk1103/pcb%20step/mk1103-main-solder-paste.step'>here</a>.
<li>The aux board SMD solder paste mask is in STEP format <a href='/w5xd/MK1101/blob/master/mk1103/pcb%20step/mk1104-solder-paste.step'>here</a>.
<li>I used a 3D printer to from <a href='http://prusa3d.com'>prusa3d</a> to print the masks using PLA filament.
A 0.25mm nozzle makes more precise holes than the standard 0.4mm nozzle, but reflow soldering is tolerant
of paste in the wrong place.
<li>Reflow soldering is not very tolerant of too much paste. It forms bridges. Too little paste is when the 
plated board looks clean. Even a very small amount of gray paste generally is enough, and is easier to
touch up if it fails to connect than it is to remove a bridge. The first thing to do to try to remove
a bridge is to press a desoldering wick of copper braid against the pins and heat with an iron on the
braid and not on the pins; often the bridge will simply flow into the wick.
<li>The STEP models above are generally not what the 3D printer slicer wants: an STL mesh file. The
conversion is easily done with this free software: <a href='http://FreeCAD.org'>FreeCAD</a>.
<li>When building an MK-1103, which means you are going to saw the PCB down to size, be aware the mask above
fits only the full size board. Its easiest, therefore, to reflow solder first and then cut the board.
<li> Cut the board down for the MK-1103
<p align='center'><img alt='mk1103-board-cutting-instructions.png' width='75%' height='75%'
src='/w5xd/MK1101/blob/master/mk1103/mk1103-board-cutting-instructions.png'/></p>
<li>The through-hole components are installed after the reflow soldering is done. Some of them are installed
bottom side.
<li>Do NOT solder a component on the wrong side of the board because its essentially impossible to remove
such a component, and you will have to discard the partially assembled PCB and start over.
<li>ONLY these components are BOTTOM SIDE:
<ul> 
<li>CW-L jack
<li>CW-R jack
<li>RX-L jack
<li>RX-R jack
<li>Adafruit FT232H breakout--solder with 0.100" headers, and with no socket.
</ul>
<li>The Arduino Pro Mini solders top side, also on 0.100" headers, and with no socket.
</ol>
</p>
<h3>The Breakout boards</h3>
The Adafruit FTDI232H board, and the Arduino Pro Mini are called "breakout boards" because
they consist of many surface mount parts already assembled to a PCB that has
holes for a header connector to mate it with a through-hole board. That is, it "breaks out"
the surface mount parts to connectors that humans can solder by hand.
<p>
    The Adafruit FTDI232H board comes with headers. 
</p>
<ol>
    <li>
    Cut all the necessary headers, which are the male versions, to the proper number of pins.
    <li>
    On the back side of the PCB (which is top for the FT232, and bottom for the Arduino),
 solder ONLY two diagonally opposing corner pins.
    <li>
    Flip to the front side of the PCB while holding the breakout board
        in place, and solder ONLY the same two opposing pins on the break out board.
    <li>
    Reheat each of the four connections while pressing the components snug
        against each other to remove all gaps.
    <li>
    This is your LAST chance to easily correct any errors
        or misalignment. Carefully inspect the bottom of the PCB and the top of the breakout
        board and confirm that every PCB hole has a pin to solder.
    <li>
    Solder all the underside holes on the main PCB.
    <li>
    Solder all the top-side holes on the breakout that have pins in them.
    <li>Don't overlook the Arduino has two 2 pin headers in addition to its two 12-pin headers.
    <li>
    Repeat all these steps for the other breakout board.
</ol>
<p>The buzzer has a lead marked + that must be installed in the correspondingly marked PCB hole. 
Get this one backwards and the buzzer dies.</p>

<h2>Loading the Arduino Firmware</h2>
<p>Regardless of your choice below, you should first use the FTDI ft_prog program as described 
<a href='/w5xd/MK1101/blob/master/mk1103/Diagnostics'>here</a>
to
setup the EEPROM on the FT232H using either FT232H-for-MK1103.xml, or FT232H-for-MK1104.xml,
as appropriate. Otherwise, the Windows OS likely won't automatically load the serial port drivers
when you plug in the USB-C port to the Windows PC.</p>

The PCB layout offers a choice for exactly how to make the Arduino's TXD/RXD pins available for
programming the firware. 
<ol>
<li>The most direct way is to solder right-angle headers to the programming header holes on
the Pro Mini. But you'll also need the mating FTDI programming header. Getting that done is left
as an exercise for the reader. If you do all that, you may omit the 74HC10 and the CD4066 ICs.
In that case the USB-C is permanently routed to the Rig jack. Also remember that simultaneous connection 
of USB power to both the Arduino programming
header and the Adafruit micro-USB must
<i>not</i> happen.
<li>Otherwise, build out the main board with the 74HC10 and CD4066 and then use the directions
from <a href='/w5xd/MK1101/blob/master/mk1103/Diagnostics'>here</a> to temporarily 
re-route the serial port on the USB-C to the Arduino for programming.
Note that the rerouting does not include the DTR pin, which means that when you click "Upload Sketch"
in the Arduino IDE, you must also press the reset button on the Pro Mini.
</ol>

<p>Download and install the <a href='https://www.arduino.cc/en/software'>Arduino IDE</a>.</p>
<p>
    Download the <a href='/w5xd/MK1101/blob/master/mk110x/MK110x.ino'>firmware</a>. If your browser displays
    rather than downloads
    the firmware on a left mouse click, then use right mouse instead
    and find a menu entry that saves a copy of the file on your PC.
</p>
<p>
    In the Arduino IDE, use File Open to open MK110x.ino. Then fill out the Tools
    menu as highlighted here.
</p>
<p>
    <img src='IDE-screen.png' alt='IDE-screen.png' /></p>
<p>The Board is the "Arduino Pro or Pro Mini" and the Processor is the "ATmega328 (5V, 16MHz).</p>
<p>In the Sketch Menu, choose "Verify/Compile".</p>
<p>
    
    choose the Sketch Menu/Upload.
</p>

The MK-1104 has a crowbar diode on its 12VDC input to protect itself from a reverse polarity DC input.
Wire the connecting plug backwards, and the MK-1104 presents a short circuit up to about 5A.
Check that positive input on its 12VDC center pin, and do
<b>not</b> use an unfused 35 ampere supply for testing!
<p>Test with WriteLog using the 
<a href="Connections">instructions for connecting the MK-1103 and MK-1104</a></p>
