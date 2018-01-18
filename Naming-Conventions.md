## Class names:

Since the last qMRLab Hackathon, **class names are composed of lowercase characters** (e.g., vfa_t1, inversion_recovery, mt_sat, noise_level). 
> Although underscore can be considered to have a systematic separation for qmt methods (e.g. qmt_spgr, qmt_sirfse), it does not hold true for all models (e.g. mwf, inversion_recovery). Unless a systematic "separation by underscore" convention is defined:
i)  Mimic previous names if your new model belongs to an existent family (e.g. qmt_newmt)
ii) If not, just simply use your intuition.  

## Method/Function names:

Start with a lower case character, then follow CamelCase (e.g. getValue, downloadData)
> There are exceptions to this. If function name starts with "qmr" then: qMR + lowercase + CamelCase (e.g. qMRgenBatch, qMRlistModel etc.) 

**Avoid using white space at all times!** 
> This rule holds true for class, function/method and variable naming.
**False:** myelin imaging
**Correct:** myelin_imaging 

## Variable names:


## Specific: