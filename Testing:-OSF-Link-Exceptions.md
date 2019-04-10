###  For some models, there may be more than one example dataset uploaded to the OSF. 

#### Probable reasons:
* **Reason-#1** 

A voxelwise = 0 method is computationally intensive (e.g. `qsm_sb`). Therefore, using a subset of the data makes sense to save time in CI tests. Full/partial datasets can be provided depending on the environment variable (`ISTRAVIS`) using `getLink` function.  

* **Reason-#2** 

Almost all `FitResults` uploaded with OSF example data are created in MATLAB. Given that CI tests are run in Octave, this may cause unit test assertions to fall out of allowed tolerance limit (5%), especially for complex models. MATLAB/Octave generated `FitResults` can be provided depending on the environment variable (`ISTRAVIS`) using `getLink` function.  

#### If at least one of the reasons above is valid, `onlineData_url` will be defined as follows: 
```
properties (Hidden=true)
    onlineData_url = getLink('model_name');
end
```

#### Environment specific URL assignments are handled by the `getLink` function. 

```
case 'model_name'
    if ISTRAVIS
    % return file to be used for CI
    elseif ISDOC
    % return file that contains deserved FitResults for documentation
    else
    % return full dataset for users
    end
```
## Listed Cases 

| Model Name   | Reason ID |
|--------------|-----------|
| `qsm_sb`     | Reason-#1 |
| `charmed`    | Reason-#2 |
| `qmt_bssfp`  | Reason-#2 |
| `qmt_sirfse` | Reason-#2 |