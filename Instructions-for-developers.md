### Updating the Hector input catalogue
`io.hector.make_metadata_df()` reads an input catalogue (stored in `data/0_2cubed_galaxies_v0_01.txt`) to get "metadata" e.g. stellar masses, redshifts, etc. for each galaxy. The precise format and contents of this file will undoubtedly change with future data releases. It's therefore important to update `make_metadata_df()` appropriately so that it correctly reads in the catalogue. 

**Important note**: If you update the file format of the input catalogue (e.g. change it from a .txt file to .fits) and find that the integration/regression tests pass locally but fail when run remotely as part of a GitHub workflow, it may be because GitHub can't "see" the file. Make sure you have added the appropriate extension to the `package_data` entry in `setup.py`, e.g.:
```
package_data={
    "spaxelsleuth": ["**/*.csv", "**/*.json", "**/*.txt",  "**/*.fits"]
}
```

### Using Git LFS for running Hector integration & regression tests locally 
Due to the hard GitHub repository size limit, it is not feasible to run GitHub workflows for Hector data on large numbers of galaxies (as of May 2024, the tests are only run on data products from a single galaxy). Additionally, it is not possible to upload individual files >100 MB in size to GitHub unless you use Git Large File Storage (LFS) (I experimented with using this and decided against it since it was unintuitive and cumbersome to use, and [can result in the repository becoming bricked such that it must be permanently deleted and re-created](https://docs.github.com/en/repositories/working-with-files/managing-large-files/removing-files-from-git-large-file-storage#git-lfs-objects-in-your-repository)). As a result, the current automatic tests are not very comprehensive since they only run on a single galaxy. 

**I _strongly_ recommend that future developers run their own tests on a larger number of galaxies using files stored locally**:
1. First, run `pytest` on the Hector integration & regression tests to make sure they do not return any errors on the single galaxy:
```
cd tests/integration_tests
pytest hector* 
```
2. Then, copy the input files for a larger number of galaxies into the appropriate folders within `tests/data/hector/` 
3. Run `tests/hector_integration_test.py` to create new "reference" DataFrames against which future DataFrames can be compared.
4. **IFF you are satisfied that they do not contain any bugs or errors**, copy the newly made DataFrames from `tests/output/hector` to `tests/reference/hector`.
5. Run `tests/hector_regression_test.py` one more time to check that you've copied the DataFrame over correctly.
6. Repeat step 5 whenever any changes are made. 
