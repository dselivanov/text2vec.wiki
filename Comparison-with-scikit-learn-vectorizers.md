# This document is outdated!!! New benchmark will be available shortly. 
Here is benchmarks based on [20Newsgroups data](http://qwone.com/~jason/20Newsgroups/20news-bydate.tar.gz). I pick this dataset, because there is a scikit-learn example: [hashing-vs-dict-vectorizer](http://scikit-learn.org/stable/auto_examples/text/hashing_vs_dict_vectorizer.html#example-text-hashing-vs-dict-vectorizer-py).

## Python version, borrowed from link above:
```python
from __future__ import print_function
from collections import defaultdict
import re
import sys
from time import time
import numpy as np

from sklearn.datasets import fetch_20newsgroups
from sklearn.feature_extraction import DictVectorizer, FeatureHasher


def n_nonzero_columns(X):
    """Returns the number of non-zero columns in a CSR matrix X."""
    return len(np.unique(X.nonzero()[1]))


def tokens(doc):
    """Extract tokens from doc.

    This uses a simple regex to break strings into tokens. For a more
    principled approach, see CountVectorizer or TfidfVectorizer.
    """
    return (tok.lower() for tok in re.findall(r"\w+", doc))


def token_freqs(doc):
    """Extract a dict mapping tokens from doc to their frequencies."""
    freq = defaultdict(int)
    for tok in tokens(doc):
        freq[tok] += 1
    return freq


categories = None

n_features = 2 ** 18

print("Loading 20 newsgroups training data")
raw_data = fetch_20newsgroups(subset='train', categories=categories).data
data_size_mb = sum(len(s.encode('utf-8')) for s in raw_data) / 1e6
print("%d documents - %0.3fMB" % (len(raw_data), data_size_mb))
print()
```
> Loading 20 newsgroups training data
11314 documents - 22.055MB

```python
print("DictVectorizer")
t0 = time()
vectorizer = DictVectorizer()
vectorizer.fit_transform(token_freqs(d) for d in raw_data)
duration = time() - t0
print("done in %fs at %0.3fMB/s" % (duration, data_size_mb / duration))
print("Found %d unique terms" % len(vectorizer.get_feature_names()))
print()
```
> DictVectorizer
done in 4.839200s at 4.557MB/s
Found 130125 unique terms

```python
print("FeatureHasher on frequency dicts")
t0 = time()
hasher = FeatureHasher(n_features=n_features)
X = hasher.transform(token_freqs(d) for d in raw_data)
duration = time() - t0
print("done in %fs at %0.3fMB/s" % (duration, data_size_mb / duration))
print("Found %d unique terms" % n_nonzero_columns(X))
print()
```
> FeatureHasher on frequency dicts
done in 3.405414s at 6.476MB/s
Found 102563 unique terms

# R text2vec version
```r
library(magrittr)
library(text2vec)
# for fast regular expressions
# str_split 2-3 times faster, than R's strsplit
library(stringr)

# get file names
filenames <- list.files("~/Downloads/20news-bydate/20news-bydate-train/", 
    full.names=TRUE, recursive = T)

# load data and concatenate it
data <- sapply(filenames, function(x) {
  txt <- readLines(x) %>% 
           paste(collapse = ' ') %>%
           iconv(to = 'UTF-8', sub = ' ')
}, USE.NAMES = F)

# simple preprocess function to match python behaviour
preprocess_fun <- function(x) {
  tolower(x)
}
tokenizer_fun <- function(x) str_split(x, pattern = boundary(type = "word"))
# do all job in one batch (as python do)
system.time({
  corp <- create_dict_corpus(data, 
                             preprocess_fun = preprocess_fun, 
                             tokenizer = tokenizer_fun, 
                             ngram = c(1L, 1L), 
                             batch_size = length(data), 
                             progress = T)
  dtm <- get_dtm(corp)
})
```
> user  system elapsed

> 2.085   0.055   2.140 

```r
system.time({
  hash_corp <- create_hash_corpus(data, 
                             preprocess_fun = preprocess_fun, 
                             tokenizer = tokenizer_fun, 
                             ngram = c(1L, 1L), 
                             hash_size = 2**18,
                             batch_size = length(data), 
                             progress = T)
  hash_dtm <- get_dtm(hash_corp)
})
```
> user  system elapsed 

> 1.965   0.063   2.028
  
### **`text2vec` is twice faster**