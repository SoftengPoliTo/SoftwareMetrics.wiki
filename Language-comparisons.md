# Language Comparisons

We are interested in comparing some simple algorithms, written each in different programming languages, through the use of static metrics. A static metric is obtained parsing a source code and it doesn't depend on any information deduced at runtime. 

All considered metrics have been computed calling a software written in the `Rust` language called `rust-code-analysis`. This software can receive as input either single files or entire directories, detect whether contain any kind of code written in one of the supported languages, and output the computed metrics in various formats: `textual`, `json`, `yaml`, `toml` and a binary one called `cbor`.

In the next sections, we will describe how comparisons have been implemented and the choices adopted during the development.

# Why have we adopted a software written in Rust?

Rust is an innovative programming language initially developed by `Mozilla` and currently maintained and improved by `Rust Foundation`.
Its main goal consist of allowing everyone to build reliable and efficient software.

Speaking of its main characteristics, Rust is multi-paradigm programming language focused on performance and safety, especially safe concurrency. It can be used on different architectures with little effort and provide a good documentation for anyone who want to learn or improve their own knowledge on the language. 

On our side, we have decided to use Rust because of the advantages listed below:

* Guarantees memory-safety and thread-safety, eliminating many classes of bugs at compile-time
* Fast and memory-efficient
* Few runtime checks
* No garbage collector
* Easily integrates with other programming languages
* Useful and clear error messages
* Good documentation

In addition, the language is quite pervasive, indeed hundreds of companies around the world are currently using Rust in production today for fast, low-resource, cross-platform solutions. Software like `Firefox`, `Dropbox`, and `Cloudflare`, uses Rust. From startups to large corporations, from embedded devices to scalable web services, Rust is a great fit.

# Comparisons Algorithms and Languages

We are comparing 9 simple algorithms written each in 5 different languages. All implementations of these algorithms have been taken from this (https://github.com/greensoftwarelab/Energy-Languages)[https://github.com/greensoftwarelab/Energy-Languages] repository that has been chosen because it is actively maintained and its algorithms are adopted by many other projects for tests and benchmarking purposes.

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

For what concerns the programming languages, we was restricted to use a limited number of 5 because they are the only ones currently parsed by `rust-code-analysis`. Below a list of them sorted out alphabetically: 

* C
* C++
* JavaScript
* Python
* Rust
* TypeScript

# Computed Metrics 


# Comparison Script structure

The `compare.py` script is written in `Python` and do the following steps:

 For each sample files 





