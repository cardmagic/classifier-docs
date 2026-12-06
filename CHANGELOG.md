# Changelog

## Unreleased

- The homepage Logistic Regression example calls `lr.fit` after `lr.train`
  before `lr.probabilities`, and the output comment matches a run on
  classifier 2.7.2 (`{"Spam" => 0.37, "Ham" => 0.63}`). Copying the snippet
  no longer raises `Classifier::NotFittedError`.
- The Logistic Regression guide no longer says `classify` and `probabilities`
  fit automatically. It shows `fit` after training, and the comparison and
  kNN consistency examples do the same.
