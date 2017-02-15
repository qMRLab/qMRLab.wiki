# Interface
When you first launch qMTLab, you will be presented with a blank interface. The interface consists of three columns, or panels. On the left, you have the Menu panel, in the center you have the Main panel, and on the right, in a separate floating window, you have the Options panel.

[[images/Fig1.png]]
Figure – The qMTLab graphical user interface. Left column: Menu panel; Center column: Main panel; Right window: Options panel.


## Menu panel
The Menu panel is where you can choose the task you want to perform. It is divided in three sections: Method, qMT Data Fit and qMT Data Simulator.

### Method
At the top, you will find a drop-down menu where you can choose the qMT acquisition method that you want to be working with. You can choose between ‘SIRFSE’ for selective inversion recovery-fast spin echo, ‘SPGR’ for the MT spoiled gradient echo or ‘bSSFP’ for balanced steady-state free precession. Note that the Options panel will update to the appropriate window according to your selection.

If you plan to be working mainly with a particular method, select it from the drop-down menu first, and the click on the ‘Set Default’ button next to it. Next time you open qMTLab, your preferred method will be selected by default.

Clicking on the ‘Open Options Panel’ below the method drop-down menu will open the Options panel window and set its position on the right side of the Main panel. This is useful to bring back the Options panel window to the front if it’s hidden behind another window, to reset its position if you have resized the windows, or to reopen it in case you closed it.

### qMT Data Fit
Clicking on the light gray ‘Fit qMT Data’ button will change the Main panel to the Fit qMT Data view. This is where you can load your qMT data files for fitting and for viewing the resulting parameters maps. Refer to section 3 for more information.

Click the big ‘Fit Data’ button only when you have selected your data files, set up your protocol and fitting options and are ready to begin the fitting process, which, depending on the size of your data and the MT method, can take from a few minutes to a couple of hours. The ‘Save Results’ button will prompt you to save a .mat file with the results of your data fit. ‘Load Results’ will load previously saved results and display them.

### qMT Data Simulator
The three light gray buttons allows you to choose between three different data simulation mode: ‘Single Voxel Curve’, ‘Sensitivity Analysis’ and ‘Multi Voxel Distribution’. Clicking on any one of these buttons will bring the corresponding interface to the Main panel. When any of these interface are active, click the big dark gray ‘Simulate Data’ button will launch the simulation using the current setting. The ‘Save Results’ button will prompt you to save a .mat file with the current simulation results. ‘Load Results’ will load previously saved simulation results and display them in the appropriate panel.

The Single Voxel Curve panel is a simple interface to simulate MT data from a single voxel, using the defined MT parameters and protocol. It is the fastest way to evaluate various acquisition protocol, the performance of the model and fitting options. Refer to section 4.1 for more information.

The Sensitivity Analysis simulation allows you to systematically vary one MT parameter, over a defined range and number of points, while keeping the others fixed. For each simulated data point, noise is added with a given SNR, and the fit is run multiple times while adding Gaussian noise. This allows you to evaluate the variance of the fit at each point. When the simulation is done, a plot shows any variable input parameters as the independent variable, as well as the mean values and variance of any fitted parameters. Refer to section 4.2 for more information.

The Multi Voxel Distribution is a tool to simulate any number of voxels, where any parameters combination are allowed to be varied simultaneously. You can choose how many voxels to simulate and which parameters are to be normally distributed, with its mean value and variance. The results can be displayed in a number of ways such as distribution histograms, scatter plots of input vs fitted parameters, error histograms, etc. Refer to section 4.3 for more information.

## Main panel
The Main panel is where the simulation or fit results are displayed. The view for this panel changes correspondingly to the task selected in the Menu panel. 

## Options panel
This is where you can set up all the parameters that are related to the simulation, the fitting and the protocol. The Options panel is displayed in a separate window than the Menu panel or Main panel. This is because each qMT acquisition method has its own particular options, and this window needs to be changed correspondingly. It can also be closed at any time, if it is not currently needed, to provide for a simpler interface. The Options panel consists of three sub-panels: ‘Simulation’, ‘Fitting’ and ‘Protocol’. At the bottom of all these sub-panels you will find buttons to ‘Reset’ the changes you made, ‘Save’ the current settings as a .mat file, ‘Load’ a .mat file of settings, or go back to the ‘Default’ settings. See section 5 for more information.

### Simulation
This is where you set up all the options related to the simulations. At the top of this group, the ‘MT parameters’ table is where you define all the parameters that describe the two-pool model of MT. You will also find options that are specific to how the simulation is actually performed. More info in section 5.1.

### Protocol
Here you define the acquisition protocol that you wish to use for simulation, or in the case of data fitting, the protocol you used to acquire the data. See section 5.2 for more information.

### Fitting
This is where you set up your fitting options. The fit parameters table lists all the variables that are available for fitting in the current method, a tick box to select which variables are to be held fixed, a starting value and lower/upper bounds. Depending on the method, additional options may be available. See section 5.3 for more information.
