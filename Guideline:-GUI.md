![](http://www.pvhc.net/img104/uydmsetxnrfeyiqztzzy.png)

***
<details><summary> <b>GUI Basics</b> </font> </summary>
<p>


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

#### **The `optionsGUI` is populated by:**

- **`Protocol panel`**
     - If available, contains sub-panels pertaining to the selected method. <br><br>

- **`Options panel`**
     - If available, contains sub-panels pertaining to the selected method. <br><br>
     

- **`Fitting panel`**
     - If available, contains sub-panels pertaining to the selected method. <br><br>

***
</p>
</details>

***

<details><summary> <b> Governance of dynamic behavior </b> </font> </summary>
<p>

### Static Panels 

Off all the panels, some are fixed and do not change any visible attributes depending on the selected method. These static panels are: 

- **`mainGUI`**
     - **`Method selection dropdown`** 
     - **`qMR Data Fit panel`** (button group)
     - **`Open Options Panel`** (button)
     - **`Fit Results panel`**<br><br>

### Dynamic panels 

Dynamic panels, on the other hand, changes GUI components they contain depending on the selected method. For example, `Data panel` changes upon method selection from dropdown menu to load required and optional inputs. Note that not only the components they contain, but also their visual attributes (e.g. required data label is black and optional data label is light gray) are subjected to change.   


Many of the dynamic behaviors are set seamlessly as long as you follow the [guidelines for adding a new model](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model).

<details><summary> <b> In the mainGUI, there are two dynamic panels. </b> </font> </summary>
<p>

*** 

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Fit qMR Data panel` --> `Data panel` 

Following the [rules for defining `MRIinputs`](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-1-mriinputs) is enough to set dynamics behavior for this panel:

- Number of data browsers and their label are determined by the `MRIinputs` attribute. 
- Input is regarded as optional if you define it in parentheses in the models's header comments in class definition. Visual attributes of these labels are then set (black if required, light gray if optional) accordingly.

```diff
+ JSON-like formatted explanation:

+ "MRIinputs": {
+      "GUIpurpose": "To create data input boxes with browse pushbutton at the Data panel of main GUI",
+      "format": "{'Input1','Input2',...}",
+      "format_casting": "cell array",
+      "note": "First entry (Input1) is assumed to be the main qData for voxelwise models."
+       }

```

***

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `qMR Simulator panel`

To understand if a simulation is associated with a given model, qMRLab looks at the prefix of the methods described for that model. The following condition must be fulfilled for a simulation button to appear in the `qMR Simulator panel`: 
- `Model.Sim_xxx` prefix exists in the list of methods 

Here, `xxx` stands for one of the following simulation types currently available in qMRLab: 

- Sensitivity analysis
- Multi-voxel distribution 
- Single-voxel curve 
- Optimize protocol 

A given model can describe methods for some, all or none of these simulations. Note that there is an `*.m` and `*.fig` file associated with each of these simulation types. If you'd like to add a new type of simulation, you need to add `*.m` and `*.fig` under the `src/Addons/new_sim_folder/`.  

</p>
</details>
<br>
<details><summary> <b> In the optionsGUI, all panels are dynamic! </b> </font> </summary>
<p>

All the panels in the `optionsGUI` are dynamic but the `Save`, `Load`, `Default` and `Help` buttons located at the bottom of the `Options panel`. Therefore, `visible` attribute of the `Options panel` in the `optionsGUI` must be always set to `true`. 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Handle property of the `optionsGUI` is accessible at `handles.uipanel29`. Children of `optionsGUI`, which are `Protocol`, `Options` and `Fitting` panel are accessible in handle by the following ID's: 

- `handles.OptionsPanel`      (right half lower, by default)  
- `handles.ProtEditPanel`     (left half, by default) 
- `handles.FitOptEditPanel`   (right half upper, by default) 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Please see further details in the comments added to the `/src/Common/GUI/Custom_Options_GUI`. Below is the list of functions that are of importance for determining the dynamic behavior of GUI components: 

- `/src/Common/GUI/Custom_Options_GUI.m`
- `/src/Common/tools/GenerateButtonsWithPanels.m`
- `/src/Common/tools/genvarname_v2.m`

***

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Protocol panel`

Following the [rules for defining `Prot`](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-4-prot) is enough to set dynamics behavior for this panel. `Prot` is defined as a struct of structs, where each `sub-struct` appears as a `sub-panel` under the `Protocol Panel`.

Semantic grouping of the protocols are therefore important to provide users with an intuitive panel. For example, `TE`, `TR`, `TI` can be grouped under `Timing Parameters` sub-panel. 

If there is no `Prot` available for a given model, this panel will be empty (and set invisible). 

#### [Currently (v 2.4.0), ONLY `uitable` is made available for the protocol panel:]()
<details><summary> <b> Expand details  </b> </font> </summary>
<p>

<b>Parameter names are displayed as column or row titles.</b> 

<b>If passed as row titles</b>, row modification
buttons (`Add`, `Remove`, `Move up`, `Move down`, `Load`) <b>WON'T</b> appear. This is how you
can assign parameter names (`Prot.Format`) as row titles: 

```
... 'RepetitionTimes',struct('Format',{{'Inv (s)';'Exc (s)'}},'Mat',[6;6.7e-3]), ...
```

<b>If passed as column titles</b>, row modification
buttons (`Add`, `Remove`, `Move up`, `Move down`, `Load`) <b>WILL</b> appear <b>BY DEFAULT</b>. This is how you
can assign parameter names (`Prot.Format`) as column titles: 

```
...'Timing',struct('Format',{{'InversionTimes (s)'}},'Mat',[800e-3;2700e-3]),...
```

If you would like to pass parameter names as column titles, but don't want row modification
buttons to show up, you need to create a model attribute named `ProtStyle`. Example:

```
properties
...
...

ProtStyle = struct('prot_namespace',{{'Hardware', 'RepetitionTimes','Timing','Sequence','KSpace'}}, ...
        'style',repmat({'TableNoButton'},[1,5]));
...
...

end
```
<b>Currently available styles</b>

* <b>TableNoButton:</b> Assign this `style` value to a `prot_namespace` field within the `ProtStyle`
attribute, if you don't want row modification buttons (`Add`, `Remove`, `Move up`, `Move down`, `Load`)
to be displayed. 

<b>You can add a `tip` for per `uitable` belonging the `Protocol Panel`<b>.

Table tips pop up when user hovers a cell in the table. 
     
```
     %If there is a single table (notice the extra {} for the 'tip' ----> 

     tabletip = struct('table_name',{{'mytable'}}, ...
     'tip', {{sprintf(['table1 explanation'])}});

     % If there are multiple tables ------> 

     tabletip = struct('table_name',{{'mytable1','mytable2',..., `mytableN`}}, ...
     'tip', {sprintf(['table1 explanation']),sprintf(['table2 explanation']),...,sprintf(['tableN explanation'])});
```
</p>
</details>

```diff
+ JSON-like formatted explanation: 

+ "Prot":{
+      "GUIpurpose": "To populate ProtocolsPanel (of the OptionsGUI) with UIObjects to collect protocol metainfo",
+      "format": "struct('<board_name1>',struct('Format',{{<Format_array>}}, 'Mat', <Mat_array>)), '<board_name2>', struct(...),...)",
+      "format_casting": "struct of structs",
+      "<Format_array>": "{{<Format_name1> ... <Format_nameN>}}",
+      "<Mat_array>": "[Mat_val1 ... Mat_valN]",
+      "Note": "<Format_array> and <Mat_array> should have itentical lengths (N)."
+      }

```

***

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Fitting panel`

This panel is populated with respect to the definition of the [`equation method`](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-method-3-equation). This is commonly linked to the [`st`, `lb`, `ub` and `fx`](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-5-st-lb-ub-and-fx) properties.  

If equation is available, this panel will show `st`, `lb`, `ub` and `fx`. 

***

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Options panel`

If available, this panel contains model specific selections. Behavior of this panel is mainly governed by setting [buttons](https://github.com/qMRLab/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-6-buttons) property.

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) The `buttons` is defined as a cell array:
 
```
buttons = {'key','value', 'key', 'value'...} 
```
#### [Currently, there are five GUI elements made available for the options panel:](https://github.com/qMRLab/qMRLab/wiki/Rules%3A-GUI/_edit#currently-there-are-five-gui-elements-made-available-for-the-options-panel)

<details><summary> <b> Expand details  </b> </font> </summary>
<p>

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __Checkbox__  

**key**: Free-form. White space is accepted.<br> 
**value**: Logical (true/false | checked/unchecked by default). 

> Example: 

`buttons = {'Smoothing Option', true}` 

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __Dropdown__  

**key**: Free-form. White space is accepted.<br> 
**value**: Cell-array to define dropdown elements. 

> Example: 

`buttons = {'Fruit selection',{'apple', 'orange', 'kiwi'}}` 

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __TextBox__   

**key**: Free-form. White space is accepted.<br> 
**value**: Numeric.  

> Example 

`buttons = {'Some constant', 5.234234 }`

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __Table__ 

**key**: Free-form. White space is accepted.<br>
**value**: Numeric array. 

> Example 

`buttons = {'Padding Size', [1.4 1.4 2.8] }`

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __Push Button__

This one is the trickiest, as there is a call back to be assigned to this GUI element. Add explanation here later. 

*key*: 'pushbutton'. Fixed. 

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __Grouping GUI elements in a Panel__

You may want to create sub-panels within the `Options panel` for grouping GUI elements described above. To achieve that, following format must be respected: 

`{'PANEL','Panel Name', N,'label1','value1','label2','value2',...,'labelN','valueN'}`

where, `'PANEL'` is a fixed designation to start a sub-panel description, 'Panel Name' is the name of the sub-panel and `N` is the number of GUI elements that are going to be scoped by the sub-panel. 

```diff
+ JSON-like formatted explanation:

+  "buttons":{
+      "GUIpurpose": "To generate OptionsPanel (of the OptionsGUI) buttons for the class",
+      "format": "{'<key>','<value>',...}",
+      "format_casting": "cell array",
+      "custom_entry": {
+        "logical": "true/false will give a checkbox",
+        "cell array": "e.g. {'a','b','c'} will give a dropdown with a, b and c.",
+        "numeric": "This will generate an entry box that accepts one value only",
+        "numeric array": "e.g. [1 2 3] will generate a 1X3 table entry ",
+        "pushbutton": "When <key> is 'pushbutton', a push button will be generated"
+      },
+      "panel": "Panels are to group buttons together. Scoping buttons in a panel is achieved by 'PANEL' key.",
+      "panel_format": "{'PANEL','panel_name','number_of_buttons_in_panel',<key>,<value>,...}"
+       },

```

</p>
</details>

#### [Accessing values set by user in the `Options Panel`](https://github.com/qMRLab/qMRLab/wiki/Rules%3A-GUI/_edit#accessing-values-set-by-user-in-the-options-panel)

<details><summary> <b> Expand details </b> </font> </summary>
<p>

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) You need to create a method to collect all options under one struct, which is `FitOpt`. The method responsible for this operation is `GetFitOpt`: 

