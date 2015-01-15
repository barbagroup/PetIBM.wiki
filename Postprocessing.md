Three postprocessing scripts are available in the folder `${PETIBM_DIR}/scripts/python`: `plot.py`, `plot2d.py` and `plot3d.py`.

## `plot.py`

This script can be used to plot the x and y components of velocity, the pressure and the vorticity at every saved time step of a 2-D PetIBM simulation. It uses the `python` module `matplotlib` to generate the plots.

Provide the case folder when running the script:

	> ./scripts/python/plot.py -folder cases/2d/lidDrivenCavity/Re100

To specify the extents of the plot region, use the following options:

	> ./scripts/python/plot.py -folder cases/2d/cylinder/Re40 -xmin -2 -xmax 4 -ymin -3 -ymax 3

For a complete list of available command line options, run the script with the `-h` or `--help` flag:
    
	> ./scripts/python/plot.py -h