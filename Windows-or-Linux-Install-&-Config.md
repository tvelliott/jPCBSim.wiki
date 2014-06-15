**1)**<BR<BR>
First step is to download and install openEMS, hyp2mat (part of the openEMS project), and paraview.<BR><BR>
[openEMS Home Page](http://openems.de/start/index.php)<BR>
[Paraview Home Page](http://www.paraview.org/)<BR>

**2)**<BR><BR>
Download the [jPCBSim Snapshot 2014-06-15  (zipped dist folder)](https://github.com/tvelliott/jPCBSim/raw/master/jpcbsim_snapshot.zip) and unzip.  If you have Java 1.7.x installed, then the software can be started by clicking on jPCBSim.jar in the dist folder, or 'java -jar jPCBSim.jar' inside the dist folder.

<BR>
**3)**<BR><BR>
Select Edit/Preferences in jPCBSim and define the locations of the openEMS,paraview binaries, and specify and folder that will contain your projects.
![file location config](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/images/windows_config.png)<BR>
**Configuring Locations Of External Binaries (Windows)**<BR><BR>

![file location config](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/images/linux_config.png)<BR>
**Configuring Locations Of External Binaries (Linux)**<BR><BR>

**4)**<BR><BR>
<strike>Exit the application.  Create a 'default' folder inside of your configured project folder.  Copy this file to the default folder: [default_pcb.m] (https://github.com/tvelliott/jPCBSim/raw/master/examples/default/default_pcb.m).  Even better, copy all the files from examples/default into the newly created default folder.  The next time you start jPCBSim the 'default' project should be loaded.  This will all be handled automatically in a future version.</strike> created automatically now.