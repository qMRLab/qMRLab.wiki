# Instructions to generate the doc

Please use the template of the following function:
https://github.com/neuropoly/qMRLab/blob/master/Models/T1_Mapping/InversionRecovery.m

## General procedure

Generate the html file for each model (if only one model changed, you don't need to update all htmls):
 * go to Matlab
 * open the batch_example
 * press publish and get a coffee
   * this will generate html/png files under `batch_example/model_demo/html/`
 * commmit/push the generated files

To update the web documentation: 
 * go to: http://readthedocs.org/projects/qmrlab/builds/ and press "build"
   * readthedocs will run `conf.py`

To visualize what the doc would look like on the web:
 * you need to install sphinx and sphinx_rtd_theme
 * open terminal 
 * go to the docs/ and run `make html`

## Description of files

**conf_param.py**
- class that lists all models we want to include in the doc

**conf.py:**
- read conf_param.py
- loop across all models
  - look into batch_examples: is there an html file in the batch_example?
    - if not there, run publish only for this batch_example
  - convert html to rst (overwrite)
  - copy .png files into `docs/source/_static/`
- go into `models/` and build the directory structure
  - if model is not found, quit with error
- use that directory structure to populate the toctree in the rst file