```diff
+function FitOpt = GetFitOpt(obj)

+FitOpt = struct();
+% See examples above for each of these GUI elements 

+FitOpt.smooth = obj.options.SmoothingOption;
+FitOpt.fruit = obj.options.FruitSelection;
+FitOpt.const = obj.options.SomeConstant; 
+FitOpt.szpad = obj.options.PaddingSize; 

+end
```

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) As you might have noticed, `buttons` we described appeared under `obj.options`. Besides, white spaces are removed. This is achieved by call to the `buttons2opts` function in the constructor. If a model has `buttons` described in the class description, this operation **MUST** be done in construction: 

```diff
 classdef my_model < AbstractModel

 methods 

 function obj = my_model

+ % Convert buttons to options 
+ obj.options = button2opts(obj.buttons)

 end

 end

``` 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) If a sub-panel definition is made in `buttons`, then access to the option will respect the following format: 

`obj.options.PanelName_ComponentName`

> Example 

For the following panel:

`{'PANEL','Club Sandwich',2,'Add Bacon',true,'Bread Type',{'White','Full-grain','Wheat'}}`

Options will be grabbed in FitOps by: 

```
FitOpts.bacon = obj.options.ClubSandwich_AddBacon;
FitOpts.bread = obj.options.ClubSandwich_BreadType;
```
</p>
</details>

