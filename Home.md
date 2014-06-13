**Features**<BR>
-Generates output that can be directly solved with the openEMS FDTD field solver<BR><BR>
-Graphically manage simulation parameters configurations for multiple projects.<BR><BR>
-Microstrip calculator aids in converting to/from lumped element / distributed elements<BR><BR>
-1 and 2 port planar (e.g. microstrip) pcb devices can be designed using eagle cad pcb design software.  Currently, only Gaussian excitation with lumped element terminations are supported.<BR><BR>
-pcb thickness can be re-scaled upon import from eagle cad / hyperlynx / hyp2mat conversion.<BR><BR>
-easy mesh generation.  automatic in most cases.<BR><BR>
-post processing converts time-domain output from the field solver to frequency domain via FFT.  Currently, output includes s-parameter plots s11,s21.  Annotated Smith chart generation, and Touchstone s1p and s2p output for import to a circuit simulator such as QUCS.  The outputs are generated on a user-programmable period throughout the entire simulation.  The user can monitor and decide if the simulation should be aborted early for modifications.<BR><BR>




**jPCBSim Screen Shots**

![Inverted F Example T](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/examples/default/results/model_top.gif)

![Inverted F Example B](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/examples/default/results/model_bottom.gif)

![S-Parameter Plot](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/examples/default/results/s-param.png)

![Smith Chart Plot](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/examples/default/results/smith_invertedF.gif)

![Experimental Planar Band Pass Filter](https://raw.githubusercontent.com/tvelliott/jPCBSim/master/src/jPCBSim/icons/icon1.png)
