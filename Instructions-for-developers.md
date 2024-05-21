### Updating the Hector input catalogue
`io.hector.make_metadata_df()` reads an input catalogue (stored in `data/0_2cubed_galaxies_v0_01.txt`) to get "metadata" e.g. stellar masses, redshifts, etc. for each galaxy. The precise format and contents of this file will undoubtedly change with future data releases. It's therefore important to update `make_metadata_df()` appropriately so that it correctly reads in the catalogue. 

**Important note**: If you update the file format of the input catalogue (e.g. change it from a .txt file to .fits) and find that the integration/regression tests pass locally but fail when run remotely as part of a GitHub workflow, it may be because GitHub can't "see" the file. Make sure you have added the appropriate extension to the `package_data` entry in `setup.py`, e.g.:
```
package_data={
    "spaxelsleuth": ["**/*.csv", "**/*.json", "**/*.txt",  "**/*.fits"]
}
```

### Running Hector integration & regression tests locally 
Due to the hard GitHub repository size limit, it is not feasible to run GitHub workflows for Hector data on large numbers of galaxies (as of May 2024, the tests are only run on data products from a single galaxy). Additionally, it is not possible to upload individual files >100 MB in size to GitHub unless you use Git Large File Storage (LFS) (I experimented with using this and decided against it since it was unintuitive and cumbersome to use, and [can result in the repository becoming bricked such that it must be permanently deleted and re-created](https://docs.github.com/en/repositories/working-with-files/managing-large-files/removing-files-from-git-large-file-storage#git-lfs-objects-in-your-repository)). As a result, the current automatic tests are not very comprehensive since they only run on a single galaxy. 

**I _strongly_ recommend that future developers run their own tests on a larger number of galaxies using files stored locally**:
1. First, run `pytest` on the Hector integration & regression tests to make sure they do not return any errors on the single galaxy:
```
cd tests/integration_tests
pytest hector* 
```
2. Make a copy of `tests/integration_tests/test_config.json` called `tests/integration_tests/local_test_config.json`.

3. Create a new directory `tests/local_test_data/hector/` to store the test data set. **Note that the directory structure in `data/` must match the expected locations of the different data products in `io.hector`.** As of May 2024 it should look like this: 

```
tests/local_test_data/hector/
├── data
│   ├── cont_subtracted
│   ├── cubes
│   ├── emission_cubes
│   ├── gauss_fits
│   └── initial_stel_kin
├── output
└── reference
```

3. Modify `local_test_config.json` to point to the directories containing your test data set: 
```json
    "hector": {
        "output_path": "../local_test_data/hector/output/",
        "reference_output_path": "../local_test_data/hector/reference/",
        "input_path": "../local_test_data/hector/data/",
        "data_cube_path": "../local_test_data/hector/data/cubes"
    }
```

**Important note: if you've stored the local test data somewhere in the spaxelsleuth repository, be careful not to add or commit them to the repository!!**

4. Then, copy the input files for a larger number of galaxies into the appropriate subfolders within `/local_test_data/hector/data/`.

5. Run `tests/integration_tests/hector_integration_test.py` to create new "reference" DataFrames against which future DataFrames can be compared:
```bash
cd tests/integration_tests
python hector_integration_test.py local_test_config.json 
```
This will run `hector_integration_test.py` but will read & write files to the directories specified in `local_test_config.json` instead of the default `test_config.json`. 

6. **IFF you are satisfied that they do not contain any bugs or errors**, copy the newly made DataFrames from `/local_test_data/output/` to `/local_test_data/reference/`.

7. Run `python hector_integration_test.py local_test_config.json` one more time to check that you've copied the DataFrame over correctly.

8. Repeat step 7 whenever any changes are made. 
