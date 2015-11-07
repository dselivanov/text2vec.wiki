# This document is outdated!!!
# New version will be available within next few days. 
# ~~Quick reference~~
First quick example is based on kaggle's [Bag of Words Meets Bags of Popcorn](https://www.kaggle.com/c/word2vec-nlp-tutorial) competition data - [labeledTrainData.tsv.zip](https://www.kaggle.com/c/word2vec-nlp-tutorial/download/labeledTrainData.tsv.zip).  

Here I'll demostrate flexibility of the corpus creation procedure and how to vectorize large collection of documents. 

Suppose text file is very large, but it contains 3 tab-separated columns. Only one is relevant (third column in example below). Now we want to create corpus, but can't read whole file into memory. See how this will be resolved. 
First load libraries:

```r
library(text2vec)
```

```
## Loading required package: Matrix
```

```r
# for pipe syntax
library(magrittr)
```
File contains 3 columns - `id`, `sentiment`, `review`. Only `review` is relevant.

Simple preprocessing function will do the trick for us - we will only read third column - text of the review.

```r
# function receives character vector - batch of rows.
preprocess_fun <- function(x) {
  # file is tab-sepatated - split each row by \t
  rows <- strsplit(x, '\t', fixed = T)
  # text review is in the third column
  txt <- sapply(rows, function(x) x[[3]])
  # tolower, keep only letters
  tolower(txt) 
}
```
Read documents and create **dictinary-based** corpus:

```r
# we don't want read all file into RAM - we will read it iteratively, row by row
path <- '~/Downloads/labeledTrainData.tsv'
con <- file(path, open = 'r', blocking = F)
corp <- create_dict_corpus(src = con, 
                   preprocess_fun = preprocess_fun, 
                   # regexp_tokenizer - split string by words
                   tokenizer = regexp_tokenizer, 
                   # read by batch of 1000 documents
                   batch_size = 1000,
                   # skip first row - header
                   skip = 1, 
                   # do not show progress bar because of knitr
                   progress = F
                  )
```
Now we want to try predict sentiment, based on review. For that we will use **glmnet** package, so we have to create Document-Term matrix in `dgCMatrix` format. It is easy with `get_dtm` function:

```r
dtm <- get_dtm(corpus = corp, type = "dgCMatrix") %>% 
  # remove very common and very uncommon words
  transform(filter_commons_transformer, term_freq = c(common = 0.001, uncommon = 0.975)) %>% 
  # make tf-idf transformation
  transform(tfidf_transformer)
dim(dtm)
```

```
## [1] 25000 10067
```
Cool. We have feature matrix, but don't have response variable, which is still in the large file (which possibly won't fit into memory). Fortunately reading particular columns is easy, for example see this [stackoverflow discussion](http://stackoverflow.com/questions/2193742/ways-to-read-only-select-columns-from-a-file-into-r-a-happy-medium-between-re). We will use `fread()` function from **data.table** package:

```r
library(data.table)
# read only second column - value of sentiment
dt <- fread(path, select = c(2))
```
So all stuff is ready for model fitting.

```r
library(glmnet)
```



```
## Loading required package: foreach
## Loaded glmnet 2.0-2
```



```r
# I have 4 core machine, so will use parallel backend for n-fold crossvalidation
library(doParallel)
```



```
## Loading required package: iterators
## Loading required package: parallel
```



```r
registerDoParallel(4)
# train logistic regression with 4-fold cross-validation, maximizing AUC
fit <- cv.glmnet(x = dtm, y = dt[['sentiment']], 
                 family = "binomial", type.measure = "auc", 
                 nfolds = 4, parallel = T)
plot(fit)
```

![dict_corpus_auc](http://dsnotes.com/images/2015-09-16-tmlite-intro/dict_dtm_fit-1.png) 

```r
print (paste("max AUC = ", round(max(fit$cvm), 4)))
```

```
## [1] "max AUC =  0.9485"
```
Not bad!
Now lets try to construct **dtm** using `HashCorpus` class. Our data is tiny, but for larger data or streaming environments, `HashCorpus`  is natural choice.

```r
con <- file(path, open = 'r', blocking = F)
hash_corp <- create_hash_corpus(src = con, 
                           preprocess_fun = preprocess_fun, 
                           # regexp_tokenizer - split string by words
                           tokenizer = regexp_tokenizer, 
                           # read by batch of 1000 documents
                           batch_size = 1000,
                           # skip first row - header
                           skip = 1,
                           # don't show progress bar because of knitr
                           progress = F)
hash_dtm <- get_dtm(corpus = hash_corp, type = "dgCMatrix") %>% 
  transform(filter_commons_transformer, term_freq = c(common = 0.001, uncommon = 0.975)) %>% 
  transform(tfidf_transformer)
# note, that ncol(hash_dtm) > ncol(dtm). Effect of collisions - we can fix this by increasing `hash_size` parameter .
dim(hash_dtm)
```

```
## [1] 25000 10107
```

```r
registerDoParallel(4)
hash_fit <- cv.glmnet(x = hash_dtm, y = dt[['sentiment']], 
                      family = "binomial", type.measure = "auc", 
                      nfolds = 4, parallel = T)
plot(hash_fit)
```

![hash_corpus_auc](http://dsnotes.com/images/2015-09-16-tmlite-intro/hash_dtm_fit-1.png)

```r
# near the same result
print (paste("max AUC = ", round(max(hash_fit$cvm), 4)))
```

```
## [1] "max AUC =  0.9482"
```
