See Mathieu's repo: [matlab_tests](https://github.com/mathieuboudreau/matlab_tests)(matlab_tests) 
It shows how to unit test a very simple function (sum of two numbers) using Matlab's class-based testing framework. Highly commented code.

We moved to [MOxUnit](https://github.com/MOxUnit/MOxUnit) to be compatible with Octave. The only difference is that you have to write function-based instead of class-based testing files.

All testing files need to be put in folder [qMRLab/Test/MoxUnitCompatible](https://github.com/neuropoly/qMRLab/tree/master/Test/MoxUnitCompatible)

One testing file per function that needs to be tested.