#### [Customizing the behavior of GUI elements in `Options Panel`](https://github.com/qMRLab/qMRLab/wiki/Rules%3A-GUI/_edit#customizing-the-behavior-of-gui-elements-in-options-panel)

<details><summary> <b> Expand details </b> </font> </summary>
<p>

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) So far we have created `buttons` and described a `GetFitOpt` method to assign values stored in `obj.buttons` to the `obj.options`. You may want to customize visual attributes of these buttons to create an intuitive `Options Panel`. For example, a sub-panel can be made visible only if a checkbox is checked. 

To achieve this, you need to create a public method named `UpdateFields`in the class definition. In this function, you will make use of some functions to traffic GUI states of elements.

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __linkGUIState__ (@AbstractModel)

This function can be used to link behavior of a target GUI element to a checkbox state.

`obj = linkGUIState(obj, checkBoxName, targetObject, eventType, activeState, setVal)`

* checkBoxName: Name of the checkbox element as described in buttons (key).
* targetObject: Name of the target GUI element as described in buttons (key).
* eventType:   
     - `enable_disable_button`: If target object is a button enables/disables w.r.t. checkbox state
     - `show_hide_button`: If target object is a button hides/displays w.r.t. checkbox state     
     - `show_hide_panel`: If target object is a panel, hides/displays w.r.t. checkbox state <br>
