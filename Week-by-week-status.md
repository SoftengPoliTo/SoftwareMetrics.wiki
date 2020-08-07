## 2020-02-24 --> 2020-02-28

### Done
- Added all known `Git` submodules to `SoftwareMetrics`
- Prepared `SoftwareMetrics` to compare C and Rust code
- Added an option to run only a subset of tools on `SoftwareMetrics`
- Added an option to save a `json` file using the name of the output directory
- Reformatted `SoftwareMetrics` code
- Fixed some `CCCC` bugs
- `rust-code-analysis` can now output metrics as `json` files

### To Do
- Refactor the `json` file for the `rust-code-analysis`
- Add tests to compare metrics produced by different tools
- Remove `json` fields that could determine wrong comparisons, such as the filename field
- Add tests to compare `json` diff produced by the same tools. We expect that for the same metrics there won't be differences.
- (Low proability) Start to document `rust-code-analysis`
- (Low probability) Implement an stdout version of `dump_json` and the `pretty` option for `rust-code-analysis`  

### Problems
- Difficulty to understand how to run tests, I would recommend to create a `Wiki` page with all the possible ideas for tests
- List in the `Tools Analysis` page the most important metrics to be considered and which ones should be implemented first

## 2020-03-02 --> 2020-03-06

### Done
- Refactored the logging functions in `SoftwareMetrics`
- Added a script, called `metric-diff`, to compare metrics produced by different tools in order to verify if they are identical
- Wrote a `bubble_sort` algorithm in `Rust` using a `C-like` syntax 
- Added a test mode option to `analyzer` to output the standardized `json` files produced by different tools such that it is much easier to compare metrics
- Added some tests to `SoftwareMetrics` that compares if `rust-code-analysis` and `tokei` LOC metrics are identical. Tests are run automatically using `GitHub Actions`
- Defined the `json` standard that will be used for metric comparisons
- Tried to reduce metrics ambiguity
- Wrote a report to briefly explain `rust-code-analysis`

### To Do
- Refactor the `json` file for the `rust-code-analysis` on `SoftwareMetrics`
- Fix some bugs in `SoftwareMetrics`
- Add more tests to compare metrics produced by different tools
- Fix some bugs and wrong metrics in the `rust-code-analysis` codebase
- Enhance function spaces and metrics output
- (Low proability) Start to document `rust-code-analysis`
- (Low probability) Implement an stdout version of `dump_json` and the `pretty` option for `rust-code-analysis`  

### Problems
- Understand notations used in literature for metrics

## 2020-03-09 --> 2020-03-13

### Done
- Refactored the `json` file for the `rust-code-analysis` on `SoftwareMetrics`
- Standardized every tools' output on `SoftwareMetrics`
- Fixed bad formatted output for the producer mode on `SoftwareMetrics` 
- Fixed some minor bugs on `SoftwareMetrics`
- Extended `metric-diff` such that files and functions metrics are considered
- Added tests to compare the same metrics but produced by different tools
- Implemented the `CLOC` metric on `rust-code-analysis`
- Fixed some wrong calculations for`SLOC` and `LLOC` metrics on `rust-code-analysis`
- Extended the `README` on `rust-code-analysis`

### To Do
- Fix the `Halstead` metric
- Try to make `SoftwareMetrics` tests pass
- Improve the `rust-code-analysis` output using `Tokei` as example
- (Medium proability) Start to document `rust-code-analysis`
- (Low probability) Implement an stdout version of `dump_json` and the `pretty` option for `rust-code-analysis`  

### Problems

## 2020-03-16 --> 2020-03-20

### Done
- Fixed the `Halstead` suite on `rust-code-analysis`
- Added two more metrics to the `Halstead` suite on `rust-code-analysis`
- Renamed metrics according to the scientific literature on `rust-code-analysis`
- Fixed `rust-code-analysis` build on `Windows`
- Fixed a bug that prevented input json files to be loaded correctly on `SoftwareMetrics`
- Refactored `SoftwareMetrics` README and Makefile
- Made `SoftwareMetrics` test pass
- Started to figure out how to oxidize `tree-sitter-core`
- Started to implement the `MI` metric
 

### To Do
- Add `resampler.c` and other tests to `SoftwareMetrics`
- Adjust the `LLOC` and implement the `LOC` on `rust-code-analysis`
- Implement the `MI` metric
- (Medium Probability) Implement the `NOM` metric on `rust-code-analysis`
- (Medium probability) Start to implement the `STAT` metric on `rust-code-analysis`
- (Low probability) Improve the `rust-code-analysis` output using `Tokei` as example
- (Low probability) Start to document `rust-code-analysis`
- (Low probability) Implement an stdout version of `dump_json` on `rust-code-analysis`
- (Low proability) Implement the `pretty` option on `rust-code-analysis`  

### Problems

## 2020-03-23 --> 2020-03-27

