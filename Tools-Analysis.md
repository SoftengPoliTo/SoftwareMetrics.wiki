Metrics calculated by each tool

|                       | Sloc | Lloc |       Cloc      | CC | Halstead | C&K | WMC | MI |
|:---------------------:|:----:|:----:|:---------------:|:--:|:--------:|:---:|:---:|:--:|
|         Tokei         |   x  |   x  |        x        |    |          |     |     |    |
|   rust-code-analysis  |   x  |   x  | easy to compute |  x |     x    |     |     |    |
|          CCCC         |      |      |                 |  x |          | x(*)|  x  |    |
| Halstead Metrics Tool |      |      |                 |    |     x    |     |     |    |
|         Lizard        |   x  |   x  |        x        |  x |          |     |     |  x |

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

<br>

(*) CCCC compute only 4 of the 6 metrics of C&K: CBO, DIT, NOC, WMC.