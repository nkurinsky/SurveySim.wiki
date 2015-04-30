# SurveySim: A MCMC Survey Simulator
SurveySim has been designed to test the depth and breadth of SED libraries as well as to constrain evolutionary properties of luminosity functions, in order to provide a framework by which large surveys with low spectral resolution can be used to determine larger evolutionary 

## Installation
Follow the instructions in the README (will elaborate later)

## Running SurveySim
SurveySim can be run with either two or three input files, depending whether you want to fit an existing survey or simulate a hypothetical survey with fixed evolutionary parameters. We employ the FITS format for easier I/O, file creation, and a more compact data organization. Below are the arguments which may be passed to the executable:
* -h: Print Help Message
* -v: Force Verbose Output
* [ModelFile](ModelFile): Mandatory argument. This file contains the filters, parameters, and simulation settings. 
* SEDFile: Mandatory arguemnt. This file contains the SED library, which 
* Observations: Band-matched observations corresponding to the filters provided in the modelFile
* -o Outfile: Each extension contains different information resulting from the fitter and results of the final simulation
For more information on how to construct or manipulate each file, see the corresponding pages.

To simulate a survey with given parameters, the command

    SurveySim model.fits templates.fits -o simulation.fits

and to fit observations contained in ex_obs.fits, 

    SurveySim model.fits templates.fits ex_obs.fits -o fit.fits

SurveySim can either be run through steering scripts (the pyfits package in python is an excellent FITS file interface for updating model files and plotting output) or through the GUI, which allows easy manipulation of the model file and full support for a wide array of filters.

# Further References
* [SurveySim Homepage (Stanford)](http://stanford.edu/~kurinsky/SurveySim.html)
* [IAU Symposium Conference Proceeding on SurveySim (May 2014)](http://arxiv.org/abs/1407.0903)
* [Undergraduate Honors Thesis on Early Version (April 2014)](http://www.stanford.edu/~kurinsky/Papers/UndergraduateThesis.pdf)