Three postprocessing scripts are available in the folder `${PETIBM_DIR}/scripts/python`: `plot.py`, `plot2d.py` and `plot3d.py`.

## `plot.py`

This script can be used to plot the x and y components of velocity, the pressure and the vorticity at every saved time step of a 2-D PetIBM simulation. It uses the `python` module `matplotlib` to generate the plots.

	> ./scripts/python/plot.py -folder cases/2d/cylinder/Re40

For a list of all the command line options, run the script with the `-h` or `--help` flag:
    
	> ./scripts/python/plot.py -h
	usage: plot.py [-h] [-folder FOLDER] [-xmin XMIN] [-xmax XMAX] [-ymin YMIN]
	               [-ymax YMAX] [-vortlim VORTLIM] [-numlevels NUMLEVELS]
	               [-startStep STARTSTEP] [-nsave NSAVE] [-nt NT]
	
	Plots contours for flow variables
	
	optional arguments:
	  -h, --help            show this help message and exit
	  -folder FOLDER        Case folder (default: cases/2d/cylinderRe40)
	  -xmin XMIN            lower x-limit of the plotting region (default: -inf)
	  -xmax XMAX            upper x-limit of the plotting region (default: inf)
	  -ymin YMIN            lower y-limit of the plotting region (default: -inf)
	  -ymax YMAX            upper y-limit of the plotting region (default: inf)
	  -vortlim VORTLIM      largest absolute value among contour lines displayed
	                        (default: 3)
	  -numlevels NUMLEVELS  number of vortex contour line levels (choose an even
	                        number) (default: 16)
	  -startStep STARTSTEP  start step (default: -1)
	  -nsave NSAVE          nsave (default: -1)
	  -nt NT                nt (default: -1)