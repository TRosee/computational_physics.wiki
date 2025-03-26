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

3. We then make our calculate function, which calculates vx, vy, and time. Here, we use our optional inputs of cromer=True/False. Due to the Earth's circular motion around the Sun, the x and y velocities are separate values. We feed it tarr, xarr, yarr, vxarr, vyarr, dt, and the Cromer argument. From past labs, we learned that the Euler method sometimes is not suitable and throws off our data. Because of this, we use the Euler-Cromer method when solving for x and y.

4. The _make-plots_ is next. The purpose of this function is to create the graphs once we call it later on. We make three separate graphs with this, which are its x and y positions, its distance vs. time, and its velocity vs. time. It takes in tarr, xarr, yarr, vxarr, and vyarr. We also utilize plt.subplot in this function to keep the graphs in the same image. For the first graph(x and y), we use plt.scatter while the others just use plt.plot.

5. We finally get to creating our main function, accordingly named _main_. Here, we call all the other functions we set up previously. For the inputs, we use x0, y0, v0x, v0y, tmax, dt, and cromer=True. We call initialize, calculate, and make-plots so we can run these all through one function instead.

6. 