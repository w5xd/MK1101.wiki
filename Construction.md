    <h1>Construction Details</h1>
    <p>
        Building either device requires some experience soldering and drilling.
        The enclosure can be successfully drilled using a hand drill, but a drill press is recommended.
    </p>
    One less common tool is required:
    <ul>
        <li>
        M3.5 metric tap with standard coarse ( 0.6mm ) pitch.
    </ul>
    <h2>Parts lists</h2>
    <p>
        <a href='http://www.digikey.com/short/qjfpb5'>Digikey shared cart for MK-1101 parts.</a> The
        same parts list in <a href='/w5xd/MK1101/blob/master/pdf/MK1101-parts.pdf'>PDF format</a>.
    </p>
    <p>
        <a href='http://www.digikey.com/short/qjfz3p'>Digikey shared cart for MK-1102 parts.</a> The
        same parts list in <a href='/w5xd/MK1101/blob/master/pdf/MK1102-parts.pdf'>PDF format</a>. This MK-1102 list is the
        complete list of parts for the MK-1102, including those in common with the MK-1101.
    </p>
    Not included in the above lists are two required cables:
    <ol>
        <li>
        micro-USB to standard USB (to plug the keyer into your PC)
        <li>
        mini-USB to standard USB (to plug the programming FTDI Basic USB-to-serial chip into your PC.)
    </ol>
    The second item above, and the SparkFun FTDI Basic breakout in the parts list are only used
    to program the Arduino. If you are building more than one keyer, you only need one cable
    and one FTDI breakout board.
    <p>IC sockets are optional and not included in the above parts list.</p>
    <b>A word about the programmer header pins on the Arduino.</b>
    <p>
        The Arduino board comes with empty 1/10" spaced holes for its programming header.
        You're going to have to install something in those holes to get the firmware
        loaded (once.)
    </p>
    <p>
        The above parts lists specify the Sparkfun FTDI Basic Breakout, whose only
        function here is to one-time program your Arduino. The FTDI Basic has
        a female socket header which will mate with the right-angle male header specified
        in the parts list to install
        on the Arduino.
        The MK-1101 main board does not connect to the programming header, so
        you can choose a different programming solution than the male right angle header. The
        only constraint is that you install a header that mates with your choice of programming
        device.
    </p>
    <p>
        The photographs show that I did not follow the recommended
        parts list and instead chose to put a
        right angle socket (not in above parts lists:
        Wurth Electronics Inc. 613032143121, Digikey 732-2864-ND) on the Arduino
        programming header. I did that because
        simultaneously connecting the Arduino USB programmer and the Adafruit USB is
        only possible if one if them has its VCC line open; you cannot apply VCC
        through USB ports simultaneously. This double USB connection is only useful
        for debugging the firmware. My choice of connectors requires individual jumper
        cables for each conductor between the USB-serial device and the Arduino,
        so I omit the VCC connection for debugging.
    </p>
    <h2>Printed Circuits</h2>
    These two layouts are for http://expresspcb.com's software.
    <p><a href='/w5xd/MK1101/blob/master/ArduinoMK1100-headers.rrb'>Main board</a> for both MK-1101 and MK-1102</p>
    <p><a href='/w5xd/MK1101/blob/master/ArduinoMK1100-headers-2a.rrb'>Aux board</a> for MK-1102</p>

    <h2>Prep the MK-1101 Main circuit board</h2>
    <p>
        The least expensive ExpressPCB fabrication option delivers a
        high quality 2.5" by 3.8" board, but its cut only to its rectangle outline.
        The enclosure's PCB
        mounting slots and mating covers require
        the four corners of the board to be cut out. The provided layout has a silk screen outline for the cut, a hole at
        the corner of the cut, and excludes the copper planes both top and bottom from the cutout.
        A nibbling tool makes short work
        of the corner cut outs. Here is a zoomed in diagram of one of the corners of one of the boards. The other three
        corners are similar, and the Aux PCB requires analogous cut outs.
    </p>
    <img src="CornerCutout.png" alt="CornerCutout.png" height="200" width="200" />
    <p>
        Each PCB layout has four
        unlabeled "resistors" that anchor the board from sliding sideways in the enclosure's
        tracks. There are two along each of the left and right edges.
        Prep the board by soldering discarded component leads as
        jumpers on the top of the PCB
        in these four positions.
        Use the minimum amount of solder possible, and use flush cut pliers to trim the solder as close as
        possible on the bottom.
        With the corners removed and the jumpers in place, fit the PCB into a slot in the enclosure
        (the clearance is tight)
        and confirm that
        the front and back panels can be screwed down with the provided M3.5 machine screws.
    </p>
    <p>Again, this prep is easier to do before you solder any components to the board.</p>
    <h2>Prep the MK-1102 Aux circuit board</h2>
    If you are building the MK-1102, there is a second circuit board. The aux circuit board needs to be prepped the
    same way as the main PCB. Cut out
    its corners and add the four anchor resistor jumpers and confirm both boards can be installed with the enclosure
    covers installed. With no other components installed, it does not matter yet what orientation you use to test
    the clearance. For reference, the
    final installation will leave one empty enclosure slot between the two boards, and the two boards mounted
    with their tops "out" (i.e. the tops facing away from each other, and the undersides of the two boards
    facing each other.)
    <p>
        For the MK-1102 configuration, two more notches are required to
        provide
        clearance for the 8 conductor ribbon cable interconnect. One notch is needed
        on each circuit board.  Remove about
        1mm of PCB material wide enough to pass the ribbon cable.
    </p>
    <p>
        Main board view from bottom (solder side.) Notch the board
        in the shape of the copper rectangle.
        <img width='20%' src='Main8pinCutout.png' alt='Main8pinCutout.png' />
    </p>
    <p>
        Aux board view from bottom (solder side.) Notch the board
        in the shape of the copper rectangle.
        <img width='20%' src='Aux8pinCutout.png' alt='Aux8pinCutout.png' />
    </p>
    <p>
        If it looks to you like the notches on the two
        boards don't line up with each other, then consider the final mounting orientation where
        the solder sides of the boards face each other.
    </p>
    <h2>Assemble the components to the PCBs</h2>
    <p>
        The PCB is designed for manual soldering.
        All connections you make are through-hole and the closest pins are 1/10" from each other. The order of
        these steps is mostly in order of height above the PCB. The main exception is that the components
        with leads to bend are left to last.
    </p>
    <p>
        If you are using 16 pin IC sockets for U3,U4 and/or U5 (on the main board) or U11, U12 and/or U13
        (on the aux board),
        They are most easily installed at this point. (We have no recommendation for or against IC sockets.)
    </p>
    <p>
        Install the 1/8" stereo jacks. Five of them are on the main board, or three on the aux board. Solder
        only two pins from the underside first,
        then press the jack down while reheating to ensure it is fully seated against the PCB. This is important to establish
        the necessary alignment between the jacks and the holes on the enclosure.
        The PCB hole pattern accomodates either the SJ-3504 (specified in the parts list) or the SJ-3505 part.
    </p>
    <h3>The Breakout boards</h3>
    The Adafruit FTDI232H board, and the Arduino Pro Mini are called "breakout boards" because
    they consist of many surface mount parts already assembled to a PCB that has
    holes for a header connector to mate it with a through-hole board. That is, it "breaks out"
    the surface mount parts to connectors that humans can solder by hand.
    <p>
        The Adafruit FTDI232H board comes with headers. <b><i>Do not use them</i></b>. The
        FTDI232H board must
        be mounted using the header parts as specified in the parts list in order to match the spacing in
        the drilling templates. For both the Adafruit board, and the
        Arduino board, there are a lot of headers to solder that may not necessarily line up with each other
        when loosely assembled. To ensure
        they do line up when soldered, one at a time, assemble each board
        to the main PCB in the order below, once for the Adafruit board
        and once for the Arduino:
    </p>
    <ol>
        <li>
        Cut all the necessary headers, both the male versions to connect to the break out board and
            and the female versions that connect to the main PCB, to the proper number of pins.
        <li>
        Push all the mating pins together, and into the main PCB, and through their matching pins on the Arduino
            or Adafruit board. Do not solder
            anything yet.
            (In both cases there are some holes in the breakout board that do NOT have mating holes on the main PCB.
            However, make sure
            ALL the main PCB holes have connecting pins as the main PCB holes are all used!) For the Arduino board,
            don't overlook the 4
            pins that are not along the edges.
        <li>
        With the main PCB upside-down, solder ONLY two diagonally opposing corner pins.
        <li>
        Flip the main PCB rightside-up while holding the breakout board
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
        <li>
        Repeat all these steps for the other breakout board.
    </ol>
    <p>The buzzer has a lead marked + that must be installed in the correspondingly marked PCB hole.</p>
    <p>The 7805 regulator has to be bent over towards the crowbar diode to clear the enclosure.</p>
    <h2>Loading the Arduino Firmware</h2>
    Note that programming the Arduino Pro Mini is done with the breakout board REMOVED from the
    MK-1101 (or MK-1102.) Simultaneous connection of USB power to both the Arduino programming
    header and the Adafruit micro-USB must
    <i>never</i> happen.
    <p>Download and install the <a href='http://www.arduino.cc/en/Guide/Windows'>Arduino IDE</a>.</p>
    <p>
        Download the <a href='/w5xd/MK1101/blob/master/MK1101.ino'>firmware</a>. If your browser displays
        rather than downloads
        the firmware on a left mouse click, then use right mouse instead
        and find a menu entry that saves a copy of the file on your PC.
    </p>
    <p>
        In the Arduino IDE, use File Open to open MK1101.ino. Then fill out the Tools
        menu as highlighted here.
    </p>
    <p>
        <img src='IDE-screen.png' alt='IDE-screen.png' /></p>
    <p>The Board is the "Arduino Pro or Pro Mini" and the Processor is the "ATmega328 (5V, 16MHz).</p>
    <p>In the Sketch Menu, choose "Verify/Compile".</p>
    <p>
        With the USB to serial programming header connected (labeled as USB UART 5V in the
        <a href='/w5xd/MK1101/blob/master/pdf/MK1101-parts.pdf'>parts list</a>)
        choose the Sketch Menu/Upload.
    </p>
    <h2>Prep the enclosure</h2>
    <p>
        The tapping tool is required because the specified Bud enclosures come with threads that have been painted. We were unable to
        get the provided machine screws to thread into the holes without removing the paint, and the tool of choice for
        paint removal is the matching tap. The box has 16 threaded holes to clear. (Really, 16? Yes, the front panel has 4 threaded
        holes to capture its four screws that then thread into 4 more holes in the main box. The back panel is identical to the
        front, for a total of 16 holes.) Allocate about half an hour to clearing the paint from the holes.
    </p>
    <p>
        The enclosure front and back panels are drilled using <a href='/w5xd/MK1101/blob/master/pdf/MK1101-drilling-template.pdf'>these templates</a>.
        Print the page on a printer. Be sure to use "Print Actual Size" and disable any "Scale to Fit" option when
        printing! The template printout has templates for both the MK-1101 and MK-1102. Cut out the front panel
        and back panel templates for the variant you are building, taking care to
        match the height and width very closely. Use scissors to cut away the corners
        of the template such that it will fit into the recess on the <i>inside</i> of the front/back panel.
        The critical dimensions are the total height and width. The corner cut out dimensions are not critical.
        You just need to cut away enough of the corner for the paper to press neatly to the bottom of the
        recess. Cellophane tape will hold the template in place while you center punch the various hole
        positions.
    </p>

    The MK-1101 enclosure manufacturer's photo.
    <p align='center'>
        <img src='http://media.digikey.com/Photos/BUD%20Industries%20Photos/MFG_EXN-23353-BK.jpg'
            alt='http://media.digikey.com/Photos/BUD%20Industries%20Photos/MFG_EXN-23353-BK.jpg' />
    </p>
    The MK-1102 enclosure manufacturer's photo.
    <p align='center'>
        <img src='http://media.digikey.com/Photos/BUD%20Industries%20Photos/MFG_EXN-23356-BK.jpg'
            alt='http://media.digikey.com/Photos/BUD%20Industries%20Photos/MFG_EXN-23356-BK.jpg' />
    </p>
    <p>
        The dashed lines in the template are center lines and do not correspond to any features
        to drill, nor to any features on the undrilled panel. Look carefully at the two panels provided with the enclosure. They are identical to each other,
        so either can be used for front or back, but they are <i>not</i> symmetrical up versus down.
        The slight cutout on the longer side of each panel designates its down direction. This goes
        for both the MK-1101 an MK-1102, even though the two devices have different size panels from
        each other.
    </p>
    <p>
        Use the templates to center punch all the holes on the inside surface of the panel. Drill out
        the hole with a small drill first, all the way through, with the one exception. The
        divot for the potentiometer locking pin is <i>not </i>drilled through.
    </p>
    <p>The two PCBs in the MK-1102 are mounted back-to-back.</p>
    <p align="center"><img width="33%" src="MK1102-open.jpg" alt="MK1102-open.jpg"/></p>
    <h3>MK-1101 back panel</h3>
    <p>
        The templates are to be placed on the <i>inside</i> of the enclosure panels. Drill pilot holes from the
        inside out. See the photo for the MK-1102, below. The 7mm holes can be drilled with a 9/32" bit.
    </p>
    <ul>
        <li>There are 5 holes for the stereo jacks. A 1/4" hole will pass the jack, but, having used a hand drill to
            drill the pilot holes, I had to enlarge to 17/64" to get all the jacks through their holes.
        </li>
        <li>Slot for the micro-USB. I drilled 3/16" and used a file to widen it until the
            micro-USB connector could be inserted.
        </li>

    </ul>
    <h3>MK-1101 front panel</h3>
    <ul>
        <li>
        One hole for the paddle input
            stereo jack. 1/4"
        <li>
        One hole for the L/R switch: 13/64"
        <li>
        One 7mm hole all the way through for the speed pot, plus a 1/16" diameter divot
            to drill to only 1mm depth for its locking pin.
    </ul>
    <h3>MK-1102 back panel</h3>
    <p>
        The drilling templates are to be used from the <i>inside</i> surface of the
        enclosure panels. Drill the pilot holes from the inside out.
    </p>
    <p align='center'>
        <img src='MK1102-Templates.png' alt='MK1102-Templates.png' /></p>
    <ul>
        <li>
        5 holes in one row for the
            stereo jacks. A 1/4" hole will pass the jack, but I
            used a hand drill and had to enlarge to 17/64" to get all the jacks through their holes.
        <li>
        3 more holes for stereo jacks in the second row.
        <li>
        Slot for the micro-USB. I drilled 3/16" and used a file to widen it until the
            micro-USB connector could be inserted.
        <li>
        7mm hole for the 12VDC power connector.
    </ul>
    <h3>MK-1102 front panel</h3>
    The MK-1102 front panel has the same set of holes, but on a different vertical centerline, as the MK-1101.
    <h3>Silk screens</h3>
    I sent
    <a href='/w5xd/MK1101/blob/master/pdf/MK1101-lettering.pdf'>this PDF file</a> to
    <a href='http://CustomRubOnTransfers.com'>http://CustomRubOnTransfers.com</a> and
    specified the Stock Color "Process Blue C".
    <h2>Checkout</h2>
    <p>
        Read the <a href='https://learn.adafruit.com/adafruit-ft232h-breakout/serial-uart'>Adafruit documentation</a>
        regarding getting the FTDI drivers operating properly.
        The Adafruit board can safely be plugged in with microUSB while not plugged into
        the MK-1101, and this is the recommended way to start.
        Confirm a COM port is assigned in this way. Then plug the
        Adafruit board into the MK-1101 and reconnect the micro USB and confirm
        the COM port remains assigned.
    </p>
    The MK-1102 has a crowbar diode on its 12VDC input to protect itself from a reverse polarity DC input.
    Wire the connecting plug backwards, and the MK-1102 presents a short circuit up to about 5A.
    Check that positive input on its 12VDC center pin, and do
    <b>not</b> use an unfused 35 ampere supply for testing!
    <p>Test with WriteLog using the <a href="Connections">instructions for connecting the MK-1101 and MK-1102</a></p>
