<h1>Racket</h1>

Racket is a programming language ralated to Lisp. Stemming back as far as 1958, Lisp is amongst the oldest high-level programming languages around (including a compiler and incorporating English in its syntax); only Fortran was older, by one year.

It's been used for research, can create and manage visual displays, and has even been used in the development of video games such as the Uncharted series as a Domain Specific Language (DSL) to update textures and graphics during runtime without getting tied up in the rest of the mechanics.

<h2> Syntax and Semantics </h2>

Rather than a signature and a function body Racket uses S-expressions, parenthesized doublets and triplets (or even more) of data and source code. There's syntax involved, but it's less piece-wise and structure driven than other languages, having a more interwoven approach.

For example:
'''
(define            ; tells the compiler that we're creating a function
  (aFunction a b)  ; names the function and parameters
    (
       ; code involving a and b
    )
)                  ; closes the definition
'''

<h2> Supported Paradigms </h2>

Racket has a little bit of everything. 

<h2> Data sTructures and Libraries </h2>

Libraries are selected at the beginning of a script with a bash line.
'''
#racket/pict  ; a toolset for drawing pictures, with a greater amount of abstraction than racket/draw.
'''
'''
#lang slideshow   ; a superset of the racket language, housing tools for graphics beyond the ones incorporated with draw and pict.
'''

'''
#racket/base
(require ffi/unsafe)   ; an interface for accessing non-native libraries regularly those provided by C.
'''


<h2> Under the Hood </h2>

Racket has rules governing how the parameters passed in are to be interpreted. For example, in the definition:
'''
(define (twice f v)
  (f (f v)))
'''
the f must be a function because in it's runtime call it gets assigned a parameter itself.

However, the 'content' of the function remains to be determined when twice gets called.


<h3>Refences</h3>

[Naughty Dog Inc.](http://cufp.org/2011/functional-mzscheme-dsls-game-development.html) "\t"
[Syntax](https://docs.racket-lang.org/guide/syntax-overview.html) "\t"
[Modules](https://docs.racket-lang.org/guide/More_Libraries.html)