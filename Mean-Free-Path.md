MEANFREEPATH.cxx is a code supposed to compute the probability to escape of a neutron, the probability of it causing reactions and the mean free path of neutrons.

The code suggested configs are

1.235e-28 6.022e23 18.71 235.04

The code defines 3 functions: Prx (probability of causing a reaction), prx (density probability of causing a reaction) and Int (integrand for the mean free path).

### The code is divided in three sections:

Opening Config files

In the first section we prove that Nesc can be written in various ways always giving the same result

Computing ns and writing them on an external output file

The code output can be plotted by using an external program like Matlab; for Matlab I suggest the code:

> data = readtable('output.txt');

> A=table2array(data(:,1:2));

> plot(A(:,2),A(:,1));

