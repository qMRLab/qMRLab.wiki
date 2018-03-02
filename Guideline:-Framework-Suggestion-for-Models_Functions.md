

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

```
If not a voxelwise, then qData is a clone of obj.data. 

% Data and Mask dimension standardization block 

if Opt.voxelwise == 1

qMeta = struct(); 
qMeta.datDim = size(qData);

% datDim = [vDim X vDim X vDim] X [qDim] 

if ndim(qData) == 4  % 3D Volume 
    
    qMeta.nvDim = 3; 
    qMeta.numVox = qMeta.datDim(1)*qMeta.datDim(2)*qMeta.datDim(3);
    qMeta.numQnt = qMeta.datDim(4);
           
        
elseif ndim(qData) == 3 % 2D Slice 
    
    qMeta.nvDim = 2; 
    qMeta.numVox = qMeta.datDim(1)*qMeta.datDim(2);
    qMeta.numQnt = qMeta.datDim(3);
     
elseif ndim(qData) == 2 % Single voxel fit (ROA) 
    
    qMeta.nvDim = 1; 
    qMeta.numVox = qMeta.datDim(1);
    qMeta.numQnt = qMeta.datDim(2);
    
    
end

yData = reshape(qData,[qMeta.numVox qMeta.numQnt]);

if ROI_flag
    Mask = reshape(Mask,[qMeta.numVox,1]);
end

end
```
