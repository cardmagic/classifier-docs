---
title: "Bayes Basics"
description: "Understand how the Bayesian classifier works and when to use it."
category: bayes
order: 1
---

# Bayesian Classification Basics

The Bayesian classifier uses Bayes' theorem to calculate the probability that a piece of text belongs to each category. It's simple, fast, and surprisingly effective for many text classification tasks.

## How It Works

Naive Bayes classification works in three steps:

1. **Training**: Count word frequencies for each category
2. **Classification**: Calculate probability of each category given the words
3. **Decision**: Return the category with highest probability

### The Math (Simplified)

For a document with words `w1, w2, w3`, the probability of category `C` is:

```
P(C | w1, w2, w3) ∝ P(C) × P(w1|C) × P(w2|C) × P(w3|C)
```

Where:
- `P(C)` is the prior probability of category C
- `P(w|C)` is the probability of seeing word w in category C

The "naive" assumption is that words are independent of each other, which isn't true but works well in practice.

## Creating a Classifier

```ruby
require 'classifier'

# Create with any number of categories
classifier = Classifier::Bayes.new 'Tech', 'Sports', 'Politics'
```

## Training

Train the classifier by providing examples for each category:

```ruby
# Keyword arguments (recommended)
classifier.train(tech: 'New JavaScript framework released')
classifier.train(sports: 'Team wins championship game')
classifier.train(politics: 'Senate passes new legislation')

# Batch training with arrays
classifier.train(
  tech: ['Apple announces new MacBook', 'Python 4.0 features announced'],
  sports: ['Soccer player signs new contract', 'Team wins finals']
)

# Legacy APIs (still work)
classifier.train :Tech, 'Example text'
classifier.train_tech 'Example text'
```

### Training Tips

1. **More data is better**: Accuracy improves significantly with more training examples
2. **Balance categories**: Try to provide similar amounts of data for each category
3. **Use representative examples**: Train with text similar to what you'll classify

## Classification

```ruby
# Get the best category
result = classifier.classify 'The new iPhone has amazing features'
# => "Tech"

# Get scores for all categories
scores = classifier.classifications 'Senate passes legislation'
# => {"Tech" => -11.4, "Sports" => -11.7, "Politics" => -9.9}
```

### Errors before training

A classifier that has categories but no training documents has nothing to score with. In classifier 3.1.0, `classify` and `classifications` raise `Classifier::NotFittedError`, a subclass of `Classifier::Error`:

```ruby
classifier = Classifier::Bayes.new("Spam", "Ham")

begin
  classifier.classify "cheap pills"
rescue Classifier::NotFittedError => e
  e.message
  # => "Bayes classifier has no training data. Train at least one document."
end

classifier.train(spam: "Buy cheap pills now", ham: "Lunch meeting at noon")
classifier.classify "cheap pills"
# => "Spam"
```

`Classifier::LogisticRegression` raises the same error from `classify` until you call `fit` ("Model not fitted. Call fit() after training."), and `Classifier::TFIDF#transform` raises it until you call `fit`.

### Understanding Scores

The classifier returns **log probabilities**:
- Scores are always negative
- Higher (less negative) = more likely
- Differences matter more than absolute values

To convert to relative probabilities:

```ruby
scores = classifier.classifications(text)

# Normalize to get percentages
max_score = scores.values.max
normalized = scores.transform_values { |s| Math.exp(s - max_score) }
total = normalized.values.sum
percentages = normalized.transform_values { |v| (v / total * 100).round(1) }
```

## When to Use Bayes

**Good for:**
- Spam detection
- Sentiment analysis (positive/negative)
- Topic categorization
- Language detection
- Any task with clear category boundaries

**Not ideal for:**
- Finding related documents (use [LSI](/docs/guides/lsi/basics) instead)
- Semantic similarity
- When word order matters significantly

## Configuration Options

The constructor takes two options, `min_word_length` and `tokenizer:`. The
default tokenizer drops any word shorter than `min_word_length`, which defaults
to 3. For `tokenizer:`, see the [Tokenizers guide](/docs/guides/extensions/tokenizers).

```ruby
# Keep two-letter words such as "go" and "db"
classifier = Classifier::Bayes.new :a, :b, min_word_length: 2
```

Set the default for every classifier at startup:

```ruby
Classifier.configure do |config|
  config.min_word_length = 2
end
```

The default tokenizer stems with the Porter algorithm for English. A custom tokenizer decides its own stemming.

## Streaming & Batch Training

For large datasets, use batch training to reduce lock contention and track progress:

```ruby
classifier = Classifier::Bayes.new 'Spam', 'Ham'

# Batch training with progress callback
classifier.train_batch(:spam, spam_documents, batch_size: 1000) do |progress|
  puts "#{progress.percent}% complete (#{progress.rate.round} docs/sec)"
end

# Train multiple categories at once
classifier.train_batch(
  spam: spam_documents,
  ham: ham_documents,
  batch_size: 500
)
```

For files too large to load into memory, stream line-by-line:

```ruby
File.open('spam_corpus.txt', 'r') do |file|
  classifier.train_from_stream(:spam, file, batch_size: 1000) do |progress|
    puts "Processed #{progress.completed} lines"
  end
end
```

See the [Streaming Training Tutorial](/docs/tutorials/streaming-training) for checkpoints and resumable training.

## Example: Sentiment Analyzer

```ruby
sentiment = Classifier::Bayes.new 'Positive', 'Negative'

# Train with examples
sentiment.train(positive: "I love this product!")
sentiment.train(positive: "Excellent service, highly recommend")
sentiment.train(positive: "Best purchase I've ever made")

sentiment.train(negative: "Terrible experience, avoid")
sentiment.train(negative: "Waste of money")
sentiment.train(negative: "Disappointing and frustrating")

# Or batch train
sentiment.train(
  positive: ["Amazing quality!", "Highly recommended"],
  negative: ["Total disappointment", "Don't waste your money"]
)

# Classify new reviews
sentiment.classify "This is amazing!"
# => "Positive"

sentiment.classify "Complete garbage, don't buy"
# => "Negative"
```

## Next Steps

- [Streaming Training](/docs/tutorials/streaming-training) - Train on large datasets with progress tracking
- [Persistence](/docs/guides/persistence/basics) - Save and load trained classifiers
- [Rails](/docs/guides/persistence/rails) - Store a trained classifier in your app's database
- [Cross-validation](/docs/guides/evaluation/cross-validation) - Measure accuracy and F1 across stratified folds
- [Real-time Pipeline](/docs/tutorials/realtime-pipeline) - Build a production-ready classification pipeline
