# Instructions for developers 

### Using Git LFS for running Hector integration & regression tests locally 
Due to the large size (>100 MB) of the input FITS files required for integration & regression testing for the Hector submodule (found in `tests/data/hector`), Git Large File Storage (LFS) has been used to upload these to GitHub. If you do not have Git LFS installed, you can still clone into the repository, but the large files will not be fully downloaded and will instead represent pointers, meaning that the Hector integration & regression tests will fail. 

To properly download the Hector test files, you will need to install [Git Large File Storage](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage):
1. Install Git LFS using the instructions [here](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage). 
2. 

Note that this only affects the Hector data, because the SAMI test data files are all <100 MB, and therefore do not require LFS to be uploaded to GitHub. 

**If you can't get Git LFS to work and you can't access the test data:** don't panic! You can simply run the tests on some data you've downloaded locally. All you have to do is modify `tests/integration_tests/test_config.json` and change the `output_path`, `reference_output_path`, `input_path` and `data_cube_path` entries for `hector` to point to wherever your files are locally. Or, just copy the files into the `test/data/hector` subfolders as necessary. 