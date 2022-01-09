Welcome to the SolarCalc wiki!

**The Problem:**

Current solar power residential price calculators are crude and rely a-lot on rough estimation. They also fail to take into account deviation in the Sun's energy output due to variables such as cloud cover, location and local weather patterns. I plan to code a more comprehensive solar price calculator that takes these factors into account in order to better educate possible solar power consumers on the pros and cons of a given system. 

**Step 1 | Creating an Initial Prototype:**

Before we can create a better calculation system, we must first create a mockup of an existing system. Since no open source examples seem to be available I started by quickly writing one up in C++.I later converted this to python to better handle large data set management further down the line.

**Calculating the Sun's irradiation output:** 

The first characteristic that is going to make our calculator unique is its ability to take into account the suns irradiance. To do this there are a couple characteristics we must take into account. These are Location, Sun's Altitude and Time. While finding Location and Time are quite arbitrary, finding the Sun's Altitude at a given point is a little more complicated.

I\left (\beta \right)=I_{Bh}\cos \theta_i+I_DR_D+I_{Th}R_A(W/m2)(4.1)
