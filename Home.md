![](https://image.flaticon.com/icons/png/128/69/69045.png =250x)
### Welcome to the developers page for qMRLab
Thank you for considering to contribute to the standardization of quantitative Magnetic Resonance Imaging! 

***
![](https://user-images.githubusercontent.com/25881789/29105019-01325984-7c98-11e7-9d23-1fb94c23339d.png)
### A brief look at the qMRLab 

qMRlab is a powerful, open source, scalable, easy to use and intuitive tool for qMR data simulation, fitting and analysis. The program consists of two major components: 
- qMR data simulators
- qMR data fitting & visualization interfaces.

**Data simulators** allow end users to easily simulate qMR data for assessing how well qMR models perform under known parameters input. This opens up the way for defining appropriate acquisition protocols and evaluating the impact of fitting constraints on the results. 

We opted to design an intuitive **graphical user interface (GUI)** to import real-world qMR data, fit them using the selected fitting procedure, and visualize the resulting parameters maps. Moreover, qMRLab comes along with a useful **command line interface (CLI)** for users who would like to look under the hood and use its sub-components in their analysis pipeline.   

> #### qMRLab's motto is _Quantitative MRI, under one umbrella._ The following sections will provide useful documentation for you to help make this umbrella withstand strong irreproducibility winds.  
***
### Rules for the developer

> We have a set of easy to follow rules for sustaining a systematic development environment. You are kindly asked to take a look at them:

* [GIT Rules](https://github.com/neuropoly/qMRLab/wiki/Rules:-GitHub-Practices)
* [Updating a Branch after Squash & Merge](https://github.com/neuropoly/qMRLab/wiki/Rules:-Updating-a-branch-after-a-Squash-&-Merge)
* [Reporting Issues](https://github.com/neuropoly/qMRLab/wiki/Rules:-Reporting-Issues)

* [Naming conventions: Classes, Functions & Variables](https://github.com/neuropoly/qMRLab/wiki/Rules:-Naming-Conventions)
* [Input Data Format](https://github.com/neuropoly/qMRLab/wiki/Rules:-Data-Format)
* [Model Specific](https://github.com/neuropoly/qMRLab/wiki/Rules:-Model-Specific)
* [GUI Rules](https://github.com/neuropoly/qMRLab/wiki/Rules:-GUI)

***
### Contribution guidelines 

> Before getting your hands dirty with qMRLab as a developer, please download qMRLab to your local machine as described in [here](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Install-qMRLab-as-a-Dev).

* [Generating documentation](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Documentation)
* [Adding a New Model](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Adding-a-new-Model)
* [Adding Fit function for a Model](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Framework-Suggestion-for-Models_Functions)
* [Uploading Sample Data](https://github.com/neuropoly/qMRLab/wiki/Guideline:-Uploading-sample-data)

***
### Continuous Integration
![](https://cdn.iconscout.com/public/images/icon/free/png-128/travis-ci-company-brand-logo-311cc0f04afe9493-128x128.png)


> After each change made in the code, qMRLab evokes a testing procedure to ensure that independently developed software pieces still can work together: 

* [Travis](https://github.com/neuropoly/qMRLab/wiki/Testing:-Travis-specific)
* [MOxUnit Testing](https://github.com/neuropoly/qMRLab/wiki/Testing:-General)



### Useful links

***

> Some reading material that we believe can be useful from a developer perspective:  

* [Excellent git & coding practices (further reading)](http://scikit-learn.org/stable/developers/index.html#git-repo)
* [Commenting code](https://github.com/neuropoly/spinalcordtoolbox/wiki/commenting)