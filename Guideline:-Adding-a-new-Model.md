### We are happy to have you here! 

Before starting, please ensure that you have opened an issue with `New Model` label, provided brief description of the method you'd like to add and discussed details with the qMRLab team.

Thank you, you are amazing! 

![](http://rs247.pbsrc.com/albums/gg130/D-skyzdAngel/confetti-1.gif~c200)

***

### Installing qMRLab as a developer

To install, use git (because you are a developer):
1. Open a terminal
2. change directory to folder you want to install qMRLab
`cd ~/your_directory_of_choice/`
2. clone qMRLab
`git clone https://github.com/qMRLab/qMRLab.git`

![](https://chocolatey.org/content/packageimages/SourceTree.2.4.8.0.png)

You can use one of these Git Clients to make your life easier: 
 
SourceTree: https://www.sourcetreeapp.com/
GitKraken: https://www.gitkraken.com/

***

# Start Adding a new Model to qMRLab

**Important:** Please see [Rules: Naming conventions](https://github.com/neuropoly/qMRLab/wiki/Rules:-Naming-Conventions) for naming classes, functions, methods and variables. 

> After ironing out kinks about naming and placement of the new model class definition, you are set to start scripting. Please make sure that you are going to work on a new branch to add your new model, also see our [GitHub rules](https://github.com/neuropoly/qMRLab/wiki/Rules:-GitHub-Practices).

## Class Definition
![](http://www.advancedqtp.com/DemoMTW/img/gen/oop.png)
> If you are not familiar with classes and objects on Matlab/Octave, [this quick read](https://www.mathworks.com/help/matlab/matlab_oop/classes-in-the-matlab-language.html) can be fairly helpful. 

***

<details><summary> <b>1) Inherit from the superclass</b> </font> </summary>
<p>

![](http://help.pragmaticworks.com/docxpress/lib/DOCxLAIcon.png)
> An abstract class has been defined to ensure that common attributes such as qMRLab version and the name of the respective model, and common functions such as save/load object and controller functions are consistently present in all models. Therefore, all class definitions begin with: 

> #### Template:
`classdef new_model_name < AbstractModel`

> #### Example:
`classdef vfa_t1 < AbstractModel`

</p>
</details>

*** 

<details><summary> <b>2) Help Commands (a.k.a. Function Headers)</b> </font> </summary>
<p>

![](http://www.iconninja.com/files/162/237/158/app-help-icon.png)
> Keeping first block of comments of class definition scripts concise and organized is really important to help qMRLab’s documentation pipeline generate useful documentation. Please copy paste this template to the second line of your script and do not forget to modify it after having all information in hand: 

> #### Template:
```
% new_model_name: One-line explanation of model. <br>
%<br>
% Assumptions: <br>
%	(1)   …. <br>
%	(#)   …. <br>
% <br>
% Inputs: <br>
%	inputName1		…. <br>
%	inputName#		…. <br>
%<br>
% Outputs: <br>
%	outputName1		…. <br>
%	outputName#		…. <br>
% <br>
% Protocol: <br>
%	protField1		…. <br>
%	protField#		…. <br>
%<br>
% Options: <br>
%	OptionField1 <br>
%		‘op1’		…. <br>
%		‘op#’		…. <br>
%	OptionField# <br>
%		‘op1’		…. <br>
%		‘op#’’		…. <br>
%<br>
% Author: Your_name Your_Surname (Year) <br>
% <br>
% References: <br>
% Please cite the following if you use this module: <br>
% reference_to_the_paper  <br>
```
</p>
</details>

***

<details><summary> <b>3) Link to the sample data</b> </font> </summary>
<p>

![](https://static1.squarespace.com/static/53beb587e4b06a18346bdda0/t/596cdabfcd39c35d82bc5098/1515769415353/connection%3A+link+to+EHR+Data+Conversion)

**Important:** Please visit Rules: Naming Conventions/Sample Data first. Following these simple rules for naming of the sample data warrants functionality for automatic generation of the batch examples, documentation and continuous integration. 

> One sample data for each module is hosted on OSF/qMRLab. Please see [here](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Uploading-sample-data) for the procedure to upload your sample data.

> #### Template:
```
properties (Hidden=true)
    onlineData_url = ' ';
end
```

_There may be exceptional cases, where you want to use a portion of the data to accelerate unit tests._ We faced this issue for `qsm_sb`, which is not a voxelwise model, but computationally intensive. Remote CI machine could not run the test for the whole volume due to memory overflow. To overcome this: 

`onlineData_url = getLink;` 

where `getLink` is a function under ~/QSM (at least for now), that outputs the OSF link with respect to the `ISTRAVIS` environmental variable. You can find subvolume data under [`PartialDatasets`](https://osf.io/549ke/) folder on OSF. 
</p>
</details>

***

<details><summary> <b>4) Set properties</b> </font> </summary>
<p>

![](https://image.flaticon.com/icons/png/128/53/53487.png)

> This section will walk you through the necessary steps for bringing an essential functionality to your new model as a qMRLab component. 

Before start reading this part, you can see the summary of [properties that are going to determine GUI layout.](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Summary-of-Model-Properties).

#### >> Property 1: `MRIinputs`

> `MRIinputs` is a 1xN cell array for N input files.

> #### Template:
`MRIinputs = {'inputData_1', 'inputData_2', ‘inputData_N’};`

**Note:** inputData_1 should contain the primary data for qMR fitting, e.g.:

> #### Example:
`MRIinputs = {'VFAData','B1map','Mask'};`
 
Input is regarded optional if you add it to the header in parentheses, e.g.:
```
% qsm_sb:  Fast reconstruction quantitative susceptibility maps with total
% variation penalty and automatic regularization parameter selection.
%
% Inputs:
%   PhaseGRE    3D GRE acquisition. << Wrapped phase image. >>
%   (MagnGRE)   3D GRE acquisition. << Magnitude part of the image. >>
%   Mask        Brain extraction mask.
```
MagnGRE in this case is an optional input. GUI wont complain about missing data for MagnGRE. 

#### >> Property 2: `xnames`

> `xnames` is a 1XN cell array for N independent variable (fitted parameters) fields.

> #### Template:
`xnames = {'xField_1', 'xField2', 'xFieldN'};`

**Note:** The first xField (xField_1) should contain the name of the primary output from a qMR fitting, e.g. for T1 mapping: 

> #### Example:
`xnames = {'T1', 'M0'};` 

#### >> Property 3: `voxelwise`

> This property determines whether the present model undertakes a woxel-wise fitting or not.

If it takes (e.g., `inversion_recovery`, `mese_T2`, `qmt_bssfp` etc.):

`voxelwise = 1;`

if not (e.g. mt_sat or noise_level):

`voxelwise = 0;`

#### >> Property 4: `Prot` 

> `Prot` (stands for protocol) is a struct of structs that contains necessary information for data fitting function. Default parameters assigned in this struct must be in agreement with the sample data (i.e. inputData1 in `MRIinputs`). 

##### i) Parent field

First argument in the following command gives the name of the parent field which is going to contain other structs. This parent field name must be identical with the name defined by inputData_1 (please see [`MRIinputs`](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-1-mriinputs)).

> #### Template:
`Prot = struct(‘**inputData_1**’, struct(...))`

##### ii) Format field

This field describes the names of N protocol inputs. 

> #### Template:
`Prot = struct(‘inputData_1’, struct(**‘Format’,{{'_formatName1_'  'formatName2' ‘formatNameN’}**, ...))`

**Note:** You can add units in a format name in parentheses such as `TE(ms)`. Please ensure that you have no white spaces in formatNames. Otherwise, batch generation script will fail to initialize variables. For example:

Inappropriate formatName: ~~‘Echo Times’ or ‘TE (ms)’~~ <br>
Appropriate formatName: ‘EchoTimes’ or ‘TE(ms)’

##### iii) Mat field 

This field describes the vector that contains required data named by _formatName1_.

> #### Template:
`Prot = struct(‘_inputData_1_’, struct(‘Format’,{{...}}, **‘Mat’, [ val1 val2 val3 valN ]** , ....)`

##### iv) Additional fields 

More fields can be added to this struct definition according to your needs. 

> #### Template:
`Prot = struct(‘_inputData_1_’, struct(‘Format’,{{...}}, ‘Mat’, [ ] , ‘additName1’, additVal1, ‘additName#’, additVal# ); `

**Note:** Please ensure that if you have defined N formatName in total, you should have N name/value pairs for struct initialization. 

> #### Example:

```
 Prot  = struct('T2Data',struct('Format',{{'TE(ms)'  'DropFirstEcho'  'OffsetTerm'}},...
                                         'Mat', [10 20 30 ...],'DropFirstEcho',true, 'OffsetTerm', true));
```

From this definition above, it can be understood that T2Data is the name of the primary quantitative data which is also the first entry of MRIinputs. This data has an additional dimension (on top of its volumetric dimensions) and length of that dimension is in agreement with that of the ‘Mat’ vector. The values hold in mat vector are TE(ms). This protocol has additional fields of ‘DropFirstEcho’ and ‘OffsetTerm’ that are initialized by logical 1 by default. 

#### >> Property 5: `st`, `lb`, `ub` and `fx`

**Note:** If these properties are not applicable for the model you are about to include, you can skip this step.

If applicable, define starting point, lower and upper bounds for optimization algorithms as follows: 

> #### Template:
```
        st           = [st1 st2 stN]; % starting point
        lb           = [lb1 lb2 lbN]; % lower bound
        ub           = [ub1 ub2 ubN]; % upper bound
```

Define a binary vector to include certain entries of st, lb and ub.

> #### Template:
`fx           = [fx1 fx2 fxN]; % fix parameters`


#### >> Property 6: `buttons`

> You may want to add more than one fitting method in the same model or additional modifiable options in a certain fitting method. If this is the case, define your field names and their content as successive pairs in `buttons` property. This property is also used to set simulation options. Button descriptions are transformed to model `options` during object construction.

> #### Template:
`buttons = {'selection_name',{'selectionOption1', 'selectionOption#' }}`

In selection GUI, a droplist will appear with the selection_name label and selectionOption1 ... selectionOption# entries.

After defining this property, just simply add following command to the next line:

`options = struct(); % This structure will be filled by the buttons. `

> #### Example:
```
buttons = {'method',{'Magnitude','Complex'}}; 
options = struct(); 
```
If there is no need for adding options, please copy paste the following. Construction functions and GUI interactions will require existence of these properties even if they are empty.

> #### Template:
```
buttons = {}; 
options = struct(); 
```
If your model is compatible with single voxel curve analysis (e.g. T1 or T2 map data), you can define simulation options in a similar way. You need to follow this convention:

> #### Example:
```
Sim_Single_Voxel_Curve_buttons = {'SNR',50};
Sim_Optimize_Protocol_buttons = {'# of volumes',5,'Population size',100,'# of migrations',100};

```

</p>
</details>

***

<details><summary> <b>5) Set member functions (methods)</b> </font> </summary>
<p>

![](https://findicons.com/files/icons/2338/reflection/128/gear.png)
#### >> Method 1: `Constructor`

> Constructor is a special member function that is evoked upon the instantiation of an object from its class. This function has the same name as the class. For further details regarding constructor methods please visit [here](https://www.mathworks.com/help/matlab/matlab_oop/class-constructor-methods.html). 

By default, qMRLab models call `button2opts` function during instance construction. If you would like to handle more operations during construction, you can modify this section according to your needs. 

> #### Template:
```
 function obj = new_method_name()    
     obj.options = button2opts(obj.buttons);
 end
```

#### >> Method 2: `fit`

> `fit` member function in a qMRLab model class definition is responsible for parsing necessary object properties and passing them into an external model function, which is located at `qMRLab/Models_Functions/new_modelFolder/new_model_fit_function.m/`. 

Each method **may** require peculiar operations to curate the data stored in the object before passing them into external `new_model_fit_function`. However, function is always designed as `FitResult = fit(obj,data)` for all Models: 

> #### Template:
```
 function FitResult = fit(obj,data)
            % Some operations 
            % Some other operations
            % Some controls 
            
            [FitResult.op1, FitResult.op2, ... FitResult.opN ] = new_model_fit_function(arg1, arg2, ...)
 end
```
> #### Example:
```
function FitResult = fit(obj,data)           
         
            flipAngles = (obj.Prot.VFAData.Mat(:,1))';
            TR = obj.Prot.VFAData.Mat(:,2);
            if ~isfield(data,'B1map'), data.B1map=1; end
            [FitResult.M0, FitResult.T1] = mtv_compute_m0_t1(double(data.VFAData), flipAngles, TR(1), data.B1map);

end
```

As can be seen from the above example, `FitResults` struct will be loaded with multiple fields. Please refer [here](https://github.com/neuropoly/qMRLab/wiki/Guideline%3A-Adding-a-new-Model/_edit#-property-2-xnames) for the definition of those independent variable field names (`xnames`) as an object property.  

_A model may have a long list of options to be set through GUI._ If this is the case, you can add `GetFitOpt` method to the class for conciseness. Please see an example [here](). 

#### >> Method 3: `equation`

**Note:** This member function is optional.

#### >> Method 4: `plotModel`

**Note:** This member function is optional.

#### >> Method 5: `Sim_Single_Voxel_Curve`

**Note:** This member function is optional.

#### >> Method 6: `Sim_Sensitivity_Analysis`

**Note:** This member function is optional.

#### >> Method 7: `Sim_Multi_Voxel_Distribution`

**Note:** This member function is optional.

#### >> Method 7: `UpdateFields`

Please refer [here]() .... 

</p>
</details>

***

<details><summary> <b>6) Add Model_Function</b> </font> </summary>
<p>


**Note:** This operation is optional. 

![](https://static1.squarespace.com/static/598b1ad0a803bb87a907fe22/t/59ae50deccc5c59341853ada/1505403427568/spine-specific-integrative-approach.png)
> Generally, qMRLab prefers storing fitting functions (and other complex functions) separate from class definitions. These functions are placed at `qMRLab/Models_functions/` and called by respective `fit` (or other) member functions.

Please create a folder as `qMRLab/Models_functions/new_model_folder` and place your functions there. Please read [detailed documentation regarding this step](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Framework-Suggestion-for-Models_Functions).

**Note:** Keep in mind that parameters are not passed by reference, but passed as value to the functions located at /Model_functions folder. If the new method is going to pass large amount of data back and forth, this may lead to computational overhead.  

</p>
</details>

***

<details><summary> <b>7) Control batch generation</b> </font> </summary>
<p>

![](https://cdn1.iconfinder.com/data/icons/feather-2/24/check-square-128.png)

> If all property/method definitions are made correctly and OSF link is defined, `qMRgenBatch(new_model_name)` should download sample data and create a `new_model_name_batch.m` under `new_model_name_demo` folder. 

Please test if `new_model_name_batch.m ` works without any problems. 

</p>
</details>

***

<details><summary> <b>8) Control GUI</b> </font> </summary>
<p>

![](https://static1.squarespace.com/static/58ff800159cc68ed0998d8f7/t/596429cb1e5b6c5f1f4072b9/1499736528338/)

Please start qMRLab GUI and test if the new model works without any problems. 

</p>
</details>

***

<details><summary> <b>9) Save static object</b> </font> </summary>
<p>
Save <code>new_model_name.qmrlab.mat</code> object via <code>obj.saveObj</code> method under the <code>/qMRLab/Test/MoxUnitCompatible/static_savedModelsforRetrocompatibility</code> directory. 

run `moxunit_runtests` command in folder `<code>/qMRLab/Test/MoxUnitCompatible/quickMoxTests` and ensure that all tests are passing. 

</p>
</details>

***

<details><summary> <b>10) Add static help</b> </font> </summary>
<p>

Add new Model help to static help:  
```matlab
newModel = 'amico'; % change
hh = load('iqmr_gethelp.mat');
hh.(newModel) = help(newModel);
save(fullfile(fileparts(which('qMRLab')),'docs','iqmr_gethelp.mat'),'-struct','hh');
```

</p>
</details>

***

<details><summary> <b>11) Update the list for compiling</b> </font> </summary>
<p>

edit <a href="https://github.com/qMRLab/qMRLab/blob/master/src/Common/qMRLab_static_Models.m"><code>qMRLab_static_Models.m</code></a> and update the list with your model name. 

</p>
</details>

***
<details><summary> <b>12) Final step: Let us know! </b> </font> </summary>
<p>

![](https://cdn4.iconfinder.com/data/icons/user-management-soft/512/speaker_volume_communication_megaphone_announce_announcement_loudspeaker-128.png)

Please create an issue and let qMRLab dev team know that a new model is ready to use. Our team will revise your new addition and merge your branch. 

<code>Note:</code> If the PR is to be merged from a fork, Travis will complain due to missing code coverage credentials.
</p>
 
</details>