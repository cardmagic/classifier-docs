# Changelog

## Unreleased

- The site names classifier 3.2.1 (published 2026-12-13) as the current
  release on the homepage, `llms.txt`, the structured data, and the classifier
  vs classifier-reborn guide. `llms.txt` says that since 3.2.0 classifier does
  not depend on the `fast-stemmer` gem and that Porter2 is optional through
  the tokenizer option `stemmer: :porter2`.
- The Tokenizers guide has a new section, "Porter2 stemming", for
  `Classifier::Tokenizer::Default.new(stemmer: :porter2)` (3.2.0 and later).
  Porter stays the default, and a model trained with one stemmer is retrained
  to switch to the other.

- The site names classifier 3.1.0 (published 2026-12-12) as the current
  release on the homepage, `llms.txt`, the structured data, and the classifier
  vs classifier-reborn guide. The LSI Basics and Pre-trained models examples
  were re-run on 3.1.0 and give the same results.
- New [Rails](/docs/guides/persistence/rails) guide for
  `bin/rails generate classifier:install`: the three files it creates, saving
  and loading a model with `ClassifierStorage`, and the limits of one row per
  model. The Persistence guide links to it.
- New [Cross-validation](/docs/guides/evaluation/cross-validation) guide for
  `Classifier::Evaluation.cross_validate` (stratified k-fold), with a new
  Evaluation category in the guide lists.
- The Bayes Basics guide has a new section, "Errors before training", for
  `Classifier::NotFittedError`. The Persistence guide lists it with the other
  errors.
- The LSI Basics guide says that `add` stores categories as Strings and
  `add_item` keeps the category object you pass, so `classify` returns
  `"dog"` after `add(dog: ...)` and `:dog` after `add_item(text, :dog)`.
- `llms.txt` links the Rails and Cross-validation guides.
- The homepage FAQ (visible and JSON-LD), the `llms.txt` Facts section, and the
  classifier vs classifier-reborn guide's short answer and feature table header
  now name classifier 3.0.0 (released 2026-12-09) instead of 2.7.2. The
  homepage FAQ introduction and the comparison guide's description and feature
  table caption now say the figures were checked on 2026-11-30 and the release
  details were updated on 2026-12-09.
- The Pre-trained models guide has a new section, "Load a registry model from
  Ruby". It says the gem has no Ruby API that downloads a registry model, and
  shows the `classifier pull` then `Classifier::Bayes.load_from_file` recipe,
  with the class to use for each model type. Its examples were re-run on
  classifier 3.0.0.
- The LSI Basics guide shows the results classifier 3.0.0 returns for the
  `find_related` example, the `search` example, and the Document Recommender
  `search` example. It notes that LSI rankings can differ between releases.
- The Getting Started tutorial requires Ruby 3.3 or higher (classifier 3.0.0
  needs Ruby 3.3), and its `classifications` example shows the scores a real
  run returns: `{"Spam" => -14.1, "Ham" => -14.9}`.
- The homepage badge, `llms.txt`, the site's structured data, and the
  classifier vs classifier-reborn guide name classifier 3.0.0 (published
  2026-12-09) as the current release.
- The Bayes Basics guide says the constructor takes `min_word_length` and
  `tokenizer:`, links the Tokenizers guide, and limits the stemming sentence
  to the default tokenizer.
- New [Tokenizers](/docs/guides/extensions/tokenizers) guide for the
  `tokenizer:` option (word n-grams, Japanese and Chinese text). The option
  is available in classifier 3.0.0 and later. Classifier 3.0.0 requires
  Ruby 3.3 or later.

- The LSI Basics guide no longer says `classify_with_confidence` returns
  `[nil, nil]` when no neighbor clears the cutoff. It returns `[nil, nil]` when
  every vote is 0, for example for text with no known terms, only skip words,
  or an empty string. The guide now notes that `classify` still returns a
  category for that text, so callers should check `classify_with_confidence`
  for `nil` to detect "no match".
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
