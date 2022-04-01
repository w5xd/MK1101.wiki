<h2>Connections</h2>
<p>There are two connections you must make to the MK-1103 and a
third required for the MK-1104.</p>
<p>1. You must connect the USB-C from your PC to the keyer. Use WriteLog&#8217;s 
Setup Port&#8230; menu to indicate which COM 
port you are using on your PC. Version 10.10 or newer of WriteLog is required. In the
same menu, select the W5XD multi+ keyer to the lower left.</p>
<p style="text-align: center;"><img title="PortSetup" src="http://writelog.com/SO2R/portset.png" 
alt="portset.png" /></p>
<p>At this point you can test whether the keyer is connected properly: after an OK to the
Setup Ports dialog, look at the status line at the bottom of the main WriteLog screen. It 
should read out the keyer speed in WPM. Change the speed with Page up/Page down. If it 
says &#8220;timeout&#8221;, then step (1) or (2) is not correct yet. (It is possible to 
configure WriteLog to not have the status line at the bottom of the screen. Use the View
menu to turn on the Status Bar check mark.)</p>
<p>If it says &#8220;timeout&#8221; you can confirm the power is connected OK by connecting 
the remote cw speed/left-right switch and toggle the L/R switch a few times. Listen for the 
relays in the keyer to switch. (only for the MK-1104.)</p>
<p>2. You must use the multi-keyer to generate CW to enable the keyer&#8217;s other features. 
This means the only CW output will be from the CW L and R connectors on the keyer (or, 
alternatively on the MK-1104) the TTL levels on pins 17 of the Antenna Relay 25 pin D connectors.</p>
<p>3. Power (only for the MK-1104.) The MK-1104 requires between 7.5V and 12V DC in positive polarity. The keyer 
draws about 100 mA.</p>
<p>On the L/R CW and PTT connectors, the outputs are on stereo jacks with an isolated ground. The 
tip goes to your rig&#8217;s positive side, and the ring goes to your rig&#8217;s ground. 
The keyer ground should go nowhere.</p>
<p>4. You may connect CW paddles to the keyer.</p>
<p>5. You may connect receiver audio to Rec Aud L and R, which the keyer will route to HD 
PH for your headphones. (MK-1104 only.)</p>
<p>6. You may connect a rig&#8217;s PC control port to the Rig connector. This way, a single 
COM port supports both PC control of a rig and control of the multi-keyer.</p>
<p>7. You may connect to the antenna relay, PTT, and/or CW outputs or Ant Relay separately 
for L and R rigs. (25 pin D connectors only on the MK-1104.)</p>
<p>8. The keyer has a CW side buzzer controlled by INI file options from WriteLog.</p>
<p>9. The keyer comes with a CW speed knob and a manual
Left/Right toggle switch on the front panel. Both of these functions are operational 
even if WriteLog is not running.</p>
<h3>PTT Setup</h3>
<p>The MK-1100 through MK-1104 all have both left radio and right radio PTT outputs.
The MK-1104, for each radio, has 
a TTL level on the 25 pin LPT jack. All have optically isolated on/off outputs in mini stereo
jacks. The TTL output and the on/off output are internally connected to each other and have
the same signal on them. The keyer outputs either on the left or the right radio under 
control of WriteLog, which can be overridden by the manual toggle switch. The PTT and the 
CW output always go to the same radio.</p>
<p>Three different actions may cause the multi-keyr to turn on its PTT, and you may use
WriteLog&#8217;s CW PTT Setup Dialog to set the keyer&#8217;s behavior:</p>
<p style="text-align: center;"><img src="http://writelog.com/SO2R/SetupCwPtt.png" 
alt="SetupCwPtt.png" /></p>
<p>1. If you activate the foot switch, the keyer turns on PTT for as long as the 
foot switch is closed.</p>
<p>2. If you have the WriteLog CW PTT Setup dialog PTT Control configured for &#8220;LPT pin
16&#8221;, WriteLog will command the keyer to turn on and turn off PTT on all of
WriteLog&#8217;s CW transmission.</p>
<p>3. Also if you have &#8220;LPT pin 16&#8221; set, WriteLog sets up the keyer to
turn on its PTT when you do paddle inputs on the keyer.</p>
<p>There are two bugs in WriteLog prior to version 10.38 that affect the way you want
to set this up:</p>
<p>1. Prior to 10.38, WriteLog would send the PTT command on CW transmissions regardless
of the PTT Control setting in this dialog. In 10.38 and later, the keyer obeys 
this dialog and sets PTT only if the &#8220;LPT pin 16&#8221; setting is on.</p>
<p>2. Prior to 10.38, the keyer will not turn on PTT if you use paddle input
unless you also set the PTT to CW delay non zero. 10.38 and later will command
the keyer to turn on PTT on paddle input if you set the PTT Control to &#8220;LPT
pin 16&#8221; and will honor the zero delay setting.</p>
<h3>Cable Documentation</h3>
<p>The diagram shows the isolated ground wiring for the keyer&#8217;s PTT and CW 
outputs, which are on miniature stereo phone jacks.</p>
<p><img title="cables" src="http://writelog.com/cwkeyer/cables.jpg" alt="" 
width="80%"  /></p>
<p>Note that in many stations&#8211;especially for modern positive-keyed 
transceivers&#8211;the isolated ground available on the stereo CW output 
and PTT output jacks is not needed, and you can substitute a less expensive 
and off-the-shelf monophonic connector and cable assembly (a connector that
has no &#8220;ring&#8221; contact) for the CW and for the PTT cables in your
station.</p>