# Customer Review Analysis Using Word Cloud

This project demonstrates how to perform basic text mining and generate a word cloud in R using customer review data. It covers data creation, text preprocessing, term-document matrix generation, word frequency calculation, and visualization.

---

## Step 1: Install and Load Packages

Install (if not already installed) and load the `tm` (text mining) and `wordcloud` packages.

```r
# install.packages(c("tm", "wordcloud"))

library(tm)
library(wordcloud)
```

---

## Step 2: Create Customer Review Dataset

Create a sample data frame containing review IDs, ratings, and review text.

```r
reviews <- data.frame(
  ReviewID = 1:5,
  
  Rating = c(5, 4, 2, 1, 5),
  
  Text = c(
    "The product quality is great and shipping was fast",
    "Excellent product with amazing quality and good service",
    "Product delivery was slow and packaging was poor",
    "Very bad product quality and poor customer service",
    "Great product, fast delivery and excellent quality"
  )
)

# Display dataset
print(reviews)
```

---

## Step 3: Convert Text into a Corpus

Convert the review text column into a volatile corpus (`VCorpus`) so it can be processed by the `tm` package.

```r
corpus <- VCorpus(VectorSource(reviews$Text))
```

---

## Step 4: Convert Text into Lowercase

Standardize the text by converting all characters to lowercase.

```r
corpus <- tm_map(
  corpus,
  content_transformer(tolower)
)
```

---

## Step 5: Remove Punctuation

Strip all punctuation marks from the text.

```r
corpus <- tm_map(
  corpus,
  removePunctuation
)
```

---

## Step 6: Remove Numbers

Remove any numeric characters from the text.

```r
corpus <- tm_map(
  corpus,
  removeNumbers
)
```

---

## Step 7: Remove Unnecessary English Words

Remove common English stopwords (e.g., "the", "is", "and").

```r
corpus <- tm_map(
  corpus,
  removeWords,
  stopwords("english")
)
```

---

## Step 8: Remove Extra Spaces

Eliminate extra whitespace left behind after removing words and punctuation.

```r
corpus <- tm_map(
  corpus,
  stripWhitespace
)
```

---

## Step 9: Display Cleaned Reviews

Convert the processed corpus back into character strings to inspect the cleaned text.

```r
cleaned_reviews <- sapply(
  corpus,
  as.character
)

print(cleaned_reviews)
```

---

## Step 10: Create Term Document Matrix

Build a Term-Document Matrix (TDM) that maps the frequency of terms across all reviews, then convert it to a standard R matrix.

```r
dtm <- TermDocumentMatrix(corpus)

# Convert matrix into a normal R matrix
m <- as.matrix(dtm)

print(m)
```

---

## Step 11: Calculate Word Frequency

Sum the rows of the matrix to get the total frequency of each word and sort them in descending order.

```r
freq <- sort(
  rowSums(m),
  decreasing = TRUE
)

# Display word frequency
print(freq)
```

---

## Step 12: Generate Word Cloud

Set a seed for reproducibility and plot the word cloud.

```r
set.seed(123)

wordcloud(
  words = names(freq),
  freq = freq,
  min.freq = 1,
  max.words = 50,
  random.order = FALSE,
  colors = rainbow(8)
)
```

---

## Step 13: Create Frequency Data Frame

Store the words and their corresponding frequencies in a clean data frame.

```r
word_frequency <- data.frame(
  Word = names(freq),
  Frequency = as.numeric(freq)
)

print(word_frequency)
```
```r

# =====================================================
# PROJECT: CUSTOMER REVIEW ANALYSIS USING WORD CLOUD
# =====================================================

# STEP 1: Install and load packages

# install.packages(c("tm", "wordcloud"))

library(tm)
library(wordcloud)


# STEP 2: Create customer review dataset

reviews <- data.frame(
  ReviewID = 1:5,
  
  Rating = c(5, 4, 2, 1, 5),
  
  Text = c(
    "The product quality is great and shipping was fast",
    "Excellent product with amazing quality and good service",
    "Product delivery was slow and packaging was poor",
    "Very bad product quality and poor customer service",
    "Great product, fast delivery and excellent quality"
  )
)

# Display dataset
print(reviews)


# STEP 3: Convert text into a corpus

corpus <- VCorpus(VectorSource(reviews$Text))


# STEP 4: Convert text into lowercase

corpus <- tm_map(
  corpus,
  content_transformer(tolower)
)


# STEP 5: Remove punctuation

corpus <- tm_map(
  corpus,
  removePunctuation
)


# STEP 6: Remove numbers

corpus <- tm_map(
  corpus,
  removeNumbers
)


# STEP 7: Remove unnecessary English words

corpus <- tm_map(
  corpus,
  removeWords,
  stopwords("english")
)


# STEP 8: Remove extra spaces

corpus <- tm_map(
  corpus,
  stripWhitespace
)


# STEP 9: Display cleaned reviews

cleaned_reviews <- sapply(
  corpus,
  as.character
)

print(cleaned_reviews)


# STEP 10: Create Term Document Matrix

dtm <- TermDocumentMatrix(corpus)

# Convert matrix into a normal R matrix
m <- as.matrix(dtm)

print(m)


# STEP 11: Calculate word frequency

freq <- sort(
  rowSums(m),
  decreasing = TRUE
)

# Display word frequency
print(freq)


# STEP 12: Generate Word Cloud

set.seed(123)

wordcloud(
  words = names(freq),
  freq = freq,
  min.freq = 1,
  max.words = 50,
  random.order = FALSE,
  colors = rainbow(8)
)


# STEP 13: Create frequency data frame

word_frequency <- data.frame(
  Word = names(freq),
  Frequency = as.numeric(freq)
)

print(word_frequency)


```

