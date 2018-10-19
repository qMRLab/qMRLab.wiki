![](http://www.pvhc.net/img104/uydmsetxnrfeyiqztzzy.png)
## Dynamic Behavior 
* For Simulations, qMRLab reads the prefix of the Models' methods.
if prefix "Model.Sim_*" and exist file "Sim_*_GUI.m" --> it creates a button in the GUI
* Model.buttons properties (cell array) are read in Custom_optionGUI:
  * `Custom_optionGUI` Calls `GenerateButtonsWithPanels` --> create buttons. See `help GenerateButtonsWithPanels`
  * read buttons using `button_handle2opts.m`
  * Call Model method `Model.UpdateFields` 
* if `Model.VoxelWise=1`: FitData will provide 1D data (1 voxel) to `Model.fit``
  otherwise, it will provide 4D data.

## Adding elements to the Options section of the GUI panels
* By default, the 3 secondary GUIs (`src/Addons/SingleVoxel/Sim_Single_Voxel_Curve_GUI.m`, `src/Addons/SimVary/Sim_Sensitivity_Analysis_GUI.m` and `src/Addons/SimRnd/Sim_Multi_Voxel_Distribution_GUI.m`) first check the options that are specified in this model property: `Model.Sim_Single_Voxel_Curve_buttons`
  * this means that all 3 GUIs for a particular will by default have the same options (e.g. a modifiable parameter such as SNR, or a toggle button)
* In the case where you would like to add a push button that does something when clicked
  * Add the push button option to `Model.Sim_Single_Voxel_Curve_buttons` in the main model file e.g. `Sim_Single_Voxel_Curve_buttons = {'SNR',50,'Update input variables','pushbutton'};`
  * For now, there's a generic callback function, which will be executed upon clicking. You can see how this is done in each of the GUI files, under `ModelSimOptions_Callback`
  * This callback function in turn, calls the `Model.SimOpt` function where you can specify what happens when that button is clicked (see `src/Models/T1_relaxometry/inversion_recovery.m` for an example)
  https://github.com/neuropoly/qMRLab/blob/6a552eb10ed24e843c0e9e9f53606a66109ee876/src/Models/T1_relaxometry/inversion_recovery.m#L92-L94

  * and for now, the callback function then updates the Parameter table (i.e. the inputs to be used for each of the simulation GUIs) if it's been changed
  * this currently works for a single push button but likely has to be modified if you would like additional ones
