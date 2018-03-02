Stockpiled. To be edited. 

> When changing the class definition, you need to do what I did in 3af4a24

* increment qMRLab version
* add new lines at the end of the patch which starts by:
 if checkanteriorver(version,[2 0 7])
at the end of the patch, the old versions should be exactly as the new versions
* run loadModel_Test

Normally, we should NEVER change what's in the folder static_savedModelsforRetrocompatibility (except renaming the files if you change the class name)

> loadModel_Test load old versions of the Models. When calling loadobj of the Abstract Class, the loaded structure goes through the Model patch which makes the structure compatible with the new Model definition. The test should be fine and pass.

> qMRpatch@AbstractModelmight be unclear, let me clarify.

Normally the properties names are standardized and should not change. It is always:

* Prot
* voxelwise
* buttons
* options
...
qMRpatch@AbstractModel just do the copy from the loaded structure to the object being created. This copy is done at the beginning of the Model patch: obj = qMRpatch@AbstractModel(obj,loadedStruct, version);
Names are always the same so no issues: loadedStruct.Prot --> obj.Prot

Sometime, we want to modify a deeper property (e.g. Prot.MT --> Prot.MTw).
In this case, we add add a few lines inside the specific Model to rename this field:
```
 if checkanteriorver(version,[2 0 7]) 
   obj.Prot.MTw = obj.Prot.MT; 
   obj.Prot = rmfield(obj.Prot,'MT');
end
```

If, one day, we want to rename Prot to Protocol. In this case it concerns the main property name, not a deeper one. In this case, you will have to rename in qMRpatch@AbstractModel.

``` 
if checkanteriorver(version,[3 0 0]) 
   obj.Protocol = loadedStruct.Prot; 
end
``` 
But that will hopefully not happen :)

