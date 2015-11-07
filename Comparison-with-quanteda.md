# This document is outdated!!! But current timings should be quite similar.
[see this issue](https://github.com/dselivanov/text2vec/issues/23)

While tm sucks, I missed really(!) nice [quanteda](https://github.com/kbenoit/quanteda) package.
Here is performance comparison:

1. [unigrams](#unigrams)
2. [unigrams + bigrams](#bigrams)

# Short conclusion for lazybones
On **unigrams** text2vec only 1.6x times faster on this dataset. Actually this is not so important - quanteda performs very well (note, that it is written in R). On larger datasets (I tried [large collection of short texts](https://d396qusza40orc.cloudfront.net/mmds/datasets/sentences.txt.zip) ) text2vec always 2x faster. 
What really matters - memory footprint. text2vec use 2x less RAM for dtm construction. (and also provides API for streaming corpus construction from any `connection` object - this method is really ram friendly)

On **unigrams + bigrams**  text2vec more than order (>10x) faster and uses much much less RAM (because ngram tokenization written in C++ and tightly integrated into text vectorization process). Also note, that quanteda uses `mclapply` for ngram tokenization.

On larger ngrams performance gap will be even more considerable (I guess another 10x for each next N).

# Unigrams

## quanteda
```r
library(quanteda)
library(magrittr)
library(text2vec)
dt <- fread('~/Downloads/labeledTrainData.tsv', nrows = 25000)
system.time(
  quantedaDtm <- dfm(dt[['review']])
)
```
>    ... lowercasing  
   ... tokenizing  
   ... indexing documents: 25,000 documents  
   ... indexing features: 100,605 feature types  
   ... created a 25000 x 100605 sparse dfm  
   ... complete.  
Elapsed time: 5.231 seconds.  
   user  system elapsed   
  5.065   0.172   5.232 

## text2vec
```r
system.time ({
  corp <- create_dict_corpus(src = dt[['review']], 
                                         preprocess_fun = tolower, 
                                         # regexp_tokenizer - split string by word
                                         tokenizer = regexp_tokenizer, 
                                         batch_size = 25000, 
                                         # do not show progress bar because of knitr
                                         progress = F)
  dtm <- get_dtm(corpus = corp, type = "dgCMatrix")
  })
```
> user  system elapsed  
  3.292   0.065   3.356 

```r
dim(dtm)
```

> 25000 85574

# Bigrams

## quanteda
```r
system.time(
  quantedaDtm <- dfm(dt[['review']], ngrams = 1L:2L)
)
```
> ... lowercasing  
   ... tokenizing  
   ... indexing documents: 25,000 documents  
   ... indexing features: 1,528,312 feature types  
   ... created a 25000 x 1528312 sparse dfm  
   ... complete.   
Elapsed time: 99.617 seconds.  
   user  system elapsed   
184.346   2.714  99.617  

## text2vec
```r
system.time ({
  corp <- create_dict_corpus(src = dt[['review']], 
                                         preprocess_fun = tolower, ngram = c(1L, 2L),
                                         # regexp_tokenizer - split string by word
                                         tokenizer = regexp_tokenizer, 
                                         batch_size = 25000, 
                                         # do not show progress bar because of knitr
                                         progress = F)
  dtm <- get_dtm(corpus = corp, type = "dgCMatrix")
  })
```
> user  system elapsed   
  7.959   0.233   8.193

```r
dim(dtm)
```
> 25000 1511221