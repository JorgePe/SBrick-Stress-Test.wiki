Welcome to the SBrick-Stress-Test wiki!

Tips
* You can control multiple SBricks by starting  several scripts

Technical issues/limitations
* Window size «not dynamic»
* Latency might be reduced a bit if we don't have to «call» gatttool all the time... perhaps a background process and pipes?
* PERIOD is a property of the SBrick but it should be a property of the Tool
 
Nice-to-have features
* BLE scanning for GUI SBrick selection
* Quick Drive protocol (not available for fw 4.0) - shorter and fewer gatttool commands so (hopefully) better lattency
* read the SBrick internal watchdog and if necessary adjust PERIOD accordingly
* GUI and Command Line Options for all internal variables
* Custom slide bars: non-linear(logarithmic, preset values), dead-zone
* Multi-SBrick control
* Record and Play
* Software-side temperature threshold triggering "Stop All" command
* Keyboard mappings
* Gamepad, Wii Nunchuck, Kinect :)