### Done
- Added `resampler.c` tests to `SoftwareMetrics`
- Added more assets to `SoftwareMetrics`
- Removed tests between bugged or no longer developed tools on `SoftwareMetrics`
- Implemented the `MI` metric on `rust-code-analysis`
- Adjusted the `LLOC` and implement the `LOC` on `rust-code-analysis`
- Fixed the `CLOC` on `rust-code-analysis`
- Added more operators and operands to the `Halstead` metric on `rust-code-analysis` 
- Added Github Actions to `tree-sitter-core`
- Fixed `tree-sitter-core` build for `Rust` stable version
- Divide `tree-sitter-core` enormous library into smaller files 

### To Do
- Implement the `NOM` metric on `rust-code-analysis`
- Implement the `STAT` metric on `rust-code-analysis`
- Implement the `pretty` option on `rust-code-analysis`
- (Medium probability) Oxidize more `tree-sitter-core`
- (Medium probability) Implement an stdout version of `dump_json` on `rust-code-analysis
- (Low probability) Improve the `rust-code-analysis` output using `Tokei` as example
- (Low probability) Start to document `rust-code-analysis``

### Problems

## 2020-03-30 --> 2020-04-03

### Done
- Implemented the `NOM` metric on `rust-code-analysis`
- Implement the `pretty` option on `rust-code-analysis`
- Fixed `MI` metric on `rust-code-analysis`
- Fixed some tests on `SoftwareMetrics`
- Started to improve the `tree-sitter-core`'s CI 

### To Do
- Add `BLANK` metric to `LOC` on `rust-code-analysis`
- Fix `CLOC` on `rust-code-analysis`
- Add more unit-tests on `rust-code-analysis`
- (Medium probability) Implement an stdout version of `dump_json` on `rust-code-analysis
- (Low probability) Improve the `rust-code-analysis` output using `Tokei` as example
- (Low probability) Start to document `rust-code-analysis``

### Problems
- Slow down caused by discussions related to the improvement of `rust-code-analysis`

## 2020-04-06 --> 2020-04-10

### Done
- Added `BLANK` metric to `LOC` on `rust-code-analysis`
- Fixed `CLOC` on `rust-code-analysis`
- Added more unit-tests on `rust-code-analysis`
- Cleaned up `SoftwareMetrics` a bit

### To Do
- Finish to implement the `LLOC` metric
- Implement an stdout version of `dump_json` on `rust-code-analysis`
- Start to document `rust-code-analysis`
- (Medium probability) Start to implement other output formats for `rust-code-analysis`
- (Low probability) Start to implement the `CHANGE` metric
- (Low probability) Improve the `rust-code-analysis` output using `Tokei` as example

### Problems
- Slow down caused by discussions related to the improvement of `rust-code-analysis`

## 2020-04-13 --> 2020-04-17

### Done
- Finished to implement the `LLOC` metric on `rust-code-analysis`
- Implemented an stdout version of `dump_json` on `rust-code-analysis`
- Fixed `BLANK` metric on `rust-code-analysis`
- Started to document `rust-code-analysis`

### To Do
- Continue to document `rust-code-analysis`
- Start to implement other output formats for `rust-code-analysis`
- (Low probability) Start to implement the `CHANGE` metric
- (Low probability) Improve the `rust-code-analysis` output using `Tokei` as example

### Problems

## 2020-04-20 --> 2020-04-24

### Done
- Refactored and better organized the code of `rust-code-analysis`
- Dumped function spaces as different output formats (cbor, json, toml, yaml)
- Continued to document `rust-code-analysis`

### To Do
- Implement Tokei's tabular output on `rust-code-analysis`
- Continue to document `rust-code-analysis`
- (Medium probability) Implement the `CHANGE` metric

### Problems

## 2020-04-27 --> 2020-05-01

### Done
- Structured how to aggregate metrics between files on `rust-code-analysis`
- Refactored and better organized the code of `rust-code-analysis`
- Continued to document `rust-code-analysis`

### To Do
- Add the `download artifact` command to `task-boot` in order to deploy `rust-code-analysis` on `Windows`
- Continue to document `rust-code-analysis`
- (Medium probability) Implement the `CHANGE` metric

### Problems

## 2020-05-04 --> 2020-05-08

### Done
- Added the `download artifact` command to `task-boot` in order to deploy `rust-code-analysis` on `Windows`
- Continued to develop the CI task for Windows deployment
- Finished to refactor `rust-code-analysis`

### To Do
- Continue to document the code of `rust-code-analysis`
- Explain how `rust-code-analysis` is structured and should be used
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-05-11 --> 2020-05-16

### Done
- Added a documentation site for `rust-code-analysis` using `mdbook`
- Fixed `CI` problems on `rust-code-analysis`
- Added more options to `task-boot` in order to simplify the CI of `rust-code-analysis`

### To Do
- Continue to document the code of `rust-code-analysis`
- Start to implement tests on `SoftwareMetrics` using `rust-code-analysis`
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-05-18 --> 2020-05-22

### Done
- Continued to document `rust-code-analysis`
- Refactored some of the `rust-code-analysis` code

### To Do
- Finish to document the code of `rust-code-analysis`
- Start to implement tests on `SoftwareMetrics` using `rust-code-analysis`
- (Low probability) Implement the `Cognitive Complexity` metric
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-05-25 --> 2020-05-29

