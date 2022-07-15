A sample code showing how to modularize the plotting function is shown in [TEST1DMODULARIZED.cxx](https://github.com/X0774/DiffusionNeutron/blob/main/TEST1DMODULARIZED.cxx)

Function plot (lower case as it should be used as a method in an external IO class) requires from the user to input the function to plot, initial and final time, x, y, z, dt and dx; it then defines the number of step required to plot the function (Notice that it must always be at least 1) and then it writes the output on an external txt file.

The function can be used also for less dimensions than 1+3, as inputing two equal t, x, y or z will result in the number of step in that axis being 1.

The advantage of creating an IO class are: 
1. We can save a lot of lines from each code
2. Easier to read
3. Easier to debug 

The disadvantages are that:
1. We need to construct another class which will contain a single method (we could put into Numerics.cxx, but it would ruin the purpose of Numerics.cxx)
2. We will still need to define the function for the neutron density in the main.cxx
3. It doesn't save that much space

Ultimately I give both chances to whoever wanted to download this repository, as this sample code contains an already prepared plot method.