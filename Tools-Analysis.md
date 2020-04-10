Metrics calculated by each tool

|                       | Sloc | Lloc |       Cloc      | BLANK | CC | Halstead | C&K | WMC | MI |
|:---------------------:|:----:|:----:|:---------------:|:-----:|:--:|:--------:|:---:|:---:|:--:|
|         Tokei         |   x  |   x  |        x        |   x   |    |          |     |     |    |
|   rust-code-analysis  |   x  |   x  | easy to compute |   x   |  x |     x    |     |     |    |
|          CCCC         |      |      |                 |       |  x |          |x (*)|  x  |    |
| Halstead Metrics Tool |      |      |                 |       |    |     x    |     |     |    |
|         Lizard        |   x  |   x  |        x        |       |  x |          |     |     |  x |

(*) CCCC computes only 4 of the 6 `C&K`'s metrics: CBO, DIT, NOC, WMC.

<br>
<br>

Languages supported by each tool

|                       | Rust | C/C++ | Other Languages |
|:---------------------:|:----:|:-----:|:---------------:|
|         Tokei         |   x  |   x   |        x        |
|   rust-code-analysis  |   x  |   x   |        x        |
|          CCCC         |      |   x   |                 |
| Halstead Metrics Tool |      |   x   |                 |
|         Lizard        |      |   x   |        x        |