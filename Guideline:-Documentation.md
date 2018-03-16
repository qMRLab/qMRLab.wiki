![](https://crunchbase-production-res.cloudinary.com/image/upload/c_lpad,h_256,w_256,f_auto,q_auto:eco/v1414518632/n9fvtjnsoruein071juw.jpg)

# Instructions to generate the doc

Please use the template of the following function for any new models:
https://github.com/neuropoly/qMRLab/blob/master/Models/T1_Mapping/InversionRecovery.m

## General procedure

Generate the html file for each model:
 * go to Matlab
 * run `GenerateDocumentation.m`
 * get a coffee... for each model, this will
   * download test data from OSF in the `Data` folder
   * generate a batch example
   * publish the batch example
   * convert to .rst
   * `make` the documentation
   * the result will be generated in `docs/build/*.html`, which you can check with your web browswer
 * commit/push the `docs/source/*.rst` and `docs/source/_static/*.png`

To update the web documentation: 
 * go to: http://readthedocs.org/projects/qmrlab/builds/ and press "build"
   * readthedocs will run `conf.py`

To visualize what the doc would look like on the web (i.e. without building through ReadTheDocs):

 * open terminal 
 * go to the docs/ and run `make`

## Description of files
**embed_html.py**
- convert the published .m files into usable .rst and .html files

**auto_TOC.py:**
- loop across all models
  - look for html
  - add batch example to methods.rst table of contents tree

## Dependencies
![](https://cdn4.iconfinder.com/data/icons/thin-hierarchy/24/thin-1495_relations_structure_dependency_connections-128.png)

To generate documentation, you need following tools installed on your local machine: 

* [python](https://www.python.org/)
* [sphinx](http://www.sphinx-doc.org/en/master/) and [sphinx_rtd_theme](https://github.com/rtfd/sphinx_rtd_theme)
* [make](https://www.gnu.org/software/make/)



