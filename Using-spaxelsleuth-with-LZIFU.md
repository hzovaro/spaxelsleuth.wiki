`spaxelsleuth` works directly with data output by [LZIFU](https://github.com/hoiting/LZIFU). Simply modify your configuration file to point to your LZIFU data products as follows:
```!json
{
    "lzifu": {
        "output_path": "/some/path/spaxelsleuth_outputs/",
        "input_path": "/some/path/lzifu_data_products/"
    },
    ...
}
```

# Usage 

The most basic way to use `spaxelsleuth` with LZIFU data is as follows:

1. Create LZIFU spaxel DataFrames by running `loaddaata.lzifu.make_lzifu_df()`. See the docstrings within for details on how to process data with different emission line fitting and/or binning schemes, how to apply different S/N cuts, etc.
2. After running `make_lzifu_df()`, the DataFrame can be loaded using `loaddata.lzifu.load_lzifu_df()`. 
3. Use `loaddata.lzifu.add_metadata()` to merge the DataFrame with another containing metadata (e.g. stellar masses, position angles, etc.).

A Jupyter notebook showing you how to get up and running with `spaxelsleuth` using LZIFU data is provided in examples/Examples - LZIFU.ipynb. This notebook shows you how to create the necessary DataFrames and how to create plots. *I highly recommend you start here*. 