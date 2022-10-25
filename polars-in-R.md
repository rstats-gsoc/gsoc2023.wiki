## Background
[polars](pola.rs) is the [fastest](https://h2oai.github.io/db-benchmark/) new data manipulation library written in Rust using
Apache arrow storage. For e.g. larger data pipelines polars brings to R: 
 - Lazy file scanners (parquet, csv, idf, ....)
 - Lazy interaction with SQL databases
 - Query optimization across mixed data sources
 - Seemless multi-threading.
 - Easy and powerful scalability to hundreds of CPU's without cluster computing or much configuration.
 - [A type rich environment](https://pola-rs.github.io/polars/py-polars/html/reference/datatypes.html)
 - The immutable + (copy-on-write) data structures are very true to the spirit of the R functional paradigms.

## Related work (opinionated, feel free to disagree :)
- data.table package: C instead of Rust. Not arrow storage. No query optimization. No lazy syntax. Still pretty awesome :)
- arrow package: arrow storage + dplyr. No optimization, no extensive multithredding. A very popular syntax :)
- [sparkR](https://spark.apache.org/docs/latest/sparkr.html): polars copied the syntax. Great for Big Data. Cumbersome to setup, especially in a CI/CD machine-learning environment. Not very efficient (computation/resource). Long boot-up times. Only reasonable fast when using large clusters for long periods. 

## Details of your coding project: Bring awesome polars to R now!
Polars has +500 'functions/methods' to implement, and new ones are added every month. Very much need contributions are: To bind features in rust API, write the R function + docs + tests. It is actually not very difficult, but there is a lot of work to be done! There are also R only tasks to improve the R syntax with best rlang practices + write vignettes and tutorials. If you are a rust and C wizz there are still interesting task on performance improvements to be sorted out. Currently minipolars is seemingly on par with pypolars. It would be amazing if e.g. the [altrep](https://homepage.divms.uiowa.edu/~luke/talks/uiowa-2018.pdf) vector could make minipolars integration more performant and seamless than pypolars. Perhaps it is also possible to re-implement R vectors with polars Series. Polars Series arithmetics (vectorized operations) are out-of-the-box ~4 faster on regular laptops and it could potentially go higher with SIMD support.

### 30% features translated so far in:
- [sorhawell minipolars R package] (https://https://github.com/sorhawell/minipolars/README.md).

### early proof of concept including the R altrep vector:
- [yutannihilation example R package](https://github.com/yutannihilation/extendr-polars-example-R-package).

### early requests on extendr and polars issue track:
- [Existing issue in
  polars](https://github.com/pola-rs/polars/issues/996).
- [Existing issue in
  extendr](https://github.com/extendr/extendr/issues/310).

### Also important:
 - [extendr](https://github.com/extendr/extendr): invaluable ground work to fuse R and rust. [Template](https://github.com/extendr/helloextendr). 
 - [py-polars](https://github.com/pola-rs/polars/tree/master/py-polars): How polars was implemented in python.
 - [nodejs-polars](https://github.com/pola-rs/nodejs-polars): How polars was implemented in node-js.
 - [The book](https://doc.rust-lang.org/book/ch00-00-introduction.html) for starting rust: It's an amazing journey. After, you will see programming differently.

## Expected impact
If R should stay relevant as a production language, then polars is a great stepping stone.
For tabular data where computation resources are a limiting factor, polars should be considered.

## Mentors
Contributors, please contact mentors below after completing at least one
of the tests below.

- Soren H. Welling <sorhawell@gmail.com> author of minipolars. New to R-GSOC. Independent consultant tackling data science problems with R, C++ and python. On a deep dive into rust since last year. PhD in some ML + computational chemistry.
  
- Toby Hocking <toby.hocking@r-project.org> has 10+ years experience
  in R-GSOC, and can co-mentor.

## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.


MENTORS: write several tests that potential contributors can do to
demonstrate their capabilities for this particular project.  Ask some
hard questions that will give you insight about how the contributors write
code to solve problems. You'll see that the harder the questions that
you ask, the easier it will be for you to choose between the contributors
that apply for your project!  Please modify the suggestions below to
make them specific for your project.

- Easy: something that any useR should be able to do, e.g. download
  some existing package listed in the Related Work, and run it on some
  example data.
- Medium: something a bit more complicated. You can encourage contributors
  to write a script or some functions that show their R coding
  abilities.
- Hard: Can the contributor write a package with Rd files, tests, and
  vignettes? If your package interfaces with non-R code, can the
  contributor write in that other language?

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
