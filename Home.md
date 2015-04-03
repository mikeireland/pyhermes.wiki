## Documentation 

The documentation for PyHERMES is located in the doc directory of the main repository, and is created with sphinx. Please use this for lists of useful features not in the code, and generally "in-progress" stuff.

## TODO list

* Darks are not taken into account. It would be good to use darks.
* Take into account the rotation of the earth in the velocity correction. 
* Complete ``combine_multi_epoch_spectra`` to be compatible with GALAH WG6.
* - Make the 2 extensions (including fiber table) saved in the right way
* Explicitly check the wavelength scale solution for longer wavelengths. 
* NB Jane doesn't want to produce standardised RV code until her thesis is in. SO... she has put the python code as
a single module into pyhermes. Jane + Mike has to include this module and make it operate on the designated GALAH WG6 format.
* (for Ly) Extract an arc file like a star file, including dead fibers, and determine how much cross talk there is and how much the resolution change *as extracted in each code*.