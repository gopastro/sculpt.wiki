specTools is a package for analysis spectra found in sculpt.utils.specTools. 

The file specOnlyFuncs are lower level functions for fitting spectral lines. The inputs of these function do not use the use the FITS HDU data but rather operate on the spectra only. This tool set was originally created to perform automated spectral line fitting  spectral line fitting. This includes a routine to find local spectral maxima, line fitting to separated spectral lines, and line fitting for overlapping spectral regions.

The file specCubes deals with large data arrays of spectra. FITS HDU data is preserved and returned along with the analysis. specCubes is a higher level wrapper of the functions found in specOnlyTools. 