The cartesian codes are a set of two codes (Spherical3D.cxx and SPHERICALNEUMAN.cxx) which computes the neuitron density of a sphere of fissile material assuming the sphere has the critical radius and, respectively, Dirichlet BC and Neuman BC.

The codes suggested configs are:
 
Dirichlet BC: 0.115 1 100 31 2.3446e+05 1.8958e+8

Neuman BC: 8.6349e-9 0.1689*100 0.0360*100 2.637

The code defines two functions (Function and Int) which are supposed to be the initial condition (Function) and the integral for the coefficients a (Int).

The main is divided in 4 section, detailed as:

Reading config Computing and printing a Computing and writing on an output file n Deleting dynamically allocated pointers

The code output can be plotted by using an external program like Matlab; for Matlab I suggest the code:

data = readtable('output.txt');

A=table2array(data(:,1:3));

plot3(A(:,3),A(:,2),A(:,1));