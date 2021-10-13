![](http://www.3dmedicalprint.com/userupload/editorupload/files/images/icon_3.png)

# Model
A Model example can be found in `qMRLab/Models/UnderDevelopment/CustomExample.m`

# Retrocompatibility
When loading a model, the method `loadobj` (in AbstractClass) is used.  

Retrocompatibility is tested with the test `qMRLab/Test/MoxUnitCompatible/loadModel_Test.m`  
This test loads models (.qmrlab.mat files) saved under `qMRLab/Test/MoxUnitCompatible/static_savedModelsforRetrocompatibility`
If no file exist, it creates a new file for this model. DON'T FORGET TO PUSH THIS FILE SO THAT TRAVIS CAN START TESTING RETROCOMPATIBILITY.

If it fails, create a patch to solve the issue. To do that, add a method `qMRpatch` in the Model. example:  
````
    methods(Access = protected)
        function obj = qMRpatch(obj,loadedStruct, version)
            % Call the patch of the AbstractModel (for generic patch that can be used for all models).
            obj = qMRpatch@AbstractModel(obj,loadedStruct, version);
            % ver < 2.0.6
            if checkanteriorver(version,[2 0 6])
                obj.MRIinputs = {'MTw'    'T1w'    'PDw'    'B1map'    'Mask'}; % add B1map
                obj.Prot.MT.Format(3) = []; % remove offset
                obj.Prot.MT.Mat(:,3)  = [];
                % add B1factor
                obj.buttons = {'B1 correction factor',   [0.4000]};
                obj.options.B1correctionfactor=0.04;
            end
            % ver < 2.0.8
             if checkanteriorver(version,[2 0 8])
              end
        end
    end
````
This means that some changes such as `B1correctionfactor` has been added to this model version `2.0.6` onwards. When an older model (e.g. `2.0.0`) is tried to be loaded, `qMRPatch` will apply the patch so that the fields will match.  
