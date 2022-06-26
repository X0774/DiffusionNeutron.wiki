The cartesian codes are a set of one code (Cylindrical3D.cxx) which computes the neuitron density of a cylinder of fissile material assuming the cylinder has the critical size.

The codes suggested configs are 0.192 0.104 1 11 2.3446e+05 1.8958e+8 

The code defines two functions (Function and Int) which are supposed to be the initial condition (Function) and the integral for the coefficients a (Int).

### The main is divided in 4 section, detailed as:

Reading config

Computing and printing a

Computing and writing on an output file n

Deleting dynamically allocated pointers

Notice that, as illustrated in the original paper, the coefficients do not need p to be bigger than 1, as that would give a 0 in all the coefficients; I thus decided to completely ignore p, while giving the possibility to code it to later programmers. 

### The code output can be plotted by using an external program like Matlab; for Matlab I suggest the code:

data = readtable('output.txt');

A=table2array(data(:,1:3));

plot3(A(:,3),A(:,2),A(:,1));