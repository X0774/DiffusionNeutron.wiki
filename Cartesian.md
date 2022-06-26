The cartesian codes are a set of three codes (TEST1D.cxx, TEST2D.cxx and Cartesian3D.cxx) which are supposed to produce an output containing the neutron density in a cube (for the 3D code) assuming that the cube has the critical size.

The codes suggested configs are:

1D: 0.111 1 100 30 2.3446e+05 1.8958e+8

2D: 15.7 1 100 6 2.3446e+05 1.8958e+8

3D: 0.192 1 5 2.3446e+05 1.8958e+8

The codes all define two functions (Function and Int) which are supposed to be the initial condition (Function) and the integral for the coefficients a (Int).

### The main is divided in 4 section, detailed as:
1) Reading config
2) Computing and printing a
3) Computing and writing on an output file n
4) Deleting dynamically allocated pointers

### The code output can be plotted by using an external program like Matlab; for Matlab I suggest the code:

> data = readtable('output.txt');

> A=table2array(data(:,1:3));

> plot3(A(:,3),A(:,2),A(:,1));
