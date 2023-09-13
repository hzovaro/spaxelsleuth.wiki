A Jupyter notebook showing you how to get up and running with `spaxelsleuth` using the SAMI data set is provided in examples/Examples - SAMI.ipynb. This notebook shows you how to create the necessary DataFrames and how to create plots. *I highly recommend you start here*.

The most basic way to use `spaxelsleuth` with SAMI data is as follows:

1. Download the SAMI data following the steps below.

2. Create a config file and save it as `/path/to/config/file/.my_custom_config`:

```!json
{
    "sami": {
        "output_path": "/some/path/spaxelsleuth_outputs/",
        "input_path": "/some/path/sami_data_products/",
        "data_cube_path": "/some/path/sami_data_cubes/"
    }
}
```

3. Load the config file:

```!py
from spaxelsleuth import load_user_config
load_user_config("/path/to/config/file/.my_custom_config.json")
```

4. Create the metadata DataFrame, which containts redshifts, stellar masses, and other "global" galaxy properties for each SAMI galaxy:

```!py
from spaxelsleuth.loaddata.sami import make_sami_metadata_df
import os
make_sami_metadata_df(nthreads=os.cpu_count())
```

5. Create the SAMI spaxel DataFrame:
```!py
from spaxelsleuth.loaddata.sami import make_sami_df
make_sami_df(bin_type="default", 
             ncomponents="recom", 
             eline_SNR_min=5, 
             correct_extinction=True,
             metallicity_diagnostics=["R23_KK04"],
             nthreads=N)
```
where `N` is the number of threads you would like to use. 

See the docstrings within for details on how to process data with different emission line fitting and/or binning schemes, how to apply different S/N cuts, etc. **Note that you will need approximately 8 GB to store the DataFrame containing all SAMI galaxies.**


5. After running `make_sami_df()`, load the DataFrames:

```!py
from spaxelsleuth.loaddata.sami import load_sami_df, load_sami_metadata_df
df_metadata = load_sami_metadata_df()
df = load_sami_df(ncomponents="recom",
                  bin_type="default",
                  eline_SNR_min=5,
                  correct_extinction=True)
```

6. Do your analysis - e.g., make some plots:

```!py
# Histograms showing the distribution in velocity dispersion
import matplotlib.pyplot as plt
from astropy.visualization import hist
fig, ax = plt.subplots(nrows=1, ncols=1)
for nn in range(1, 4):
    hist(df[f"sigma_gas (component {nn})"].values, bins="scott", ax=ax, range=(0, 500), density=True, histtype="step", label=f"Component {nn}")
ax.legend()
ax.set_xlabel(r"\sigma_{\rm gas}")
ax.set_ylabel(r"N (normalised)")


# Plot a 2D histogram showing the distribution of SAMI spaxels in the WHAN diagram
from spaxelsleuth.plotting.plottools import plot_empty_BPT_diagram, plot_BPT_lines
from spaxelsleuth.plotting.plotgalaxies import plot2dhistcontours, plot2dscatter
plot2dhistcontours(df=df,
              col_x=f"log N2 (total)",
              col_y=f"log HALPHA EW (total)",
              col_z="count", log_z=True,
              plot_colorbar=True)
```
