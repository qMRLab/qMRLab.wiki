![](https://wp-test.sencha.com/wp-content/uploads/2016/02/icon-sencha-test-archiver-1.png)

See Mathieu's repo: [matlab_tests](https://github.com/mathieuboudreau/matlab_tests)  
It shows how to unit test a very simple function (sum of two numbers) using Matlab's class-based testing framework. Highly commented code.

# MoxUnit
We moved to [MOxUnit](https://github.com/MOxUnit/MOxUnit) to be compatible with Octave. The only difference compared to Matlab unit test is that you have to write function-based instead of class-based testing files.

All testing files need to be put in folder [qMRLab/Test/MoxUnitCompatible](https://github.com/neuropoly/qMRLab/tree/master/Test/MoxUnitCompatible)

to run tests in Matlab or Octave:
`````
cd qMRLab/Test/MoxUnitCompatible
moxunit_runtests -recursive
`````

Create one testing file per function that needs to be tested.

![](https://travis-ci.com/images/logos/TravisCI-Full-Color.png)

# Travis

Travis, a continuous testing solution, launch the tests after each push: https://travis-ci.org/neuropoly/qMRLab
You will receive an email if a test function didn't pass through