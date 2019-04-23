Welcome to the SICP wiki!

# Scheme implementations

- mit-scheme - pretty basic - https://www.gnu.org/software/mit-scheme/
- racket - the most complete implementation? - https://racket-lang.org/

# Scheme language notes

- special forms (that 'bypass' applicative order, so are 'lazily' evaluated)

https://www.gnu.org/software/mit-scheme/documentation/mit-scheme-ref/Special-Forms.html

# Questions

* [x] how to destructure a list?

- this does not seem to be supported by `mit-scheme` at least without libraries or macros.

- it DOES seem to be supported by Chicken and Racket?

- `(apply fun args)` can be used instead (at least in Racket)

* [x]  try racket 'SICP profile' - https://docs.racket-lang.org/sicp-manual/

* [x] try racket unit tests - https://docs.racket-lang.org/rackunit/

# TODOs

* [ ] refactor to closures (early exercises, where using closure can reduce the number of params - ex 1.7?)

* [ ] repeat ex1.12 - try the factorial approach: https://stackoverflow.com/questions/25096781/tail-recursive-pascal-triangle-in-scheme
