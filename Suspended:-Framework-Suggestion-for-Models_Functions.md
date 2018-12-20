### Nomenclature of variables 
![](https://iupac.org/cms/wp-content/plugins/tds-iupac/assets/images/activity.png)
1. **qData**: Quantitative raw data. <br>
1. **qDim**: Dimension at which quantitative parameters vary. <br>
1. **vDim**: Volumetric dimension. 
1. **nvDim**: Number of volumetric dimensions. 
1. **qMeta**: Meta-information of dimensions for qData. (Struct with following fields)
* **qMeta.datDim**:  Contains the shape of qData. 
* **qMeta.numVox**:  Total number of voxels in vDim. 
* **qMeta.numQnt**:  Length of quantitative dimension. 
6. **xData**: Independent variable(s) of the fit function. Length of this vector usually equals qMeta.numQnt.
7. **yData**: Dependent variable of the fit function. This is the vectorized form of qData. 
8. **yDat**:  All qDim members of one vDim voxel (out of qMeta.numVox voxels).

> Generally, qData dimensionality respects one of the following:

* 3D volume (vDim=3) with an additional dimension of varying quantitative parameters (qDim = 1). 

* 2D slice (vDim = 2) with an additional dimension of varying quantitative parameters (qDim = 1). 

* A single point (vDim = 1) with an additional dimension of varying quantitative parameters (qDim = 1). 


***

### Defining a function to be called by `model::fit` method for qData fitting
![](https://cdn0.iconfinder.com/data/icons/documents-vol-1/48/07-128.png)
> **Template:**

`function [outputArguments] = fit_function_name(qData,xData, qInput1, qInput2 ..., Opt, varargin)`

> **Example:**

`function [T2, M0] = fit_T2meSE_monoexp(qData, EchoTimes, Opt , varargin)`


Consistency between these variables is controlled by `sanityCheck` method described in `AbstractModel`. However, this consistency should also be present in functions defined under [`Model_Functions`](https://github.com/neuropoly/qMRLab/tree/master/Models_Functions) folder. 

***

### Checking input arguments
![](http://www.freeiconspng.com/uploads/input-icon-5.png)
> Some inputs may be optional. **By convention, optional inputs must be defined by brackets in [function header](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#2-help-commands)**. 

For example, `B1Map` and `Mask` are defined as optional inputs in the following snippet:

```
% Inputs:
%   MTw     3D MT-weighted data. Spoiled Gradient Echo (or FLASH) with MT
%            pulse
%   T1w     3D T1-weighted data. Spoiled Gradient Echo (or FLASH)
%   PDw     3D PD-weighted data. Spoiled Gradient Echo (or FLASH)
%  (B1map)  B1+ map. B1map = 1 : perfectly accurate flip angle. Optional. % <----- Pay attention to these definitions
%  (Mask)   Binary mask. DOES NOT ACCELERATE FITTING. Just for visualisation % <-----
```

 > `get_MRIinputs_optional` function (defined in `AbstractModel`) performs a search in [function header](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#2-help-commands) to understand which input is optional. .

Inputs those are not optional are default inputs. Consider a function with 3 default inputs and one optional input (Mask): 

`function [output1, output2] = template_fit_function(defaultInput1, defaultInput2, defaultInput3, varargin)`

Then following definition will enable loading a mask into the `Mask` variable and set `ROI_flag` to logical 1:

```
ndef_inputs = 3;

ROI_flag = 0;
if nargin > ndef_inputs
    if strcmp(varargin{1},'ROI') % <----- Pay attention to this condition
        Mask = varargin{2};
        ROI_flag = 1;
    end
end
```
To trigger this functionality, function should be called as follows: 

`[output1, output2] = template_fit_function(defaultInput1, defaultInput2, defaultInput3, **'ROI', optionalInput1**);`

***

### Opt fields (Passing user options to Model_Fit function) 
![](https://www.shareicon.net/data/128x128/2016/07/05/791538_button_512x512.png)
> Field assignments of this `Opt` struct must be done within the scope of [`fit`](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#-method-2-fit) member function of the Model. 

Including [`voxelwise`](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-3-voxelwise) to this structure is suggested for better handling of input data and mask. 

`Opt.voxelwise = obj.voxelwise;`

Other options are cloned from [`buttons`](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-6-buttons), as they are subjected to user modifications through GUI. 

**Note**: Option definitions in [`buttons`](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model#-property-6-buttons) property allow the inclusion of white spaces e.g.:

```
buttons = {'Option A',{'Selection1','Selection2'}}; 
options = struct(); 

```

Those white spaces will be removed during object construction by `button2opts` and will be appended under `obj.options.` field. Then remaining fields for Opt can be defined as follows: 

```
Opt.OptionA = obj.options.OptionA;
Opt.OptionB = obj.options.OptionB;
            .
            .
            .
```
You can add as many options as you want. These options can be used to choose the type of fit function (e.g. linear or non-linear) or to set behaviors of a fit function (e.g. normalizeData) etc.  

***

### Handling qData and Mask
![](http://www.cogniscient.in/wp-content/uploads/2017/03/container.png)
> Vectorizing input data is a common choice among many fitting procedures. This section provides a codeframe to perform this operation consistently across different models.


**Following codeblock** checks `qData` to determine which (above) case is applicable for the provided `qData` and fills out a structure of `qMeta` that contains information about its dimension:

```
% Data and Mask dimension standardization block 

if Opt.voxelwise == 1

qMeta = struct(); 
qMeta.datDim = size(qData);

% datDim = [vDim X vDim X vDim] X [qDim] 

if ndims(qData) == 4  % 3D Volume 
    
    qMeta.nvDim = 3; 
    qMeta.numVox = qMeta.datDim(1)*qMeta.datDim(2)*qMeta.datDim(3);
    qMeta.numQnt = qMeta.datDim(4);
           
        
elseif ndims(qData) == 3 % 2D Slice 
    
    qMeta.nvDim = 2; 
    qMeta.numVox = qMeta.datDim(1)*qMeta.datDim(2);
    qMeta.numQnt = qMeta.datDim(3);
     
elseif ndims(qData) == 2 % Single voxel fit (ROA) 
    
    qMeta.nvDim = 1; 
    qMeta.numVox = qMeta.datDim(1);
    qMeta.numQnt = qMeta.datDim(2);
    
    
end
```

**Next step** is to vectorize input volume (qDim should not be included into vectorization), which can be simply performed by:

```
yData = reshape(qData,[qMeta.numVox qMeta.numQnt]);
```

> **Assume that Mask is an optional input**, then it is to be read as described in [here](https://github.com/neuropoly/qMRLab/wiki/Guideline%3A-Framework-Suggestion-for-Models_Functions/_edit#checking-input-arguments). Since `qData` is vectorized, it also makes sense to vectorize `Mask`. Note that `Mask` does not attain a `qDim`; therefore, `1` is used as a second [reshape](https://www.mathworks.com/help/matlab/ref/reshape.html) dimension instead of `qMeta.numQnt`.

```
if ROI_flag
    Mask = reshape(Mask,[qMeta.numVox,1]);
end

end
```

***
### Actual Fit Process
![](https://cdn.kastatic.org/genfiles/topic-icons/icons/arithmetic.png-af7472-128c.png)

A generic template is not present for this section. 

However some rules apply:  

* Do not re-define variables that serve the same purpose with those defined in [nomenclature](https://github.com/neuropoly/qMRLab/wiki/Guideline%3A-Framework-Suggestion-for-Models_Functions/_edit#nomenclature-of-variables).
* We highly encourage developers to write concise scripts by defining subfunctions in the body of the same script file to avoid unnecessary repetitions.
* Please insert comments for the lines those call on semantic knowledge for accurate comprehension. 

***
### Restoring image from vector 
![](http://icons.iconarchive.com/icons/iconsmind/outline/128/Restore-Window-icon.png)

Simply use variables defined in [nomenclature of variables](https://github.com/neuropoly/qMRLab/wiki/Guideline%3A-Framework-Suggestion-for-Models_Functions/_edit#nomenclature-of-variables) as followed: 

> **Template:**

`outMap = double(reshape(outVec,qMeta.datDim(1:qMeta.nvDim)));`

> **Example:**
```
M0 = double(reshape(t2map(:,1),qMeta.datDim(1:qMeta.nvDim)));
T2 = double(reshape(t2map(:,2),qMeta.datDim(1:qMeta.nvDim)));
```

