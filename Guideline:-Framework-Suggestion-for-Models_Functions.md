

***
To be edited. 
`[outputArguments] = fit_function_name(qData,qInput1, qInput2, qInputN ..., Opt, varargin)`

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

### Opt fields 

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

### Controlling for qData and Mask dimensions 
To be edited. 

