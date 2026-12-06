# Changelog

## Unreleased

- New [Tokenizers](/docs/guides/extensions/tokenizers) guide for the
  `tokenizer:` option (word n-grams, Japanese and Chinese text). The option
  is available in 2.8.0 and later; this page should merge only after that
  gem is on RubyGems.

- The persistence guide's Reloading example trains `a:` instead of
  `spam:`, so it no longer raises `NoMethodError` on classifier 2.7.2.
- The CLI basics `keywords` example notes that `language:0.58
  programming:0.58 ruby:0.58` comes from a fitted corpus in which those
  three terms have equal document frequency.
- The commit-classifier tutorial's `analyze_repo` prints
  `No commits found in <path>` and exits when the path has no commits,
  instead of raising `ZeroDivisionError`.
- The LSI Advanced `singular_value_spectrum` example adds documents and
  builds the index first. The page notes the method returns `nil` until
  the index has at least two documents.
- Bayes, kNN, and TF-IDF guide `# =>` comments now match classifier 2.7.2,
  and the kNN and Bayes queries share words with their training examples.
  The Logistic Regression guide notes that training order is shuffled.

- The homepage Logistic Regression example calls `lr.fit` after `lr.train`
  before `lr.probabilities`, and the output comment matches a run on
  classifier 2.7.2 (`{"Spam" => 0.37, "Ham" => 0.63}`). Copying the snippet
  no longer raises `Classifier::NotFittedError`.
- The Logistic Regression guide no longer says `classify` and `probabilities`
  fit automatically. It shows `fit` after training, and the comparison and
  kNN consistency examples do the same.
