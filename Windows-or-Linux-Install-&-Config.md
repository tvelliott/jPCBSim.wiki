**1)**<BR<BR>
First step is to download and install openEMS, hyp2mat (part of the openEMS project), and paraview.<BR><BR>
[openEMS Home Page](http://openems.de/start/index.php)<BR>  For now, please build from the local fork of openEMS to prevent a bug when using dispersive materials.  https://github.com/tvelliott/openEMS-Project
[Paraview Home Page](http://www.paraview.org/)<BR>

**2)**<BR><BR>
Download the [jPCBSim Snapshot 2018-09-15  (zipped dist folder)](https://github.com/tvelliott/jPCBSim/raw/master/jpcbsim_snapshot.zip) and unzip.  If you have Java 1.8.x installed, then the software can be started by clicking on jPCBSim.jar in the dist folder, or 'java -jar jPCBSim.jar' inside the dist folder.

<BR>
**3)**<BR><BR>
Select Edit/Preferences in jPCBSim and define the locations of the openEMS,paraview binaries, and specify and folder that will contain your projects.
![file location config](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/images/windows_config.png)<BR>
**Configuring Locations Of External Binaries (Windows)**<BR><BR>

![file location config](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/images/linux_config.png)<BR>
**Configuring Locations Of External Binaries (Linux)**<BR><BR>

**4)**<BR><BR>
The default project will be created in the project folder specified if it does not already exist.  You are now ready to press the 'Simulate' button.  As the simulation progresses, try switching between the Console, Smith Chart, and S-Parameter tabs.  
