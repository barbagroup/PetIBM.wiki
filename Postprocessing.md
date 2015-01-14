Three postprocessing scripts are available in the folder `${PETIBM_DIR}/scripts/python`: `plot.py`, `plot2d.py` and `plot3d.py`.

## `plot.py`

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