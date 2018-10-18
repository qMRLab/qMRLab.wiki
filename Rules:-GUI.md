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

## Adding buttons to the GUI panels
* By default, the 3 secondary GUIs (`src/Addons/SingleVoxel/Sim_Single_Voxel_Curve_GUI.m`, `src/Addons/SimVary/Sim_Sensitivity_Analysis_GUI.m` and `src/Addons/SimRnd/Sim_Multi_Voxel_Distribution_GUI.m`) first check the buttons that are specified in the models properties `Model.Sim_Single_Voxel_Curve_buttons`