### Done
- Finished to document `rust-code-analysis`
- Moved `web` crate into `rust-code-analysis-cli` workspace

### To Do
- Start to clean up some API on `rust-code-analysis`
- Start to implement the `Cognitive Complexity` metric
- Start to implement tests on `SoftwareMetrics` using `rust-code-analysis`
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-06-01 --> 2020-06-05

### Done
- Cleaned up some API on `rust-code-analysis`
- Started to implement the `Cognitive Complexity` metric

### To Do
- Continue to implement the `Cognitive Complexity` metric
- Start to implement tests on `SoftwareMetrics` using `rust-code-analysis`
- (Low probability) Implement the `CHANGE` metric

## 2020-06-08 --> 2020-06-12

### Done
- Finished to implement the `Cognitive Complexity` for Python
- Added `Python` tests for `Cognitive Complexity`
- Started to implement a CI task that automatically deploys the documentation of `rust-code-analysis`
- Added a command line option to print all `rust-code-analysis` supported languages

### To Do
- Implement the `Cognitive Complexity` metric for `Rust` and `C` languages
- Implement a `task-boot` command to push commits on a `Git` repository
- Implement a `task-boot` command to publish `Rust` crates on `crates.io`
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-06-15 --> 2020-06-19

### Done
- Implemented a `task-boot` command to push commits on a `Git` repository
- Implemented a `task-boot` command to publish `Rust` crates on `crates.io`
- Added some `Cognitive Complexity` tests for `Rust`
- Started to write my section of the paper

### To Do
- Continue to implement the `Cognitive Complexity` for `Rust` and `C` languages
- Finish to write my section of the paper
- Add a CI task to automatically publish `rust-code-analysis` on `crates.io`
- (Low probability) Implement the `CHANGE` metric

### Problems


## 2020-06-22 --> 2020-06-26

### Done
- Implemented the `Cognitive Complexity` metric for `Rust` and `C` languages
- Finished to write my section of the paper
- Added a CI task to automatically publish `rust-code-analysis` on `crates.io`
- Refactored CI tasks a bit
- Made the function spaces returned by `rust-code-analysis` independent from their parsers 

### To Do
- Implement some special cases for `Cognitive Complexity`
- Refactor `Cognitive Complexity` code
- Move the code used to dump formats from the library to the command line interface
- Review my section of the paper
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-06-29 --> 2020-07-03

### Done
- Implemented some special cases for `Cognitive Complexity`
- Improved `Halstead` implementation
- Moved the code used to dump formats from the library to the command line interface
- Indexed in a better way some pages of the documentation website
- Reviewed my section of the paper


### To Do
- Refactor `Cognitive Complexity` code
- Add a way to print `Halstead` operands and operators
- Fix how `sloc` counts blank lines at the end of a file
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-07-06 --> 2020-07-10

### Done
- Refactored `Cognitive Complexity` code
- Fixed how `sloc` counts blank lines at the end of a file
- Fixed some `rust-code-analysis` tests

### To Do

- Add a way to print `Halstead` operands and operators
- Start to implement some tests in order to compare different languages
- (Low probability) Implement the `CHANGE` metric

### Problems

## 2020-07-13 --> 2020-07-17

### Done
- Added a way to represent pointers as arrays in `cbindgen`
- Fixed some `rust-av` issues
- Started to implement a function to print `Halstead` operands and operators
- Started to document `rust-av` structures and methods

### To Do
- Start to implement some tests in order to compare different languages
- Continue to implement a function to print `Halstead` operands and operators
- Continue to document `rust-av`
- (Low probability) Implement the `CHANGE` metric

### Problems
- Slowing down the pace due to summer holidays


### Problems

## 2020-07-20 --> 2020-07-24

### Done
- Refactored `SoftwareMetrics` code
- Fixed `SoftwareMetrics` tests
- Continued to document `rust-av`

### To Do
- Add some `rust-code-analysis` use cases to the paper
- Continue to implement some tests in order to compare different languages
- Continue to document `rust-av`
- (Low probability) Implement the `CHANGE` metric

### Problems
- Slowing down the pace due to summer holidays

## 2020-07-27 --> 2020-07-31

### Done
- Added some `rust-code-analysis` use cases to the paper
- Started to implement the code to compare projects written in different programming languages on `SoftwareMetrics`
- Continued to document `rust-av`

### To Do
- Fix wrong metrics on `rust-code-analysis`
- Merge old `rust-code-analysis` pull requests
- Finish to implement the code to compare projects written in different programming language on `SoftwareMetrics`
- (Low probability) Implement the `CHANGE` metric

### Problems
- Slowing down the pace due to summer holidays


## 2020-08-03 --> 2020-08-07

### Done
- Fixed wrong metrics on `rust-code-analysis`
- Merged old `rust-code-analysis` pull requests
- Implemented the code to compare projects written in different programming language on `SoftwareMetrics`

### To Do

### Problems
- Planned time off period


## Week-by-week template

```
## <date>
### Done
- a
- b
### To Do
- a
- b
### Problems
- a
- b
```