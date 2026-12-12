---
title: "Cross-validation"
description: "Measure accuracy, macro-F1, and F1 for each label across stratified folds with Classifier::Evaluation.cross_validate."
category: evaluation
order: 1
---

# Cross-validation

`Classifier::Evaluation.cross_validate` shows how much a score changes from one part of your data to the next. It splits labeled examples into stratified folds, trains a new model for each fold, and tests that model on the examples it did not see. It reports accuracy, macro-F1, and F1 for each label, per fold and as a mean with a sample standard deviation. It is available in classifier 3.1.0 and later.

## Run cross-validation

```ruby
require 'classifier'

examples = [
  [:spam, "cheap pills for sale"], [:spam, "win a cash prize now"],
  [:spam, "cheap watches and pills"], [:spam, "claim your free prize"],
  [:spam, "free cash offer today"], [:spam, "meeting about cheap pills"],
  [:ham, "meeting notes from monday"], [:ham, "project review at noon"],
  [:ham, "lunch with the team today"], [:ham, "budget report attached"],
  [:ham, "notes from the project review"], [:ham, "free for lunch on friday"]
]

result = Classifier::Evaluation.cross_validate(examples, folds: 3, seed: 42) do |train_rows|
  bayes = Classifier::Bayes.new(:spam, :ham)
  train_rows.each { |label, text| bayes.train(label, text) }
  bayes
end

result.accuracy
# => {mean: 0.8333333333333334, sd: 0.28867513459481287, values: [1.0, 1.0, 0.5]}
result.macro_f1
# => {mean: 0.8333333333333334, sd: 0.28867513459481287, values: [1.0, 1.0, 0.5]}
result.per_class_f1[:spam]
# => {mean: 0.8333333333333334, sd: 0.28867513459481287, values: [1.0, 1.0, 0.5]}
result.seed        # => 42
result.fold_count  # => 3
```

`examples` is an Array of `[label, text]` pairs. `folds:` and `seed:` are required keyword arguments. The call returns a `Classifier::Evaluation::Result`.

## The block

The block runs one time for each fold. It gets the training rows of that fold, as `[label, text]` pairs. It must return a new, trained object that responds to `classify(text)`. Do not reuse one model for two folds, or a fold tests the model on rows that it saw during training.

## Folds

The folds are stratified. For each label, in sorted label order, `cross_validate` shuffles the rows of that label with `Random.new(seed)` and deals them to the folds in turn. Thus each example is in exactly one validation fold, and the count of each label in a fold is within 1 of the label total divided by `folds`. The same examples, in the same order, with the same `folds` and `seed`, give the same folds.

`result.folds` has one entry for each fold, in fold order:

```ruby
fold = result.folds.last
fold.index            # => 2
fold.validation_size  # => 4
fold.accuracy         # => 0.5
fold.per_class_f1     # => {ham: 0.5, spam: 0.5}
```

`result.accuracy`, `result.macro_f1`, and each value of `result.per_class_f1` hold `mean`, `sd`, and `values`. `sd` is the sample standard deviation: it divides by the fold count minus 1. The result is frozen.

## Scores

- A `nil` prediction is wrong.
- A label with no predictions, or with no examples in a fold, has an F1 of 0 in that fold.
- Macro-F1 is the mean F1 over all labels in `examples`, not only the labels in the fold.
- `Classifier::Bayes` and `Classifier::LogisticRegression` return a category name, such as `"Spam"`, not the label you trained. A prediction counts as correct when it equals the label as a string or equals the label's category name.

## Errors

`cross_validate` raises `ArgumentError` before it calls the block when `examples` is empty, when `folds` is not an Integer or is less than 2, when `folds` is more than the count of examples or of the largest label, or when two labels have the same category name. Omitting `seed:` also raises `ArgumentError` ("missing keyword: :seed").

## Next Steps

- [Choosing a Classifier](/docs/guides/choosing/comparison) - Compare the five algorithms
- [Bayes Basics](/docs/guides/bayes/basics) - Train and classify
