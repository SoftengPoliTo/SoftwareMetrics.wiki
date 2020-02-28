## 2020-02-24 --> 2020-02-28

### Done
- Added all known `Git` submodules to `SoftwareMetrics`
- Prepared `SoftwareMetrics` to compare C and Rust source codes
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