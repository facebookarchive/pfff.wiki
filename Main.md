Welcome to the pfff Wiki!

# Introduction

pfff, is mainly an OCaml API to write static analysis, dynamic
analysis, code visualizations, code navigations, or style-preserving
source-to-source transformations such as refactorings on source code.
For now the effort is focused on PHP but there is preliminary support
for Javascript, and C++ code. There is also preliminary support for
OCaml code so that the infrastructure can be used on the code of pfff
itself.

pfff is also made of few tools:

* `pfff`, which allows to test the different parsers on a single file
* `pfff_db_light`, which does some global analysis on a set of source files and
   store the data in a marshalled form in a file somewhere (e.g. `/tmp/light_db`)
* `pfff_db`, which does language specific global analysis on a set
   of source files and store the data in a database somewhere 
   (e.g. `/tmp/pfff_db`)
* `pfff_visual`, which is a gtk and cairo based source code 
   visualizer/navigator/searcher leveraging
   the information computed previously by `pfff_db_light` and `pfff_db`
* `sgrep`, a syntactical grep
* `spatch`, a syntacitcal patch
* `scheck`, a bug finder
* `pfff_tags`, an Emacs tag generator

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

[[http://padator.org/software/pfff/pfff_linux_source.jpg]]
[[http://padator.org/software/pfff/pfff_ocaml_source.jpg]]
[[http://padator.org/software/pfff/pfff_ocaml_source2.jpg]]
[[http://padator.org/software/pfff/pfff_ocaml_source3.jpg]]
[[http://padator.org/software/pfff/pfff_pfff_source.jpg]]

See also [[Examples]].

Screenshots are also available here [[http://padator.org/software/pfff/]]


# Videos

part1: [[http://www.youtube.com/watch?v=HRZjBGD3osw]]

part2: [[http://www.youtube.com/watch?v=993pmNLY_VU]]
