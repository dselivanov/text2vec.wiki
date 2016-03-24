### Reasons why I started develop text2vec

**All conslusions below are based on personal experience so they can be heavily biased.**

First time I started to use  **tm** was end of 2014. I tried to process collection of text dosuments which was less then 1 Gb. About 10000 texts. Surprisingly I wasn't able to process them on machine with 16 Gb of RAM! But what is really cool - R and all the packages are open source. So I started to examine source code. Unfortunatelly I ended by rewriting most of the package. That first version (anyone interested can browse commits history on github) was quite robust and can handle such tiny-to-medium collections of documents. After that I tried it on some kaggle competitions, but didn't do any new development, since my work wasn't related to text analysis and I had no time for that. Also I noted, that almost all text-mining packages in R has **tm** dependency. We will try to develop an alternative.

About month ago I started full redesign (based on previous experience) and now I rewrote core functions in C++ and want bring alpha version to community.

So why you should not use **tm**:

1. **tm** has a lot of functions - in fact reference manual contains more than 50 pages. But its **API is very messy**. A lot of packages depends on it , so it is hard redesign it.
2. **tm** is not very efficient (from my experience). I found it very slow and what is more important - **very RAM unfriendly and RAM-greedy**. (I'll provide few examples below). As I understand it is designed more for academia researchers, then data science practitioners. It perfectly handles metadata, processes different encodings. API is very high-level, but the price for that is performance.
3. Can only handle documents that fit in RAM. (To be fair I should say, that there is `PCorpus()` function. But it seems it cannot help with Document-Term matrix construction when size of the documents larger than RAM - see examples below. `DocumentTermMatrix()` is **very** RAM-greedy).

In contrast [text2vec](https://github.com/dselivanov/text2vec) is **designed for practitioners** (and kagglers!) who:
 - understand what they want and how to do that. So we will not expose trivial high-level API like `findAssocs`, `findFreqTerms`, etc.
 - work with medium to large collections of documents
 - have at least medium level of experience in R and know basic concepts of functional programming




## Some notes on the internals of text2vec

As stated before, text2vec is built around streaming API and iterators, which allow for the construction of the corpus from interable objects. Here we touch on two main concepts:

1. **Corpus**.  In text2vec a corpus is an object which contains tokens and other information or meta-information which is used for text vectorization and other processing. We can be efficiently insert documents into corpus because, technically, **Corpus** is an C++ class, wrapped with *Rcpp-modules* as *reference class* (which has reference semantics). Usually the user will not care about this, but should keep in mind the way such objects work in R. Particularly important, that has to remember that you cannot save or serialize such objects using R's `save*()` methods. But you can easily and efficiently extract corresponding R objects from the corpus, such as document-term matrices or term-co-occurence matrices and work with them in a usual way.
2. **Iterators**. If you are not familliar with iterators in the context of R, I recommend that you review the vignettes of the [iterators](https://cran.r-project.org/web/packages/iterators/) package. A big advantage of this abstraction is that it allows us to be agnostic about the type of input: we can transparently change the input by just providing correct iterator.

## Comparison with other libraries

These **comparisons are quite outdated**, but still provide some sense of performance (modern `text2vec` releases  should be much faster!).

1. [text2vec vs tm](https://github.com/dselivanov/text2vec/wiki/Comparison-with-tm)
1. [text2vec vs scikit-learn](https://github.com/dselivanov/text2vec/wiki/Comparison-with-scikit-learn-vectorizers)
1. [text2vec vs quanteda](https://github.com/dselivanov/text2vec/wiki/Comparison-with-quanteda)