# AstroGPU

Other teams may be interested in our prototype code which runs on the GPUs (with PGI 15.7) and has a ~4.4x speedup compared to OMP.  It can be found here: https://github.com/BoxLib-Codes/ode-openacc

The 4.4x speedup is achieved in the code in the first-order/ directory.  We implement here a simple first-order ode integrator operating on a simple network of 3 isotopes.  first-order/NOTES contains some notes about the code and lessons learned.

# GFDL


# HACME
We are hacking the [Accelerated Climate Model for Energy](http://climatemodeling.science.energy.gov/projects/accelerated-climate-modeling-energy), a coupled Earth system model for DOE climate research. The focus for this years' Hackathon will be continued work on the CAM atmosphere component (especially the dynamics) and an initial effort to port the new MPAS-Ocean model using OpenACC.

# NUMA


# NUCCOR

# PETTT_SAMI3
We are working to speed up a 2D physics-based model of the ionosphere [Sami2 is Another Model of the Ionosphere] (http://www.nrl.navy.mil/ppd/branches/6790/sami2). We have had some success in using OpenMP to improve the performance of the code and at the Hackathon we are targeting the same areas of the code using OpenACC. 

# STEPS


# UrbanSmart

# XGC