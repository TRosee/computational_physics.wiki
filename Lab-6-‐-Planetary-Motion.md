The goal of this lab was to plot Earth's orbit. Along with that, we plotted its distance and velocity. We did this by creating functions and implementing the Euler-Cromer method, since Euler method alone would not work. At the end, we use our same functions but change the data to plot another planet.


We begin by importing numpy and matplot, as per usual.

1. The first function we define is _initialize_. This function takes in the initial x and y positions, the initial x and y velocities, and the maximum time as well as the time step. This function:
- Calculates the number of time steps
- Create the tarr, xarr, yarr, vxarr, vyarr arrays using np.zeros
- Sets the first value of the xarr array to  𝑥0 
- Sets the first value of the yarr array to  𝑦0 
- Sets the first value of the vxarr array to  𝑣0𝑥 
- Sets the first value of the vyarr array to  𝑣0𝑦 

It then returns tarr, xarr, yarr, xvarr, vyarr

2. After that, we create our _distance_ function, which takes in the x and y coordinates of Earth and returns its radius.

3. We then make our calculate function, which calculates vx, vy, and time. Here, we use our optional inputs of cromer=True/False.