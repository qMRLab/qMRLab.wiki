# Simulation
* qMRLab reads the prefix of the Models' methods.
if prefix "Model.Sim_*" and exist file "Sim_*_GUI.m" --> it creates a button in the GUI
* Model.buttons properties (cell array) are read in Custom_optionGUI:
  * Calls `GenerateButtonsWithPanels` --> create buttons
  * read buttons using `button_handle2opts.m`
  * Call Model method `Model.UpdateFields` 