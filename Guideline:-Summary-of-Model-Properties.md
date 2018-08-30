Below is the JSON-like formatted list of model properties that are going to affect GUI layout and behavior. 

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