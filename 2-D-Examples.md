To run the following cases, first switch to the PetIBM root directory:

    > cd $PETIBM_DIR

<a name='Cavity-Re100'/>
## Lid-driven cavity at Re=100

Run the case in parallel:

    > make cavityRe100Parallel

When the above `make` rule is used, the code is run using 4 MPI processes. The conjugate gradient method is used to solve for both the intermediate velocity and the pressure. A block-Jacobi preconditioner is used for the intermediate velocity, and a smoothed-aggregation preconditioner is used for the pressure.

Post-process the results:

    > python scripts/python/plot.py -folder cases/2d/lidDrivenCavity/Re100

The x-velocity, y-velocity, vorticity and pressure are plotted and saved in the folder `cases/2d/lidDrivenCavity/Re100/output`.