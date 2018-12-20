![](http://www.pvhc.net/img104/uydmsetxnrfeyiqztzzy.png)

## GUI Basics 

qMRLab GUI has two windows: **The main window** and **the options window**. For clarity, these windows will be referred as **`mainGUI`** and **`optionsGUI`** in this documentation, respectively.  

#### **The `mainGUI` is populated by:**

- Method selection dropdown menu <br><br>
- `Open Options panel` button <br><br>
- **`qMR Data Fit panel`** (button group) 
     - `Fit Data` 
     - `Save Results`
     - `Load Results`<br><br>
- **`qMR Simulator panel`** (button group) 
     - `Multi Voxel Distribution` 
     - `Sensitivity Analysis`
     - `Single Voxel Curve`<br><br>
- **`Fit qMRI data panel`**
     - **`Data panel`** (loader)
     - **`Fit Results panel`** (viewer)

#### **The `optionsGUI` is (`<uipanel29>`) populated by:**

- **`Protocol panel` (`<<ProtEditPanel>>`)**
     - If available, contains sub-panels pertaining to the selected method. <br><br>

- **`Options panel` (`<<OptionsPanel>>`)**
     - If available, contains sub-panels pertaining to the selected method. <br><br>

- **`Fitting panel` (`<<FitOptEditPanel>>`)**
     - If available, contains sub-panels pertaining to the selected method. <br><br>

***

## Governance of Dynamic Behavior 
### Static Panels 

Off all the panels, some are fixed and do not change any visible attributes depending on the selected method. These static panels are: 

- **`mainGUI`**
     - **`Method selection dropdown`** 
     - **`qMR Data Fit panel`** (button group)
     - **`Open Options Panel`** (button)
     - **`Fit Results panel`**<br><br>

- **`optionsGUI`**
     - All panels in the `optionsGUI` are dynamic but the `Save`, `Load`, `Default` and `Help` buttons located at the bottom of the `Options panel`. Therefore, `visible` attribute of the `Options panel` in the `optionsGUI` must be always set to `true`. 

### Dynamic panels 
Dynamic panels, on the other hand, changes GUI components they contain depending on the selected method. For example, `Data panel` changes upon method selection from dropdown menu to load required and optional inputs. Note that not only the components they contain, but also their visual attributes (e.g. required data label is black and optional data label is light gray) are subjected to change.   

[Rules for defining `MRIinputs`](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-1-mriinputs) is a good example:

- Number and label of data browsers are determined by the `MRIinputs` attribute. 
- Input is regarded as optional if you define it in parentheses in the method's header comments. Visual attributes of these labels are then set (black if required, light gray if optional) accordingly.

Many of the dynamic behaviors are set seamlessly as long as you follow the [guidelines for adding a new model](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model). However, you would like to add some `customized dynamic behavior` for a method.

#### Customizing the behavior of dynamic panels 

##### Simulation components 

To understand if a simulation is associated with a given model, qMRLab looks at the prefix of the methods described for that model. The following condition must be fulfilled for a simulation button to appear in the `qMR Simulator panel`: 
- `Model.Sim_xxx` prefix exists in the list of methods 

Here, `xxx` stands for one of the following simulation types currently available in qMRLab: 

- Sensitivity analysis
- Multi-voxel distribution 
- Single-voxel curve 
- Optimize protocol 

A given model can describe methods for some, all or none of these simulations. Note that there is an `*.m` and `*.fig` file associated with each of these simulation types. If you'd like to add a new type of simulation, you need to add `*.m` and `*.fig` under the `src/Addons/new_sim_folder/`.  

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

***

Below is the JSON-like formatted list of model properties that are going to affect GUI layout. 

```
  "GUI related Props": {
    
--->  "MRIinputs": {
      "GUIpurpose": "To create data input boxes with browse pushbutton at the Data panel of main GUI",
      "format": "{'Input1','Input2',...}",
      "format_casting": "cell array",
      "note": "First entry (Input1) is assumed to be the main qData for voxelwise models."
       },

--->  "buttons":{
      "GUIpurpose": "To generate OptionsPanel (of the OptionsGUI) buttons for the class",
      "format": "{'<button_name>','<custom_entry>',...}",
      "format_casting": "cell array",
      "custom_entry": {
        "logical": "true/false will give a checkbox",
        "cell array": "e.g. {'a','b','c'} will give a dropdown with a, b and c.",
        "numeric": "This will generate an entry box that accepts one value only",
        "numeric array": "e.g. [1 2 3] will generate a 1X3 table entry ",
        "pushbutton": "When <custom_entry> is 'pushbutton', a push button will be generated"
      },
      "panel": "Panels are to group buttons together. Scoping buttons in a panel is achieved by 'PANEL' key.",
      "panel_format": "{'PANEL','panel_name','number_of_buttons_in_panel',<button_name>,<custom_entry>,...}"
       },

--->  "tips":{
      "GUIpurpose": "To show tips for option panel buttons on hover.",
      "format": "{'<button_name>','<tip_explanation>',...}",
      "format_casting": "cell array",
      "note": "<button_name> in this property must be identical with that of buttons property."
       },

--->  "Prot":{
      "GUIpurpose": "To populate ProtocolsPanel (of the OptionsGUI) with UIObjects to collect protocol metainfo",
      "format": "struct('<board_name1>',struct('Format',{{<Format_array>}}, 'Mat', <Mat_array>)), '<board_name2>', struct(...),...)",
      "format_casting": "struct of structs",
      "<Format_array>": "{{<Format_name1> ... <Format_nameN>}}",
      "<Mat_array>": "[Mat_val1 ... Mat_valN]",
      "Note": "<Format_array> and <Mat_array> should have itentical lengths (N)."
      }
 
 }
```