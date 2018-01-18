# What is Travis? 
Travis is a continuous integration service. Each push, on any branch, triggers a test:
> Travis servers will clone the branch, install octave, and start the test scripts. <br> If Failure --> it sends an email to the developer.
<br><br>
Travis configuration can be found here: [.travis.ylm](https://github.com/neuropoly/qMRLab/blob/master/.travis.yml)

## Additional information
* In .travis.ylm, important lines are:
```
script:
    travis_wait 30 octave --no-gui --eval "startup;cd('Test/MoxUnitCompatible');res=moxunit_runtests('-recursive');exit(~res);"
```
`travis_wait 30` allocate 30min to the testing function. Otherwise long test can be stopped.
* In the testing scripts,  environment variables are used (e.g. setenv('ISTRAVIS','1')). Use these variables to make test faster. For instance in FitData.m, the variable ISTRAVIS is used to prevent fitting more than 2 voxels. 

