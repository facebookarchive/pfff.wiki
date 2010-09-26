Welcome to the pfff Wiki!

# Introduction

pfff, is mainly an OCaml API to write static analysis, dynamic
analysis, code visualizations, code navigations, or style-preserving
source-to-source transformations such as refactorings on source code.
For now the effort is focused on PHP but there is preliminary support
for Javascript, Sql, C++, Java, and even TeX. There is also preliminary support for
OCaml code so that the infrastructure can be used on the code of pfff
itself.

pfff is also made of few tools:

* `pfff`, which allows to test the different parsers on a single file
* `pfff_db_light`, which does some global analysis on a set of source files and
   store the data in a marshalled form in a file somewhere (e.g. `/tmp/light_db.db`)
* `pfff_db`, which does language specific global analysis on a set
   of source files and store the data in a database somewhere 
   (e.g. `/tmp/pfff_db`)
* `pfff_visual`, which is a gtk and cairo based source code 
   visualizer/navigator/searcher leveraging
   the information computed previously by `pfff_db_light` and `pfff_db`
* `sgrep`, [[a syntactical grep|Sgrep]]
* `spatch`, [[a syntacitcal patch|Spatch]]
* `scheck`, a bug finder
* `pfff_tags`, an [[Emacs tag generator|PfffTags]]

# Documentation

Entry point: TODO [[Pfff manual|pfff.pdf]]

## The visualizer 
- work in progress: [[Visualizer manual|Visual.pdf]]

## PHP parsing and analysis

- [[Parsing PHP|Parsing_php.pdf]]
- [[Analyzing PHP|Analyze_php.pdf]]

## Libraries

- work in progress: [[Commons library|Commons.pdf]]
- work in progress: [[Treemap library|Treemap.pdf]]

## OCaml

- work in progress: [[OCaml|OCaml.pdf]]

# Screenshots

See  [[Examples]].

## Linux kernel

[[images/pfff_linux_source.jpg]]
[[images/pfff_linux_0.01_source.jpg]]

## OCaml Compiler

[[images/pfff_ocaml_source.jpg]]

[[images/pfff_ocaml_source2.jpg]]

[[images/pfff_ocaml_source3.jpg]]

## Pfff itself

[[images/pfff_pfff_source.jpg]]

# Videos

part1: [[http://www.youtube.com/watch?v=HRZjBGD3osw]]

part2: [[http://www.youtube.com/watch?v=993pmNLY_VU]]

# About OCaml

OCaml may seem to be a weird choice. It's not a very popular language. But actually in the static analysis world, it is one of the most popular langage. Researchers in Berkeley and Stanford are using OCaml for performing analysis of C code (e.g. Necula with CIL at Berkeley, Aiken with Saturn at Stanford), some type inferers for Ruby are written in OCaml (DRuby), the Windows Device verifiers (based on work from Microsoft Research by Thomas Ball on SLAM) is written in OCaml, people in the Linux kernel are using the Coccinelle tool to perform some complex refactoring and to find bugs, also written in OCaml. In fact one of the latest programming language of Microsoft, F#, is directly inspired (one could say copy) from OCaml. 

OCaml is good for code analysis. Trust me. 