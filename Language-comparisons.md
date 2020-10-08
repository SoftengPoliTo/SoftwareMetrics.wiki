# Language Comparisons

We are interested in comparing some simple algorithms, written each in different programming languages, through the use of static metrics. A static metric is obtained parsing and extracting information from a source code without depending on any information deduced at runtime. 

All considered metrics have been computed making use of a software written in `Rust` language and called: `rust-code-analysis`.   
This software can receive in input either single files or entire directories, detect whether they contain any kind of code written in one of its supported languages, and output the resultant static metrics in various formats: `textual`, `json`, `yaml`, `toml`, plus a binary one called `cbor`.

In the next sections, we will describe how comparisons have been implemented and the choices adopted during the development.

# Why have we chosen a software written in Rust?

Rust is an innovative programming language initially developed by `Mozilla` and currently maintained and improved by `Rust Foundation`.  
Its main goal consists of allowing everyone to build reliable and efficient software.

Speaking of its main characteristics, Rust is multi-paradigm programming language focused on performance and safety, especially safe concurrency.  
It can be used on different architectures with little effort and provide a good documentation for anyone who want to learn or improve their own knowledge of the language.  
In addition, it is quite pervasive in the industrial world, indeed hundreds of companies around the world are currently using Rust in production today for fast, low-resource, cross-platform solutions. For example, software like `Firefox`, `Dropbox`, and `Cloudflare` use Rust. From startups to large corporations, from embedded devices to scalable web services, Rust is a great fit.

From our point of view instead, we have decided to adopt, and personally extend, a project written in Rust because of the advantages listed below:

* Guarantees memory-safety and thread-safety, eliminating many classes of bugs at compile-time
* Fast and memory-efficient
* Few runtime checks
* No garbage collector
* Easily integrates with other programming languages
* Useful and clear error messages
* Good documentation

# Comparisons Algorithms and Languages

We are comparing 9 simple algorithms written each in 5 different languages. All implementations of these algorithms have been taken from this (https://github.com/greensoftwarelab/Energy-Languages)[https://github.com/greensoftwarelab/Energy-Languages] repository that has been chosen because it is actively maintained and whose algorithms are adopted by a great variety of other projects for tests and benchmarking purposes.

The considered algorithms, sorted out alphabetically, are:

* binarytrees
* fannkuchredux
* fasta
* knucleotide
* mandelbrot
* nbody
* regexredux
* revcomp
* spectralnorm

All of them are contained in the `Assets` directory of our repository.

**FIXME: pidigits can't be added because it is not implemented in Javascript and TypeScript, and the same goes for bubble_sort which is implemented in C, C++, and Rust only ---> should we remove them?**

For what concerns the programming languages, we was restricted to use a limited number of 5 because only few languages are currently parsed by `rust-code-analysis`. Below a list of them sorted out alphabetically: 

* C
* C++
* JavaScript
* Python
* Rust
* TypeScript

# Json Structure of Computed Metrics

The metrics computed for each algorithm are described in the `README` of our repository (**TODO: explain metrics in a detailed way within the paper**).

We have set the `rust-code-analysis` flag that exports metrics as json files. Then, through a Python script called `analyzer.py`, we have enriched the structure of the `rust-code-analysis` json file in order to consider also the global metrics obtained aggregating the single metrics computed on the different files from the same directory. Other than that, in this new version, the metrics of each file of a directory are listed as a `json` array.

In our case though, this new json file version is not fully exploited because each algorithm is processed one at a time and independent from the others.


# Comparison Script structure

The `compare.py` script is written in `Python` and do the following steps:

 For each sample files 





