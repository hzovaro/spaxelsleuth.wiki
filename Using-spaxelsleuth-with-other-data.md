`spaxelsleuth` contains a number of useful tools and functions you can use to manipulate data from any IFU survey or observations, as long as the data is presented in the correct format. See the [[column descriptions page|Column-descriptions]] for details on the naming conventions for various quantities. 

For example, the `utils` submodule contains the following functions to calculate various quantities and perform actions on a supplied DataFrame:
* `dqcut.compute_SN()` - compute emission line S/N
* `dqcut.set_flags()`, `dqcut.apply_flags()` - set and apply data quality and S/N cuts 
* `extcorr.compute_A_V()`, `extcorr.apply_extinction_correction()` - use the Balmer decrement to compute the interstellar extinction and apply extinction correction to emission line fluxes
* `continuum.compute_EW()` - compute Ha equivalent widths 
* `continuum.compute_continuum_luminosity()`, `linefns.compute_eline_luminosity()` - compute continuum and emission line luminosities
* `linefns.ratio_fn()` - evaluate commonly used emission line ratios (e.g., [OIII]5007/Hbeta)
* `linefns.bpt_fn()` - determine the BPT classification in each spaxel
* `linefns.compute_SFR()` - compute the star formation rate from the Ha flux
* `linefns.compute_FWHM()` - compute emission line FWHMs from Gaussian velocity dispersions
* `metallicity.calculate_metallicity()` - compute gas-phase metallicities using a selection of strong-line diagnostics
* `misc.compute_gas_stellar_offsets()` - compute offsets between gas and stellar kinematics 
* `misc.compute_log_columns()` - compute log quantities 
* `misc.compute_component_offsets()` - compute offsets between kinematic components, e.g. difference in LOS velocity between the narrow and broad emission line components

`utils.addcolumns.add_columns()` is a convenience function that will apply all of these functions to a DataFrame in the correct order.