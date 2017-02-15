qMTLab provides a convenient interface to fit your qMT data and visualize the parameters maps. To ensure that the results are successful, you’ll need to define the appropriate protocol, as it was used for data acquisition, and to format your qMT data in the way qMTLab expect it to be.

Figure – Data fitting interface, showing a B1 map before the fitting process is started

1. Select the acquisition method of your qMT data using the ‘Method’ drop-down menu in the Menu panel.
2. In the Menu panel, click on ‘Fit qMT data’ to display the fitting interface in the Main panel. 
3. Enter a name for your study in the ‘Study ID’ box.
4. Load your MT data by clicking the browse button beside the ‘Data:’ line, or enter the full file path to it in the textbox. 
5. If you have a Mask / R1 / B1 or B0 map, load them using the browse button or by entering the full file path in the appropriate text box. You can view any of these maps by click its ‘View’ button.
6. Define or load the appropriate protocol in the Options panel (see section 5.2 for details).
7. Define your fitting options in the Options panel (see section 5.3 for details).
8. In the Menu panel, click on ‘Fit data’ to start the fitting process.
9. Once the fitting is done, a temporary file will be saved in the ‘FitResults’ subfolder of the current working directory. You can save the current fit results elsewhere by clicking ‘Save Results’ in the ‘qMT data fit’ section of the Menu panel.
10. Use the controls in the ‘Fit Results’ section to visualize the results (see section 3.3 for details).

Note: You can place all your files (e.g. MTdata.nii, R1map.nii, Mask.nii, Protocol.mat, FitOpt.mat) in a directory, then use the ‘Set working directory’ button to select this directory. All data fields and protocol/fitting options will be filled automatically.

Note: You can preview the fitted curve for a selected voxel by using the “View Data Fit” button. First click ‘View’ beside the MTdata file field, use ‘Cursor’ button to activate voxel selection mode, select a voxel to preview and click ‘View Data Fit’.

