Some notes on the internals of text2vec + benchmarks.

## Terminology 

As stated before, text2vec is built around streaming API and iterators, which allow for the construction of the corpus from interable objects. Here we touch on two main concepts:

1. **Corpus**.  In text2vec a corpus is an object which contains tokens and other information or meta-information which is used for text vectorization and other processing. We can be efficiently insert documents into corpus because, technically, **Corpus** is an C++ class, wrapped with *Rcpp-modules* as *reference class* (which has reference semantics). Usually the user will not care about this, but should keep in mind the way such objects work in R. Particularly important, that has to remember that you cannot save or serialize such objects using R's `save*()` methods. But you can easily and efficiently extract corresponding R objects from the corpus, such as document-term matrices or term-co-occurence matrices and work with them in a usual way.
2. **Iterators**. If you are not familliar with iterators in the context of R, I recommend that you review the vignettes of the [iterators](https://cran.r-project.org/web/packages/iterators/) package. A big advantage of this abstraction is that it allows us to be agnostic about the type of input: we can transparently change the input by just providing correct iterator.

## Comparison with other libraries

These **comparisons are quite outdated**, but still provide some sense of performance (modern `text2vec` releases  should be much faster!).

1. [text2vec vs tm](https://github.com/dselivanov/text2vec/wiki/Comparison-with-tm)
1. [text2vec vs scikit-learn](https://github.com/dselivanov/text2vec/wiki/Comparison-with-scikit-learn-vectorizers)
1. [text2vec vs quanteda](https://github.com/dselivanov/text2vec/wiki/Comparison-with-quanteda)