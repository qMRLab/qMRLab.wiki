### Defining a function, which is to be called by `model::fit` method for fitting data

> **Template:**

`function [outputArguments] = fit_function_name(qData,qInput1, qInput2, qInputN ..., Opt, varargin)`

> **Example:**

`function [T2, M0] = fit_T2meSE_monoexp(qData, EchoTimes, Opt , varargin)`

```
yData
xData
% datDim = [vDim X vDim X vDim] X [qDim] 
qMeta.datDim 
qMeta.numVox
qMeta.numQnt
```

New sanityCheck will raise error if length of xData is inconsistent with qDim 

***

### Checking input arguments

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

> Vectorizing input data is a common choice among many fitting procedures. This section provides a codeframe to perform this operation consistently across different models.

Generally, quantitative data (`qData`) dimensionality respects one of the following:  

* qData might be a 3D volume (vDim) with an additional dimension of varying quantitative parameters (qDim). 

* qData might be a 2D slice (vDim) with an additional dimension of varying quantitative parameters (qDim). 

* qData might be a point (vDim) with an additional dimension of varying quantitative parameters (qDim). 

> **Following codeblock** checks `qData` to determine which (above) case is applicable for the provided `qData` and fills out a structure of `qMeta` that contains information about its dimension:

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

> **Next step** is to vectorize input volume (qDim should not be included into vectorization), which can be simply performed by:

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
