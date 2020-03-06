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
- (Low proability) Start to document the `rust-code-analysis`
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
- Defined the `json` standard that will be used for metrics comparisons
- Tried to reduce metrics ambiguity
- Wrote a report to briefly explain `rust-code-analysis`

### To Do
- Refactor the `json` file for the `rust-code-analysis`
- Fix some bugs in `SoftwareMetrics`
- Add more tests to compare metrics produced by different tools
- Fix some bugs and wrong metrics in the `rust-code-analysis` codebase
- Enhance function spaces and metrics output
- (Low proability) Start to document the `rust-code-analysis`
- (Low probability) Implement an stdout version of `dump_json` and the `pretty` option for `rust-code-analysis`  

### Problems
- Understand notations used in literature for metrics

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