# Gaia DR4: RVS Line Spread Function tutorial

## Introduction

The observed Gaia RVS spectra are affected by instrumental broadening, which is described by the line spread function (LSF). Therefore, to perform a meaningful comparison, synthetic or high-resolution observed spectra have first to be convolved with the RVS LSF (DR4 papers, e.g. Creevey et al. 2026, Palicio et al. 2026) to reproduce the instrumental spectral resolution. It was shown by Palicio et al. 2026 (references therein) that, in a first order, the LSF significantly depends on the field of view and that the use of mean LSFs taking this into account was greatly improving the residuals.

This notebook provides a Python recipe for convolving high-resolution (HR) observed or synthetic spectra with the co-added Gaia RVS line spread functions (LSFs). The purpose is to account for the instrumental broadening introduced by the RVS, allowing high-resolution reference spectra to be compared with Gaia observations.

To illustrate the procedure, we compare the high-resolution solar flux spectrum of Wallace et al. (2011, https://nso.edu/data/historical-data/the-solar-flux-spectrum/) with the Gaia RVS epoch and mean spectra of several solar analogues identified by Soubiran et al. (2018, A&A, 616, A7).

In this example, we apply the following operations to the solar spectrum:

- Convert the wavelength scale from air to vacuum;
- Apply a Doppler shift corresponding to the radial velocity of each solar analogue, as retrieved from the SIMBAD database (CDS);
- Convolve the spectrum with the appropriate RVS LSF (FoV 1, FoV 2, or mean);
- Adjust the continuum of the convolved spectrum to match the observations.

The largest deviations between the convolved solar spectrum and the Gaia observations are found in the cores of the Ca II triplet lines, where differences in chromospheric activity between the Sun and the solar analogues may contribute to the discrepancies. Nevertheless, the residuals are typically within 3% of the observed flux.

More in formation about the LSFs is found in https://www.cosmos.esa.int/web/gaia/dr4-radial-velocity-spectrometer-line-spread-functions.

## Acknowledgements

The high-resolution solar flux spectrum used in this tutorial is taken from the atlas of Wallace et al. (2011), published by the National Solar Observatory (NSO). We thank Drs. A.Korn and N.Piskunov for providing a copy of the spectrum.

## Requirements

This tutorial requires Python 3 and the packages listed in requirements.txt. They can be installed using:

pip install -r requirements.txt

To run it properly, the following directories are needed:

- data: contains the RVS epoch spectra of the Solar twin stars downloaded from the archive
- sun: contains the Solar spectrum
- lsf: contains a copy of the mean Field of View LSFs, and overall mean LSF. 