* activeState:
     - `'active_0'`: disable/hide targetObject on checking the checkbox 
     - `'active_1'`: enable/show targetObject on checking the checkbox <br>
* setVal (optional): Assign GUI element with a desired value before disabling it. 

> Examples: 

```
obj = linkGUIState(obj, 'Sharp Filtering', 'Sharp Mode', 'show_hide_button', 'active_1');
```
_`Sharp Filtering` checkbox will determine if `Sharp Mode` dropdown menu is going to be shown or hidden._

```
obj = linkGUIState(obj, 'Split-Bregman', 'L1 Regularized', 'enable_disable_button', 'active_0', true);`
```
_`split-Bregman` checkbox will determine if `L1 Regularized` checkbox is going to be enabled or disabled. If it is disabled, `L1 Regularized` checkbox will be checked before being disabled._

```
obj = linkGUIState(obj, 'L1 Regularized', 'L1 Panel', 'show_hide_panel', 'active_1');
```

_`L1 Regularized` checkbox is going to determine if `L1 Panel` is going to be shown or hidden._ 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Note that ordering of the `linkGUIState` calls affects the overall behavior if some linked GUI elements are intersecting (creates a behavior chain). To prevent undesired behavior, you can link GUI states under conditions using `getCheckBoxState` function:

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __getCheckBoxState__ (@AbstractModel)

`state = getCheckBoxState(obj,checkBoxName)`
* checkBoxName: Name of the checkbox element as described in buttons (key).
* state: `true` if the checkbox is checked, `false` otherwise. 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Other useful functions to traffic a more customized behavior are listed below:  

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __setPanelInvisible__ (@AbstractModel)

`obj = setPanelInvisible(obj,panelName,state)`
* panelName: Name of the panel as described in buttons (Panel Name).
* state: true (hide) false (show) 

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __setButtonDisabled__ (@AbstractModel)

`obj = setButtonDisabled(obj,buttonName,state)`
* buttonName: Name of the button as described in buttons (key).
* state: true (disable) false (enable) 

![#c5f015](https://placehold.it/15/c5f015/000000?text=+) __setButtonInvisible__ (@AbstractModel)

`obj = setButtonInvisible(obj,buttonName,state)`
* buttonName: Name of the button as described in buttons (key).
* state: true (hide) false (show) 

![#1589F0](https://placehold.it/15/1589F0/000000?text=+) After adding `UpdateModels` method to your class definition, do not forget to make a call to that in the constructor: 

```diff
 classdef my_model < AbstractModel

 methods 

 function obj = my_model

 % Convert buttons to options 
 obj.options = button2opts(obj.buttons)

+ % UpdateFields to take GUI interactions take their effect on opening
+ obj = UpdateFields(obj);

 end

+ function obj = UpdateFields(obj)

% Use linkGUIstate, getCheckBoxState, setButtonInvisible, setPanelInvisible, setButtonDisabled
% here to create a desired interaction between GUI elements residing at the Options Panel. 

+end
 end

``` 
</p>
</details>

#### [Adding tool-tips for the options panel](https://github.com/qMRLab/qMRLab/wiki/Rules%3A-GUI/_edit#adding-tool-tips-for-the-options-panel)

<details><summary> <b> Expand details  </b> </font> </summary>
<p>

Tips will appear when a GUI element in the options panel is hovered to hint user which function it serves.

Simply create a `tips` property for the model in the class definition to achieve this. `tips` is a cell-array consisted of label-value pairs per element.

```
tips = {'Button Name 1','Explanation 1', 'Button Name 2', 'Explanation 2'...};
```

```diff
JSON-like formatted explanation: 

+     "tips":{
+     "GUIpurpose": "To show tips for option panel buttons on hover.",
+     "format": "{'<button_name>','<tip_explanation>',...}",
+     "format_casting": "cell array",
+     "note": "<button_name> in this property must be identical with that of buttons property."
+      },

```
</p>
</details>

</p>
</details>

</p>
</details>

***

<details><summary> <b>Advanced explanation</b> </font> </summary>
<p>

Under the hood, qMRLab add/remove some joker prefixes to the **key** of GUI elements to make them invisible/visible or disabled/enabled.

To be explained. 

## Ilana's description (to be edited.)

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



</p>
</details>

***



 
