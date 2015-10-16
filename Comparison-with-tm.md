## Reasons why I started develop text2vec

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

## Comparison with tm

### Some naive benchmarks on Document-Trem matrix construction

Here I'll provide simple benchmark, which can give some impression about **text2vec** speed, compared to **tm**. For now we assume, that documents are already in memory, so we only need to clean text and tokenize it:

```r
library(tm)
```



```
## Loading required package: NLP
```



```r
library(data.table)
library(text2vec)
dt <- fread('~/Downloads/labeledTrainData.tsv')
txt <- dt[['review']]
print(object.size(txt), quote = FALSE, units = "Mb")
```



```
## 32.8 Mb
```



```r
# 32.8 Mb
system.time ( corpus_tm <- VCorpus(VectorSource(txt)) )
```



```
##    user  system elapsed 
##   1.964   0.014   1.980
```



```r
print(object.size(corpus_tm), quote = FALSE, units = "Mb")
```



```
## 121.4 Mb
```



```r
# 121.4 Mb!!!
system.time ( corpus_tm <- tm_map(corpus_tm, content_transformer(simple_preprocess)) )
```



```
##    user  system elapsed 
##  10.352   0.237   6.564
```



```r
system.time ( dtm_tm <- DocumentTermMatrix(corpus_tm, control = list(tokenize = words) ) )
```



```
##    user  system elapsed 
##  14.411   0.759  11.442
```
Now lets check timings for **text2vec**:

```r
system.time ( corp <- create_dict_corpus(src = txt, 
                   preprocess_fun = simple_preprocess, 
                   # simple_tokenizer - split string by whitespace
                   tokenizer = simple_tokenizer, 
                   # read by batch of 5000 documents
                   batch_size = 5000, 
                   # do not show progress bar because of knitr
                   progress = FALSE) )
```



```
##    user  system elapsed 
##   9.547   0.099   9.656
```



```r
# get in dgTMatrix form, because tm stores dtm matrix in triplet form
system.time ( dtm <- get_dtm(corpus = corp, type = "dgTMatrix"))
```



```
##    user  system elapsed 
##   0.043   0.007   0.051
```
Well, **only two times faster**. Is it worth the effort? Lets check another example. Here we will use [data](https://d396qusza40orc.cloudfront.net/mmds/datasets/sentences.txt.zip) from excellent [Mining massive datasets](https://www.coursera.org/course/mmds) course. This is quite a large collection of short texts - more than 9 million rows, 500Mb zipped and about 1.4Gb unzipped.

```r
# we will read only small fraction - 200000 rows (~ 42Mb)
txt <- readLines('~/Downloads/sentences.txt', n = 2e5)
print(object.size(txt), quote = FALSE, units = "Mb")
```



```
## 41.7 Mb
```



```r
# 41.7 Mb
# VCorpus is very slow, about 20 sec on my computer
system.time ( corpus_tm <- VCorpus(VectorSource(txt)) )
```



```
##    user  system elapsed 
##  20.336   0.220  20.579
```



```r
print(object.size(corpus_tm), quote = FALSE, units = "Mb")
```



```
## 749.8 Mb
```



```r
# 749.8 Mb!!! wow!
system.time ( corpus_tm <- tm_map(corpus_tm, content_transformer(simple_preprocess)) )
```



```
##    user  system elapsed 
##  19.966   1.432  27.741
```



```r
# 26 sec. To process 42 Mb of text.
```
But the following is trully absurd. This forks 2 processes (because it uses mclapply internally). Each process uses 1.3Gb of RAM. **2.6 Gb of RAM to process 42 Mb text chunk**. And this takes more then 50 sec on my macbook pro with latest core i7 intel chip. In fact it is not possible to process 1 million rows (200Mb) from my macbook pro with 16 gb of RAM.

```r
system.time ( dtm_tm <- DocumentTermMatrix(corpus_tm, control = list(tokenize = words) ) )
```



```
##    user  system elapsed 
##  94.081   3.826  50.138
```
Compare with **text2vec**:

```r
system.time ( corp <- create_dict_corpus(src = txt, 
                   preprocess_fun = simple_preprocess, 
                   # simple_tokenizer - split string by whitespace
                   tokenizer = simple_tokenizer, 
                   # read by batch of 5000 documents
                   batch_size = 5000, 
                   # do not show progress bar because of knitr
                   progress = F) )
```



```
##    user  system elapsed 
##   9.458   0.053   9.515
```



```r
# only around 9 sec and 120 Mb of ram
system.time ( dtm_text2vec <- get_dtm(corpus = corp, type = "dgTMatrix"))
```



```
##    user  system elapsed 
##   0.107   0.015   0.122
```



```r
# less than 1 second
```
So here **text2vec 8 times faster** and what is much more important **consumes 20 times less RAM**. On large collections of documents speed up will be even more significant. 

## Document-Term Matrix manipulations
In practice it can be usefull to remove common and uncommon terms. Both packages provide functions for that: `removeSparseTerms()` in **tm** and `dtm_remove_common_terms` in **text2vec**. Also note, that `removeSparseTerms()` can only remove uncommon terms, so to be fair we will test only that functionality:

```r
system.time( dtm_tm_reduced <- removeSparseTerms(dtm_tm, 0.99))
```



```
##    user  system elapsed 
##   1.274   0.101   1.375
```



```r
# common = 1 => do not remove common terms
system.time( dtm_text2vec_reduced <- dtm_text2vec %>% 
               dtm_transform(filter_commons_transformer, term_freq = c(common = 0.001, uncommon = 0.975)))
```



```
##    user  system elapsed 
##   0.298   0.078   0.377
```
3-5 times faster - not bad. 
Now compare tf-idf transformation:

```r
system.time( dtm_tm_tfidf <- weightTfIdf(dtm_tm, normalize = T))
```



```
## Warning in weightTfIdf(dtm_tm, normalize = T): empty document(s): 6782
## 26135 26136 26137 26138 26139 26140 26141 26142 26143 26144 26145 27664
## 60895 60896 60897 60898 60899 60900 88953 106921 122685 141442 141443
## 141449 141454 152656
```



```
##    user  system elapsed 
##   0.214   0.026   0.240
```



```r
# common = 1 => do not remove common terms
# timings slightly greate than weightTfIdf, because all transformations optimized for 
# dgCMatrix format, which is standart for sparse matrices in R
system.time( dtm_text2vec_tfidf <- dtm_text2vec %>% 
               dtm_transform(tfidf_transformer))
```



```
##    user  system elapsed 
##   0.325   0.083   0.408
```



```r
# for dtm in dgCMatrix timings should be equal
dtm_text2vec_dgc<-  as(dtm_text2vec, "dgCMatrix")
system.time( dtm_text2vec_tfidf <- dtm_text2vec_dgc %>% 
               dtm_transform(tfidf_transformer))
```



```
##    user  system elapsed 
##   0.214   0.045   0.259
```
Equal timings -  great (and surprise for me) - within the last year **tm** authors have significantly improved its performace!
